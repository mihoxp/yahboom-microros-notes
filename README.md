# Yahboom MicroROS 控制板 + Windows 11 + Docker + ROS 2 Jazzy 設定筆記

用 Windows 上的 Docker Desktop 執行 micro-ROS Agent 和 ROS 2，透過 Wi-Fi（UDP）連接 Yahboom MicroROS 控制板（ESP32-S3），
包含踩到的坑（尤其是 **防火牆擋封包** 和 **WSL 看不到 topic**）。

**有 Raspberry Pi 4 的話，建議直接看[第 8 節](#8-改用-raspberry-pi-4建議)**，設定比較簡單，資料也比較穩定。

```
控制板 ──Wi-Fi UDP 8090──> Windows ──> 容器 microros-agent
                                         │ 共用網路
                                         └── 容器 ros2（ros:jazzy）
```

## 環境

| 項目 | 版本 / 設定 |
|---|---|
| 控制板 | Yahboom MicroROS 控制板，ESP32-S3，4 MB flash，CP210x（`10c4:ea60`） |
| 韌體 | 出廠韌體 `microROS_Robot_V2.0.0.bin` |
| 電腦 | Windows 11、Docker Desktop、WSL 2（Ubuntu 24.04，NAT 模式） |
| Agent | `microros/micro-ros-agent:jazzy`，UDP 8090 |
| ROS 2 | `ros:jazzy`，`ROS_DOMAIN_ID=20`（控制板預設值） |

文中的 `<電腦IP>`、`<WiFi名稱>`、`<WiFi密碼>`、`<BUSID>` 請換成自己的值。

## 快速使用（設定完成後）

每次開機後，先開 Docker Desktop，再依序執行：

```powershell
docker start microros-agent
docker restart ros2
```

按一下控制板的 **reset**，然後進入 ROS 2：

```powershell
docker exec -it ros2 bash
```

```bash
ros2 node list      # 看到 /YB_Car_Node 就是連上了
```

## 1. 把控制板的 USB 序列埠接進 WSL

只有設定參數或燒錄韌體時才需要。平常用 Wi-Fi 連線，不需要這一步。

安裝 [usbipd-win](https://github.com/dorssel/usbipd-win)（系統管理員 PowerShell）：

```powershell
winget install --exact dorssel.usbipd-win
```

找出控制板的 BUSID，綁定後接進 WSL：

```powershell
usbipd list
usbipd bind --busid <BUSID>              # 系統管理員，只要做一次
usbipd attach --wsl --busid <BUSID>      # 一般權限，WSL 要先開著
```

如果出現 `USB filter 'UsbDk' is known to be incompatible`，綁定時要加 `--force`。

在 WSL 確認裝置，並加入 `dialout` 群組（重新登入後生效）：

```bash
ls -l /dev/ttyUSB*
sudo usermod -aG dialout $USER
```

- 拔線、切換控制板電源或重新開機後會斷開，要重新 `attach`
- 還給 Windows 使用：

  ```powershell
  usbipd detach --busid <BUSID>
  usbipd unbind --busid <BUSID>            # 系統管理員，用過 --force 的話一定要做
  ```

## 2. 設定控制板

從 [Yahboom 教學頁](https://www.yahboom.net/study/MicroROS-Board) 的 Download → Firmware And Code 取得 `config_robot.py`。

**先改檔案最下面的參數再執行。** 直接執行的話，控制板的 Wi-Fi 會被改成範例值 `ssid123`：

```python
robot.set_wifi_config("<WiFi名稱>", "<WiFi密碼>")
robot.set_udp_config([192, 168, 0, 101], 8090)   # 改成 <電腦IP>
robot.set_car_type(robot.CAR_TYPE_COMPUTER)      # Wi-Fi UDP 模式
robot.set_ros_domain_id(20)
```

先照[第 1 節](#1-把控制板的-usb-序列埠接進-wsl)把控制板接進 WSL，再選一種方式執行。

**方式 A：用容器執行**（PowerShell，不用在 WSL 裝任何東西）

```powershell
docker run -it --rm --device /dev/ttyUSB0 -v "<config_robot.py 所在的資料夾>:/fw" -w /fw python:3.12-slim bash -c "pip install -q pyserial && python3 config_robot.py"
```

- `-v` 把 Windows 的資料夾掛進容器，不用另外複製檔案
- 出現找不到 `/dev/ttyUSB0` 的錯誤，代表控制板沒有接進 WSL，要重新 `attach`
- 不要把 `--device` 加進平常用的 `ros2` 容器，沒接控制板時容器可能會無法啟動
- 已測試用這種方式讀取控制板參數，從容器寫入還沒有實際測過（在 Pi 上直接執行已經寫入成功）

**方式 B：在 WSL 裡執行**

```bash
sudo apt install -y python3-serial
python3 config_robot.py
```

檢查印出來的值是否正確，再按一下 **reset** 套用設定。

- 如果每一項都是 `None`，代表控制板上不是出廠韌體，見[第 6 節](#6-燒錄出廠韌體需要時)
- 電腦的 IP 變了就會連不上，建議在路由器上幫電腦設定 DHCP 保留
- **改好的 `config_robot.py` 裡有 Wi-Fi 密碼，不要上傳到 GitHub**
- 出廠韌體開機時會把 Wi-Fi 密碼以明文印到序列埠，分享開機 log 前要先刪掉

## 3. 建立 Agent 容器（只做一次）

```powershell
docker run -d --name microros-agent -p 8090:8090/udp microros/micro-ros-agent:jazzy udp4 --port 8090 -v4
```

按一下控制板的 reset，大約 10 秒後確認連線：

```powershell
docker logs microros-agent 2>&1 | Select-String "session established"
```

官方教學用的是 `--net=host`，那是給 Linux 虛擬機用的。在 Windows 的 Docker Desktop 上改用 `-p 8090:8090/udp`。

## 4. 建立 ROS 2 容器（只做一次）

```powershell
docker run -d --name ros2 --net=container:microros-agent -e ROS_DOMAIN_ID=20 -v ros2_ws:/ros_ws ros:jazzy sleep infinity
docker exec ros2 bash -c 'echo source /opt/ros/jazzy/setup.bash >> ~/.bashrc'
```

- 沒有加 `--rm`，所以退出或重新開機後，設定和安裝的套件都會保留
- `--net=container:microros-agent` 讓它和 Agent 共用網路，這樣才看得到 topic
- 要開幾個視窗都用 `docker exec -it ros2 bash`，`exit` 只會離開那個視窗

| 動作 | 安裝的套件、設定 | `/ros_ws` 裡的檔案 |
|---|---|---|
| `exit`、重新開機、`docker stop` | 保留 | 保留 |
| `docker rm ros2` | 消失 | 保留（在 volume `ros2_ws` 裡） |

套件裝好後可以存成映像檔備份：

```powershell
docker commit ros2 my-ros2:jazzy
```

**不要刪掉 `microros-agent`。** 刪掉重建的話，`ros2` 也要跟著重建。

### 把官方範例複製到容器

新建的容器裡 `/ros_ws` 是空的。先從 [Yahboom 教學頁](https://www.yahboom.net/study/MicroROS-Board) 下載 `ROS_Source_Code.zip` 並解壓縮，再用 `docker cp` 複製整個資料夾（PowerShell）：

```powershell
docker cp "<解壓縮的位置>\ROS_Source_Code" ros2:/ros_ws/
docker exec ros2 ls /ros_ws/ROS_Source_Code
```

格式是 `docker cp <來源> <容器名稱>:<容器內路徑>`，來源和目的地對調就是從容器複製回 Windows。重新複製會覆蓋容器裡同名的檔案，改過的範例要先備份。

編譯並執行第一個範例：

```powershell
docker exec -it ros2 bash
```

```bash
cd /ros_ws/ROS_Source_Code/yahboomcar_ros2_ws/yahboomcar_ws
colcon build
source install/setup.bash
ros2 run pkg_helloworld_py helloworld      # 一直出現 Hello World 就成功，Ctrl+C 停止
```

每次開新視窗都要在工作區裡重新執行 `source install/setup.bash`，改過程式才需要重新 `colcon build`。

| 資料夾 | 內容 | 在 Jazzy 上的狀況 |
|---|---|---|
| `yahboomcar_ros2_ws` | ROS 2 基礎教學：topic、service、action、TF | 8 個套件都能編譯，`helloworld` 可以執行 |
| `yahboomcar_ws` | 小車功能：啟動、控制、雷達、導航 | 未測試 |
| `imu_ws` | IMU 濾波 | 未測試 |
| `gmapping_ws` | 雷達建圖 | 未測試 |

- 官方範例是給 Humble 用的，在 Jazzy 上有些程式可能要修改
- `yahboomcar_ws` 裡的 `robot_localization` 是空資料夾，要另外安裝：`apt update && apt install -y ros-jazzy-robot-localization`
- 導航、多車和存地圖的部分檔案寫死了官方虛擬機的路徑，使用前要改

## 5. 操作小車

### 控制板發布的 topic

| Topic | 型別 | 說明 |
|---|---|---|
| `/odom_raw` | `nav_msgs/msg/Odometry` | 里程計，11 Hz |
| `/imu` | `sensor_msgs/msg/Imu` | IMU，25 Hz |
| `/scan` | `sensor_msgs/msg/LaserScan` | 雷達，12 Hz |
| `/battery` | `std_msgs/msg/UInt16` | 電池電壓 × 10，例如 `82` 是 8.2 V |

頻率是 Yahboom 文件上的數值。實測 `/imu` 經過 Wi-Fi 大約 14–20 Hz。

### 控制板接收的 topic

| Topic | 型別 | 說明 |
|---|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | 控制移動 |
| `/beep` | `std_msgs/msg/UInt16` | `0` 關閉，`1` 一直響，`>=10` 響指定的毫秒數 |
| `/servo_s1` | `std_msgs/msg/Int32` | 舵機 S1，-90 到 90 度 |
| `/servo_s2` | `std_msgs/msg/Int32` | 舵機 S2，-90 到 20 度 |

### 指令範例

**第一次測試移動前，先把小車架高，讓輪子離開桌面。**

```bash
# 看資料
ros2 topic echo /battery
ros2 topic hz /imu

# 前進 0.2 m/s，Ctrl+C 停止送指令，然後執行下面的停車
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.0}}"

# 停車
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"

# 蜂鳴器響 300 毫秒
ros2 topic pub --once /beep std_msgs/msg/UInt16 "{data: 300}"

# 舵機 S1 轉到 30 度
ros2 topic pub --once /servo_s1 std_msgs/msg/Int32 "{data: 30}"
```

鍵盤遙控：

```bash
apt update && apt install -y ros-jazzy-teleop-twist-keyboard
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## 6. 燒錄出廠韌體（需要時）

在 WSL 裡操作，需要 [esptool](https://github.com/espressif/esptool)（這裡用的是 4.11）。

先備份整個 flash，大約 6 分鐘：

```bash
python3 -m esptool --chip esp32s3 --port /dev/ttyUSB0 --baud 115200 read_flash 0 0x400000 backup.bin
```

再燒錄出廠韌體。它是合併過的完整映像檔，所以位址是 `0x0`：

```bash
python3 -m esptool --chip esp32s3 --port /dev/ttyUSB0 --baud 115200 write_flash --verify 0x0 microROS_Robot_V2.0.0.bin
```

- 經過 usbipd 用 921600 讀取會出現 `Corrupt data`，改用 115200 就正常
- 備份檔裡含有 Wi-Fi 密碼，不要上傳到 GitHub
- 還原時把 `backup.bin` 用同樣的方式燒到 `0x0`

## 7. 疑難排解

| 狀況 | 原因和處理方式 |
|---|---|
| Agent 沒有出現 `session established` | 按控制板的 reset；確認電腦 IP 和控制板裡的 Agent IP 相同 |
| ping 得到控制板，Agent 卻收不到封包 | 把 Wi-Fi 的網路設定檔改成「私人網路」，並確認防火牆允許 Docker。換 Wi-Fi 後 Windows 可能又把它設成「公用」 |
| Agent 已連線，`ros2 node list` 卻是空的 | 確認 `ROS_DOMAIN_ID` 是 20，而且指令是在 `ros2` 容器裡執行 |
| `/YB_Car_Node` 出現兩次 | 可能是控制板重開前的舊連線還留在 Agent 裡，資料仍然正常。想清掉就依序 `docker restart microros-agent`、`docker restart ros2`，再按 reset |
| WSL 裡的 ROS 2 看不到 topic | WSL 和容器的網路是分開的，改用 `docker exec -it ros2 bash` |
| `The container name "/ros2" is already in use` | 容器已經存在，用 `docker exec -it ros2 bash` 進入 |
| `VBoxUsbMon driver is not correctly installed` | 先 `winget uninstall` 再 `install` usbipd-win，然後重新開機。`install --force` 修不好 |
| 控制板一直停在重置狀態、ping 不到 | 可能有程式佔用序列埠（例如 Thonny），關掉後按 reset |
| `wsl --shutdown` 沒有反應 | 系統管理員執行 `taskkill /f /im wslservice.exe` |
| WSL 設成 `networkingMode=mirrored` 後卡住 | 在 `.wslconfig` 註解掉那一行，改回 NAT。這台電腦移除 VMware、關閉 VPN 後仍然會卡住 |

檢查封包有沒有到達電腦（系統管理員 PowerShell）：

```powershell
pktmon filter remove
pktmon filter add UDP8090 -t UDP -p 8090
pktmon start -c
# 等 30 秒
pktmon stop
pktmon etl2txt PktMon.etl -o pktmon.txt
```

在 `pktmon.txt` 裡搜尋 `DropReason`。出現 `INET: receive inspection` 就是被防火牆擋掉了。

### 沒有成功的方法

- **Serial 模式（`CAR_TYPE_RPI5`，921600）**：控制板有切換成 serial，但經過 usbipd 接到 WSL 的 Agent 收不到任何封包，原因沒有查出來
- **Windows UDP 轉送到 WSL 裡的 Agent**：封包被防火牆擋掉，關閉 McAfee 防火牆後仍然收不到

## 8. 改用 Raspberry Pi 4（建議）

Pi 上不需要 Docker、usbipd 和 WSL，也沒有 Windows 防火牆的問題。已在以下環境測試成功：

| 項目 | 設定 |
|---|---|
| 硬體 | Raspberry Pi 4 Model B，8 GB |
| 系統 | Ubuntu 22.04.5，64 位元，ufw 沒有啟用 |
| ROS 2 | Humble，直接裝在系統上 |
| Agent | `micro_ros_agent`，UDP 8090，用 systemd 開機自動啟動 |

實測頻率和官方規格相符，`/imu` 也比 Windows + Docker 時（14–20 Hz）穩定：

| Topic | 實測 |
|---|---|
| `/imu` | 25 Hz |
| `/scan` | 12.5 Hz |
| `/odom_raw` | 11 Hz |

在路由器上幫 Pi 設定 DHCP 保留，Pi 和控制板要在同一個區域網路。

### 環境變數

加到 `~/.bashrc`：

```bash
source /opt/ros/humble/setup.bash
source ~/uros_ws/install/local_setup.bash
export ROS_DOMAIN_ID=20
export ROS_LOCALHOST_ONLY=0
```

### 安裝 Agent

測試用的 Pi 之前就裝好了 Agent，以下是 [micro_ros_setup](https://github.com/micro-ROS/micro_ros_setup) 的標準步驟，這次沒有重新執行：

```bash
mkdir -p ~/uros_ws/src && cd ~/uros_ws
git clone -b humble https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup
rosdep update && rosdep install --from-paths src --ignore-src -y
colcon build && source install/local_setup.bash
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
```

### 開機自動啟動 Agent

建立 `/etc/systemd/system/micro-ros-agent.service`，`<使用者>` 換成 Pi 的帳號：

```ini
[Unit]
Description=micro-ROS Agent (UDP 8090)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=<使用者>
Environment=ROS_DOMAIN_ID=20
Environment=ROS_LOCALHOST_ONLY=0
ExecStart=/bin/bash -c 'source /opt/ros/humble/setup.bash && source /home/<使用者>/uros_ws/install/local_setup.bash && exec ros2 run micro_ros_agent micro_ros_agent udp4 --port 8090'
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now micro-ros-agent.service
```

### 讓控制板改連 Pi

把控制板的 USB 接到 Pi，使用者要在 `dialout` 群組裡。照[第 2 節](#2-設定控制板)修改 `config_robot.py`，把 `set_udp_config` 的 IP 換成 Pi 的 IP，直接在 Pi 上執行，再按 reset：

```bash
sudo apt install -y python3-serial
python3 config_robot.py
```

控制板一次只會連一個 Agent，改連 Pi 之後，電腦上的 Agent 就收不到資料。

### 確認連線

```bash
journalctl -u micro-ros-agent.service | grep "session established" | tail -1
ros2 node list      # 應該會看到 /YB_Car_Node
ros2 topic hz /imu
```

Pi 重開後如果沒有連上，按一下控制板的 reset。

Windows 上的容器在 NAT 後面，通常看不到 Pi 上的 topic。要看 RViz 畫面，可以把螢幕接到 Pi，或改用 Foxglove。

### 舵機雲台

| 接口 | 用途 | 角度範圍 |
|---|---|---|
| S1 | 左右 | -90 到 90 |
| S2 | 上下 | -90 到 20 |

插拔舵機前先關掉控制板電源，並確認 GND、電源、訊號的方向。先從小角度測試：

```bash
ros2 topic pub --once /servo_s1 std_msgs/msg/Int32 "{data: 20}"
ros2 topic pub --once /servo_s2 std_msgs/msg/Int32 "{data: -20}"
```

### 手把控制

使用 DragonRise USB 手把（`0079:181c`），接收器直接插在 Pi 上。官方程式不用修改。

安裝 `joy`，並把官方範例複製到 Pi 的家目錄（`scp` 指令在 Windows PowerShell 執行）：

```bash
sudo apt install -y ros-humble-joy
```

```powershell
scp -r "<解壓縮的位置>\ROS_Source_Code" <使用者>@<Pi的IP>:~/
```

編譯：

```bash
cd ~/ROS_Source_Code/yahboomcar_ws
colcon build --packages-select yahboomcar_ctrl
```

開兩個視窗執行：

```bash
# 視窗 1：控制程式
source ~/ROS_Source_Code/yahboomcar_ws/install/local_setup.bash
ros2 run yahboomcar_ctrl yahboom_joy
```

```bash
# 視窗 2：讀取手把
ros2 run joy joy_node
```

| 按鍵 | 程式裡的編號 | 功能 | 用手把實測 |
|---|---|---|---|
| Y / A | `buttons[4]` / `buttons[0]` | 雲台往上 / 往下（S2） | 是 |
| X / B | `buttons[3]` / `buttons[1]` | 雲台往左 / 往右（S1） | 是 |
| 未確認 | `buttons[7]` | 解鎖 / 鎖定移動，間隔要 1 秒以上 | 否 |
| 未確認 | `buttons[11]` | 蜂鳴器開 / 關 | 否 |
| 搖桿 | `axes[1]` | 前進 / 後退，最高約 0.33 m/s | 否 |
| 搖桿 | `axes[2]` | 左轉 / 右轉 | 否 |

- 雲台不用解鎖就能控制，按住按鍵會連續轉動
- 控制程式從 S1 = 0、S2 = -60 開始算，啟動前先確認雲台不會撞到東西
- 標示「否」的項目只用模擬的手把訊號測過。按鍵編號可以用 `ros2 topic echo /joy` 查，從 0 開始算
- 還沒裝馬達時，用 `ros2 topic echo /cmd_vel` 看搖桿的輸出
- 小車移動時不要直接關掉控制程式，它不會先送出停止指令

### 舵機和手把的疑難排解

| 狀況 | 原因和處理方式 |
|---|---|
| Y / A 變成左右，X / B 變成上下 | S1 和 S2 的接頭插反了，關電源後對調 |
| 舵機不動，控制板一直重新啟動 | 可能是舵機故障或電力不足。這次遇到時電池是 6.9 V，換新舵機、電池電壓 7.8 V 時正常 |
| `RTPS_TRANSPORT_SHM Error ... open_and_lock_file failed` | 另一個 ROS 2 程式佔用了共享記憶體的編號，會自動改用別的，可以忽略 |

判斷控制板有沒有重新啟動：每次重開，`client_key` 都會不一樣。

```bash
journalctl -u micro-ros-agent.service --since "-10 min" | grep "session established"
```

### 選用：在 Pi 上用 Docker

> 這個做法還沒有在 Pi 4 上實際測過，只確認了映像檔有 ARM64 版本。已經照上面裝好 Agent 的話不需要，兩個 Agent 也不能同時使用 8090。

適合系統不是 Ubuntu 22.04、不方便直接安裝 Humble 的情況。電腦是 amd64，Pi 是 ARM64，所以電腦上的容器和 `docker commit` 出來的映像檔不能直接搬過去，要在 Pi 上重新建立。系統要是 64 位元，`uname -m` 顯示 `aarch64`。

安裝 Docker：

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER      # 重新登入後生效
```

建立容器：

```bash
docker run -d --name microros-agent --restart unless-stopped --net=host --ipc=host microros/micro-ros-agent:humble udp4 --port 8090 -v4
docker run -d --name ros2 --restart unless-stopped --net=host --ipc=host -e ROS_DOMAIN_ID=20 -v ~/ros_ws:/ros_ws ros:humble sleep infinity
docker exec ros2 bash -c 'echo source /opt/ros/humble/setup.bash >> ~/.bashrc'
```

Linux 上可以直接用 `--net=host`。`--restart unless-stopped` 讓容器開機後自動啟動。

把官方範例複製到 Pi（在 Windows PowerShell 執行）：

```powershell
scp -r "<解壓縮的位置>\ROS_Source_Code" <使用者>@<Pi的IP>:~/
```

再移進容器的工作區（在 Pi 上執行）：

```bash
sudo mv ~/ROS_Source_Code ~/ros_ws/
```

進容器後重新 `colcon build`，電腦上編譯出來的 `build`、`install`、`log` 不能沿用。記憶體不夠時，一次只編譯一個套件：

```bash
MAKEFLAGS=-j1 colcon build --executor sequential
```

### 選用：改用 USB 序列模式

控制板用 USB 線直接接 Pi，控制時不靠 Wi-Fi，也不受 IP 改變影響。

> 這個模式還沒有測成功過：在 Windows 上經過 usbipd 接到 WSL 時，Agent 收不到封包，原因沒有查出來。建議先用 Wi-Fi 確認能動，再試這個模式。

1. 控制板接上 Pi，確認有 `/dev/ttyUSB0`：

   ```bash
   ls -l /dev/ttyUSB*
   ```

2. 把 `config_robot.py` 裡的模式改成序列，執行後按 reset：

   ```python
   robot.set_car_type(robot.CAR_TYPE_RPI5)
   ```

   `config_robot.py` 和序列模式的 Agent 用的是同一個序列埠。之後要再改設定時，要先停掉 Agent。

3. 啟動序列版的 Agent。直接裝在系統上的話：

   ```bash
   ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 921600
   ```

   用 Docker 的話，刪掉 UDP 版的 Agent，改建序列版：

   ```bash
   docker rm -f microros-agent
   docker run -d --name microros-agent --restart unless-stopped --net=host --ipc=host --device /dev/ttyUSB0 microros/micro-ros-agent:humble serial --dev /dev/ttyUSB0 -b 921600
   ```

   Pi 上的 `ros2` 容器用的是 `--net=host`，所以不用跟著重建。

4. 按控制板的 reset，再用 `ros2 node list` 確認。

要改回 Wi-Fi 時，把模式設回 `CAR_TYPE_COMPUTER`，並改回 UDP 版的 Agent。

## 參考資料

- [Yahboom MicroROS-Board 教學](https://www.yahboom.net/study/MicroROS-Board)
- [micro-ROS Agent](https://github.com/micro-ROS/micro-ROS-Agent)
- [usbipd-win](https://github.com/dorssel/usbipd-win)
