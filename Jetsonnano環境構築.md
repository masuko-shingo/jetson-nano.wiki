## 環境構築
### microSDにフラッシュする
まず、microSDにJetPackというOSを導入していきます。  
JetPackは、Jetson系列のOS  
raspberryPiにOSを導入と同じやり方です
私は、フラッシュする際に使うソフトはetcherを用いました。  
JetPackサイト:https://developer.nvidia.com/embedded/jetpack  
JetPack Archive：https://developer.nvidia.com/embedded/jetpack-archive  
今回は、JetPack4.5.1を使っていきます。

etcher：https://www.balena.io/etcher/

### ハードウェアの設定
https://developer.nvidia.com/embedded/jetpack
上記のURL、Jetson Nano Developer Kit Guideに各種詳細が載っています。
#### 参考画像
![Jetsonnano環境構築画像１](https://user-images.githubusercontent.com/72721963/129449954-d98d56a6-d6b3-4818-a926-5052f97524b7.png)
* 電源
microUSB(5V)から

GPIOpinから

pinの
### JetPackのセットアップ
microSDにフラッシュできたら  
言語設定はEnglish(US)に設定します。
わかりづらい場合は日本語でも問題ないと思いますが、日本語設定による不具合がたびたびでる可能性があります。
タイムゾーンは東京に設定
### ROS(melodic)の導入
無事、設定が完了した後は、ROSを導入していきます。今回のJetpack4.5.1では、ubuntu-desktop(18.04)とほぼ同じ環境なので、  
ubuntuのバージョンと合ったROSのバージョンROS(melodic)を導入します。
→ubuntuのバージョン、ROSのバージョンについてはこちらのサイト


### 必要なパッケージ等の導入

### 参考文献
url