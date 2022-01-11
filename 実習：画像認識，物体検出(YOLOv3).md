## 画像認識，物体検出
ここでは，画像認識，物体検出をYOLOv3を用いて行います．
論文や著者のサイトは末尾の"参考文献"に記述しています．

## 環境構築

## 画像認識(学習済みモデル)

## 物体検出(学習済みモデル)

## 画像認識
学習済みモデルでは，データセットはCOCOデータセット，ネットワークのモデルは学習済みのモデルを用いて，推論を行っていました．  
ここからは，実際にデータセットを作成し，自作データセットでの学習，推論を行います．
### データセット作成
まずは，データセットの作成を行います．  
今回はTurtlebot3の画像を使用してデータセットを作成していきます．
#### 教師画像の撮影
ネットから持ってきても良いでしょう．好きなものを撮影してもいいです．  
撮影例：Turtlebot3  
正面、斜め右、右側面、後ろ斜め右、後ろ、後ろ斜め左、左側面、正面斜め左、
、上記角度の斜め上から写真、上面
各2枚ずつ  
8x2+8x2+1=33枚
#### アノテーション(ラベリング)
使用するツール
https://github.com/developer0hye/Yolo_Label

### 学習
作成したデータセットで学習させます．
これにより，データセットのクラスを認識するモデルが生成されます．

#### データセットをネットから持ってくる場合


### 推論
最後に，自作データセットで学習させたモデルを用いて画像認識を行っていきます．
ここは，学習済みモデルを用いた際と同じ流れになります．

## webカメラを用いた物体検出

## 物体追従

## 参考文献
Yolov3論文：
https://arxiv.org/abs/1804.02767

Yolov3サイト：
https://pjreddie.com/darknet/yolo/

使用するリポジトリ：
https://github.com/AlexeyAB/darknet

### 使用したUSBカメラ  
Logicool C310 HD WEBCAM
https://www.amazon.co.jp/%E3%83%AD%E3%82%B8%E3%82%AF%E3%83%BC%E3%83%AB-C310n-%E3%82%B9%E3%83%88%E3%83%AA%E3%83%BC%E3%83%9F%E3%83%B3%E3%82%B0-%E3%83%8E%E3%82%A4%E3%82%BA%E3%83%AA%E3%83%80%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3-2%E5%B9%B4%E9%96%93%E3%83%A1%E3%83%BC%E3%82%AB%E3%83%BC%E4%BF%9D%E8%A8%BC/dp/B084CC82PH/ref=psdc_2152019051_t3_B08LYZD32B

Microsoft LifeCam HD3000 T4H-00006
https://www.amazon.co.jp/%E3%83%9E%E3%82%A4%E3%82%AF%E3%83%AD%E3%82%BD%E3%83%95%E3%83%88-LifeCam-HD-3000-Business-T4H-00006/dp/B005LDY12E/ref=asc_df_B005LDY12E/?tag=jpgo-22&linkCode=df0&hvadid=208345878889&hvpos=&hvnetw=g&hvrand=18226324874716618128&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1009264&hvtargid=pla-440078420362&th=1

## SLAM，ナビゲーションの実習
SLAMやナビゲーションを行う実習のドキュメントはこちらです．
https://github.com/masuko-shingo/jetson-nano/wiki/%E5%AE%9F%E7%BF%92%EF%BC%9ATurtlebot3%E3%81%AE%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99(SLAM,-Navigation)