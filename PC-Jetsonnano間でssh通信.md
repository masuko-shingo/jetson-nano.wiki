## 接続方法
jetsonnanoに、有線LANケーブル(もしくは無線LANドングル)、lider、OpenCR、ディスプレイのHDMI、bluetoothマウス、有線キーボードを接続  
電源投入  
Jetsonnano側で
ログインした後、端末を立ち上げ、
```
$ ifconig
```
で現在のIPアドレスを確認  
※例
```
wlan0: flags ...
        inet 10.0.0.36
```
ifconfigで表示されたwlan0のinet以下に続くIPアドレスを確認  

PC側で
PCの方で端末を立ち上げ、
```
$ roscore
```
ctrl+alt+tで別端末を開いて、
ssh通信でjetsonnanoにログイン
#### 研究室の場合
```
$ ssh jetsonnano@10.0.0.**
```
#### その他の場合
```
$ ssh jetsonnano@192.168.0.***
```
ログイン後、/dev/ttyUSB0が存在するか確認し、権限を与える
(存在しなかったらおそらくLidarのUSBが刺さってない)
```
$ cd ~/catkin_ws/src/hls_lfcd_lds_driver/applications
$ ls /dev/ttyUSB0
$ sudo chmod a+rw /dev/ttyUSB0
```
続けて/dev/ttyACM0が存在するか確認して、権限を与える
(存在しなかったらおそらくOpenCRのUSBが刺さってない)
```
$ ls /dev/ttyACM0
$ sudo chmod 777 /dev/ttyACM0
```
ctrl+alt+tで別端末を開いて、
再度ssh通信でjetsonnanoにログイン
ログイン後teleop_keyする
```
$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch  
```

## IPアドレスが変わっていた場合
```
$ roslaunch turtlebot3_bringup turtlebot3_robot.launch 
```

## うまく行かなかった場合
https://github.com/masuko-shingo/jetson-nano/issues/4