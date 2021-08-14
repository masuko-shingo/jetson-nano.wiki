## 環境構築
### microSDにフラッシュする
まず、microSDにJetPackというOSを導入していきます。  
JetPackは、Jetson系列のOS  
raspberryPiにOSを導入と同じやり方です
私は、フラッシュする際に使うソフトはetcherを用いました。  
今回は、JetPack4.5.1を使っていきます。  
* JetPackサイト：https://developer.nvidia.com/embedded/jetpack  
* JetPack Archive：https://developer.nvidia.com/embedded/jetpack-archive  
* etcher：https://www.balena.io/etcher/

### ハードウェアの設定
https://developer.nvidia.com/embedded/jetpack  
上記のURL、Jetson Nano Developer Kit Guideに各種詳細が載っています。
#### 参考画像
![Jetsonnano環境構築画像２](https://user-images.githubusercontent.com/72721963/129450142-f498d82c-4e78-4957-90b9-a45ea2850295.png)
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