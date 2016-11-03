# 画面遷移
[水滴をキャッチするゲーム](https://github.com/kojima/app-creator-challenge/wiki/ios-game)に画面遷移(画面の切り替え)を加えます。

画面遷移は、あらゆるゲームにおいて必要な仕組みです。

## メインメニュー画面(`MenuScene`)の作成
メインメニュー画面(`MenuScene`)は、ゲームのスタート画面です。ゲームのタイトルを表示したり、ゲームメニューを表示したりします。

最初に、メインメニュー画面を処理する`MenuScene`クラスを作成します:
1. Xcodeの「File > New > File...」をクリックします
2. 「Choose a template for your new file」ダイアログで、__Swift File__を選択し、「Next」をクリックします
3. 「Save As」に__MenuScene__と入力し、「Group」が__drop__フォルダになっていることを確認して、「Create」をクリックします

## メインメニュー画面(`MenuScene`)の設定
作成した`MenuScene.swift`に以下のプログラムを入力し、メインメニュー画面の設定を行います。<br/>
`didMove(to view:_)`メソッドで画面のセットアップを行います。画面背景を白色に設定し、<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Welcome to Drop!!!<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Tap anywhere to begin!<br/>
というメッセージを表示します。<br/>
`MenuScene.swift`に以下のプログラムを入力します:
  ``` swift

  //
  //  MenuScene.swift
  //  drop
  //
  //  Created by Hidenori Kojima on 2016/11/02.
  //  Copyright © 2016年 Hidenori Kojima. All rights reserved.
  //

  import SpriteKit

  class MenuScene: SKScene {

      override func didMove(to view: SKView) {
          // 背景を白色にする
          backgroundColor = SKColor.white

          // Welcome to Drop!!!
          // Tap anywhere to begin!
          // と画面に表示するためのラベルをセットアップする
          let label1 = SKLabelNode(text: "Welcome to Drop!!!")      // 「Welcome to Drop!!!」というテキストのラベルを生成する
          label1.fontColor = SKColor.black                          // ラベルの色を黒にする
          label1.horizontalAlignmentMode = .left                    // ラベルの横方向の原点を左端にする
          label1.verticalAlignmentMode = .bottom                    // ラベルの縦方向の原点を下端にする
          label1.position = CGPoint(x: 50, y: 300)                  // ラベルの原点の位置を(x, y) = (50, 300)にする
          addChild(label1)                                          // ラベルを画面に追加する

          let label2 = SKLabelNode(text: "Tap anywhere to begin!")  // 「Tap anywhere to begin!」というテキストのラベルを生成する
          label2.fontColor = SKColor.black                          // ラベルの色を黒にする
          label2.horizontalAlignmentMode = .left                    // ラベルの横方向の原点を左端にする
          label2.verticalAlignmentMode = .bottom                    // ラベルの縦方向の原点を下端にする
          label2.position = CGPoint(x: 50, y: 250)                  // ラベルの原点の位置を(x, y) = (50, 300)にする
          addChild(label2)                                          // ラベルを画面に追加する
      }
  }
  ```

## `GameViewController`の設定
アプリ開始時に、メインメニュー画面(`MenuScene`)が表示されるように、`GameViewController`クラスを変更します:

`GameViewController`クラス(`GameViewController.swift`)の`viewDidLoad`メソッドを以下のように書き換えます:
  ``` swift
    override func viewDidLoad() {
        super.viewDidLoad()
        
        if let view = self.view as! SKView? {

            // メインメニュー画面(MenuScene)を表示する
            let scene = MenuScene(size: view.bounds.size)
            // Set the scale mode to scale to fit the window
            scene.scaleMode = .resizeFill
            
            // Present the scene
            view.presentScene(scene)

            view.ignoresSiblingOrder = true
            
            view.showsFPS = true
            view.showsNodeCount = true
        }
    }
  ```
実行して確認すると、「Welcome to Drop!!! Tap anywhere to begin!」というメッセージが表示された背景が白色の画面が表示されることが確認できます。

## ゲーム画面(`GameScene`)への切り替え
メインメニュー画面(`MenuScene`)をタップすると、ゲーム画面(`GameScene`)に切り替わるようにプログラムします:

`MenuScene`クラスに以下のように`touchesEnded(_ touches: _, with event: _)`メソッドを追加します:
  ``` swift

  // ...以上省略...
  class MenuScene: SKScene {

      override func didMove(to view: SKView) {
          // ...省略...
      }

      override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
          // 画面をタップされたらゲーム画面に切り替える
          if let scene = SKScene(fileNamed: "GameScene") {
              scene.scaleMode = .resizeFill
              view!.presentScene(scene)
          }
      }
  }
  ```
実行してメインメニュー画面をタップすると、ゲーム画面に切り替わることが確認できます。

# スコア表示
