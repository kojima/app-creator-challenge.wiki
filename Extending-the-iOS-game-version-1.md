# iPhoneの傾きを利用する
iPhoneの傾きを利用して、[バケツで水滴をキャッチするゲーム](https://github.com/kojima/app-creator-challenge/wiki/iOS-game)のバケツを操作します

## Core Motionを利用する
### Core Motionの利用を開始する
Core Motionは、iPhoneの動き(motion)情報をプログラムで利用するためのライブラリ(機能群)です。Core Motionを利用することで、iPhoneの傾き情報をプログラム中で使うことができるようになります

1. プロジェクトナビゲーターの中から、__GameScene.swift__をクリックします
2. GameScene.swiftの冒頭に、以下のようにコードを追加します:
  ``` swift

  // ..以上省略..
  import SpriteKit
  import GameplayKit
  import CoreMotion  // ← この行を追加します

  class GameScene: SKScene, SKPhysicsContactDelegate {
      // ..以下省略..
  ```
3. `GameScene`クラスに以下のようにプライベートフィールドを追加します:
  ``` swift

  // ..以上省略..
  class GameScene: SKScene, SKPhysicsContactDelegate {

      private let dropletCategory: UInt32 = 0x1 << 1  // 水滴の衝突判定カテゴリを10(2進数)にする
      private let bucketCategory: UInt32 = 0x1 << 0   // バケツの衝突判定カテゴリを01(2進数)にする

      private var droplet: SKSpriteNode!
      private var bucket: SKSpriteNode!
      private var motionManager = CMMotionManager()  // ← この行を追加します
      // ..以下省略..
  ```
4. `GameScene`クラスの`didMove(to view:_)`メソッドの末尾に以下のコードを追加して、Core Motionでの傾き検出を開始します:
  ``` swift

    // ..以上省略..
    override func didMove(to view: SKView) {

        // ..途中省略..

        // Core Motionでの傾き検出を開始します
        motionManager.startAccelerometerUpdates()
    }
  ```

### 傾きを利用してバケツを移動させる
`GameScene`クラスの`update`メソッドは、1秒間に約60回前後呼び出されます。このメソッド内でCore Motionから傾き情報を取得し、バケツを移動させる処理を行います。

1. `update`メソッドに以下のようにコードを追加します:
  ``` swift

    override func update(_ currentTime: TimeInterval) {
        // Core Motionから傾き情報を取得できた場合
        if let data = motionManager.accelerometerData {
            // 傾きが一定の大きさ(0.2)より大きい場合
            if fabs(data.acceleration.y) > 0.2 {
                if UIApplication.shared.statusBarOrientation == .landscapeLeft {  // 画面が横向き(ホームボタンが左側)の場合
                    bucket.position.x += 5 * (data.acceleration.y > 0 ? 1: -1)
                } else {                                                          // 画面が横向き(ホームボタンが右側)の場合
                    bucket.position.x -= 5 * (data.acceleration.y > 0 ? 1: -1)
                }
            }
        }
    }
  ```
2. バケツが画面外に出ていってしまわないように、`update`メソッドの末尾に以下のコードを追加します
  ``` swift

    override func update(_ currentTime: TimeInterval) {

        // ..途中省略..

        // バケツが画面左端よりも左に移動してしまった場合
        if bucket.position.x < -size.width * 0.5 {
            bucket.position.x = -size.width * 0.5
        }
        // バケツが画面右端よりも右に移動してしまった場合
        if bucket.position.x > size.width * 0.5 {
            bucket.position.x = size.width * 0.5
        }
    }
  ```
3. 実行してiPhoneを傾けてみると、傾けた方向にバケツが動くことが確認できます