# 라이다 거리로 주행 방향 정하기

라이다로 잰 거리를 받아 직진, 좌회전, 우회전 가운데 하나를 정하고 주행 명령을 보내는 프로그램입니다. 거리와 판단 결과는 MySQL에 쌓고, CSV 파일로 내보낼 수 있습니다.

모의 데이터 생성, 방향 판단, CSV 변환은 수업 예제를 바탕으로 작성했습니다. 여기에 ROS2 토픽 발행, 원격 PC에서의 수신, 주행 명령 전송, MySQL 저장을 연결했습니다. 모의 데이터로 먼저 시험한 뒤, 실물 TurtleBot3의 라이다 데이터를 받아 실행했습니다.

## 동작 순서

```text
ROS PC                                  원격 PC
라이다 거리 (/scan)   ── rosbridge ──▶  lidar_receiver.py   방향 판단
주행 명령 (/cmd_vel)  ◀── rosbridge ──        │
                                              ▼
                                            MySQL ──▶ lidar_dataframe.py ──▶ output.csv
```

원격 PC에는 ROS2를 설치하지 않아도 됩니다. `roslibpy`로 ROS PC의 rosbridge(9090번 포트)에 연결합니다.

## 방향 판단

방향마다 20개 거리의 평균을 구해 비교합니다.

| 방향 | 사용하는 각도 |
| --- | --- |
| 앞 | 350\~359°, 0\~9° |
| 왼쪽 | 80\~99° |
| 오른쪽 | 260\~279° |

| 조건 | 판단 | 속도 |
| --- | --- | --- |
| 앞이 0.5m 이상 | 직진 | 0.1m/s |
| 앞이 0.5m 미만이고 왼쪽이 더 멂 | 좌회전 | 0.5rad/s |
| 앞이 0.5m 미만이고 그 밖의 경우 | 우회전 | 0.5rad/s |

## 사용 기술

- Ubuntu 22.04, ROS2 Humble, rosbridge
- Python 3, roslibpy, NumPy, pandas
- MySQL, PyMySQL

## 폴더 구조

```text
ros_pc/src/mock_lidar/       라이다 모의 데이터를 보내는 ROS2 패키지
remote_pc/
  lidar_receiver.py          거리 수신, 방향 판단, 명령 전송, 저장
  lidar_dataframe.py         저장한 데이터를 CSV로 변환
  db_helper.py               MySQL 연결과 저장
ros_lidar_driving_setup.sql  데이터베이스와 테이블
```

## 실행 방법

### 1. ROS PC

rosbridge를 설치하고 실행합니다.

```sh
sudo apt install ros-humble-rosbridge-server
source /opt/ros/humble/setup.bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

모의 데이터로 시험할 때는 다른 터미널에서 다음 명령을 실행합니다. 모의 데이터의 토픽은 `/mock_scan`이므로, 수신 프로그램이 받는 `/scan`으로 이름을 바꿔 실행합니다.

> 모의 데이터를 받아도 `/cmd_vel`로 주행 명령을 보냅니다. 로봇이 움직이지 않도록 로봇을 끈 상태에서 시험합니다.

```sh
sudo apt install python3-colcon-common-extensions
source /opt/ros/humble/setup.bash
cd ros_pc
colcon build
source install/setup.bash
ros2 run mock_lidar mock_lidar_publisher --ros-args -r /mock_scan:=/scan
```

2초마다 앞, 왼쪽, 오른쪽 가운데 한 곳에 벽이 있는 데이터를 무작위로 보냅니다. 원격 PC의 수신 프로그램에는 앞에 벽이 있으면 `turn_right`, 왼쪽이나 오른쪽에 있으면 `go_forward`가 출력됩니다.

### 2. 원격 PC

MySQL이 실행 중이어야 합니다. 저장소 최상위 폴더에서 시작합니다.

1. 필요한 패키지를 설치하고 테이블을 만듭니다.

   ```sh
   pip install numpy pandas "pymysql[rsa]" roslibpy python-dotenv
   mysql -u root -p < ros_lidar_driving_setup.sql
   ```

2. `remote_pc/db_helper.py`의 `DB_CONFIG`에서 `user`와 `password`를 자신의 MySQL 계정에 맞게 수정합니다.

3. `remote_pc/.env` 파일을 만들고 ROS PC의 IP 주소를 적습니다.

   ```text
   ROS_PC_IP=<ROS PC의 IP 주소>
   ```

4. 수신 프로그램을 실행합니다. `Ctrl+C`로 종료합니다.

   ```sh
   cd remote_pc
   python3 lidar_receiver.py
   ```

5. 저장한 데이터를 CSV로 바꿉니다. 각도별 거리 360개와 판단 결과가 한 줄에 들어갑니다.

   ```sh
   python3 lidar_dataframe.py
   ```

## 로봇에 연결할 때

- TurtleBot3의 bringup을 먼저 실행해 `/scan`과 `/cmd_vel`을 사용할 수 있게 합니다.
- 정면을 0°로 두고 1° 간격으로 거리 360개를 보내는 라이다를 기준으로 합니다.
- 측정되지 않은 값을 거르지 않습니다. 이런 값이 섞이면 방향을 잘못 정하거나 명령을 보내지 못할 수 있습니다.
- 주행 명령은 `geometry_msgs/msg/Twist` 형식입니다.
- 수신 프로그램은 종료할 때 정지 명령을 보내지 않습니다. 종료한 뒤 ROS PC에서 다음 명령을 실행하고, 로봇이 멈췄는지 확인합니다.

  ```sh
  ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"
  ```
