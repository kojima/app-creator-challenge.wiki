# ゲーム完成イメージ

<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/drop-game-sh.png" width="360" />

画面をタップしてバケツを移動し、落ちてくる雨をキャッチするゲーム！

参考元: <a href="https://github.com/libgdx/libgdx/wiki/A-simple-game">A simple game (ligGDX)</a>

## 準備
1. [Android Studio](https://developer.android.com/studio/index.html?hl=ja)(バージョン2.2以上)をインストール
2. JAVA_HOME環境変数を設定する
 * 例: C¥Program Files¥Android¥Android Studio¥jre
3. <a href="https://github.com/kojima/app-creator-challenge/blob/master/android-game/libGDX.zip">ゲーム作成ツール(libGDX.zip)</a>をダウンロードして展開する

## ゲームプロジェクトを作成
1. 「準備」の3で展開したフォルダ中の libGDX.bat ファイルをダブルクリックする(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/libgdx-bat.png" height="240" style="margin: 16px"/>
2. 以下のウィンドウが起動する:<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/libgdx-setup.png" height="320" style="margin: 16px"/>
3. Android Studioを起動し、「File > Other Settings > Default Project Structure...」をクリック
4. Android SDK location のパスをコピーする(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/android-studio-project-structure.png" height="320" style="margin: 16px"/>
5. 2で起動したウィンドウに以下の内容を入力する:
 * Name: __drop__
 * Package: __com.example.drop__
 * Game class: __Drop__
 * Destination: <span style="color: #e74c3c;">各自プロジェクトを保存する場所を指定</span>
 * Android SDK: <span style="color: #e74c3c;">4でコピーしたパスをペースト(貼り付け)</span>
 * Sub Projects: **Android**のみチェック
 * Extensions: すべてのチェックを外す
6. Generateボタンをクリックして、プロジェクト作成(しばらく時間がかかります)

## プロジェクトを開く
1. Android Studioを起動する
2. 「File > Open...」をクリック
3. 「ゲームプロジェクトを作成」の5のDestinationで指定した場所を選択して、「OK」をクリック
4. 新しいウィンドウが開き、プロジェクトが表示される

## プロジェクトの実行
1. (※事前準備: Androidスマートフォンを初めて開発に使用する場合は、[デベロッパーモード設定](https://github.com/kojima/app-creator-challenge/wiki/Enable-developer-mode)を行ってください)
3. AndroidスマートフォンをPCに接続する
3. 実行ボタンをクリック(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/exec-program.png" height="320" style="margin: 16px"/>
4. 1で接続したスマートフォンを選択して、「Finish」をクリック(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/select-target.png" height="320" style="margin: 16px"/>
5. 背景が赤く、左下にアイコンが表示された画面がスマートフォンに表示されます(表示までに時間がかかります)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/first-sh.png" width="320" style="margin: 16px"/>

## `AndroidLauncher`クラスの変更 (スタータークラスを設定する)
1. Android Studioのプロジェクトタブから`AndroidLauncher.java`を探し出し、ダブルクリック(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/project-androidlauncher.png" height="320" style="margin: 16px"/>
2. `AndroidLauncher.java`の`onCreate`メソッドを以下のように変更する:

``` java
package com.example.drop;

import android.os.Bundle;

import com.badlogic.gdx.backends.android.AndroidApplication;
import com.badlogic.gdx.backends.android.AndroidApplicationConfiguration;

public class AndroidLauncher extends AndroidApplication {
	@Override
	protected void onCreate (Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();
		config.useAccelerometer = false;  // 加速度センサーを無効にする
		config.useCompass = false;        // GPSセンサーを無効にする
		initialize(new Drop(), config);
	}
}
```

追加した`config.useAccelerometer = false;`は加速度センサーを使用しないための設定で、`config.useCompass = false;`はGPSを使用しないための設定です。

## ゲームアセットの追加
1. Android Studioのプロジェクトタブから__assets__フォルダを探し出し、右クリック(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/project-assets.png" height="320" style="margin: 16px"/>
2. 表示されたポップアップ中の__Show in Explorer__をクリック
3. 表示されたエクスプローラー中の__asset__フォルダをダブルクリック
4. 「準備」の3で展開したフォルダ中の__ゲームアセット__フォルダから__bucket.png__、__droplet.png__、__drop.wav__、__rain.mp3__を__asset__フォルダ内にコピーする(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/copy-game-assets.png" height="320" style="margin: 16px"/>

## `Drop`クラスの変更 (ゲームコードの実装)
Android Studioのプロジェクトタブから`Drop.java`を探し出し、ダブルクリック(画像参照)<br/>
<img src="https://github.com/kojima/app-creator-challenge/blob/master/android-game/project-drop.png" height="320" style="margin: 16px"/>

### コードの初期化
`Drop.java`のコードの内容を削除し、一旦以下の状態にします:
  ``` java
  package com.example.drop;

  import com.badlogic.gdx.ApplicationAdapter;

  public class Drop extends ApplicationAdapter {

     @Override
     public void create() {
     }

     @Override
     public void render() {
     }

     @Override
     public void dispose() {
     }
  }
  ```
### ゲームアセットの読み込み
`Drop.java`の冒頭を以下のように変更して、ゲーム中で使用するアセット(画像や効果音など)を読み込みます:
  ``` java
  package com.example.drop;

  import java.util.Iterator;

  import com.badlogic.gdx.ApplicationAdapter;
  import com.badlogic.gdx.Gdx;
  import com.badlogic.gdx.Input.Keys;
  import com.badlogic.gdx.audio.Music;
  import com.badlogic.gdx.audio.Sound;
  import com.badlogic.gdx.graphics.GL20;
  import com.badlogic.gdx.graphics.OrthographicCamera;
  import com.badlogic.gdx.graphics.Texture;
  import com.badlogic.gdx.graphics.g2d.SpriteBatch;
  import com.badlogic.gdx.math.MathUtils;
  import com.badlogic.gdx.math.Rectangle;
  import com.badlogic.gdx.math.Vector3;
  import com.badlogic.gdx.utils.Array;
  import com.badlogic.gdx.utils.TimeUtils;

  public class Drop extends ApplicationAdapter {
     private Texture dropImage;
     private Texture bucketImage;
     private Sound dropSound;
     private Music rainMusic;

     @Override
     public void create() {
        // 64x64サイズの水滴とバケツの画像を読み込みます
        dropImage = new Texture(Gdx.files.internal("droplet.png"));
        bucketImage = new Texture(Gdx.files.internal("bucket.png"));

        // 水滴の効果音と雨のBGMを読み込みます
        dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
        rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));

        // 雨のBGMを再生します
        rainMusic.setLooping(true);
        rainMusic.play();
     }
     // ..以下省略.. この行は書きません
  ```
読み込んだ画像(droplet.pngとbucket.png)は、ゲーム内でテクスチャ(Texture)として扱われます
### カメラとSpriteBatchの設定
ゲームで使用する800x400のカメラ(Camera)を設定します。

また、テクスチャ(Texture)を画面に描画するためのスプライトバッチ(SpriteBatch)を設定します。

1. `Drop.java`の`private Music rainMusic;`の下に以下のようにプライベートフィールドを追加します:
  ``` java

  // ..以上省略..
  public class Drop extends ApplicationAdapter {
      private Texture dropImage;
      private Texture bucketImage;
      private Sound dropSound;
      private Music rainMusic;
      private OrthographicCamera camera;  // ← このコードを追加します
      private SpriteBatch batch;          // ← このコードを追加します
      // ..以下省略..
  ```
2. `onCreate`メソッドの末尾に以下のようにコードを追加します:
  ``` java
  @Override
  public void create() {
      // 64x64サイズの水滴とバケツの画像を読み込みます
      dropImage = new Texture(Gdx.files.internal("droplet.png"));
      bucketImage = new Texture(Gdx.files.internal("bucket.png"));

      // 水滴の効果音と雨のBGMを読み込みます
      dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
      rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));

      // 雨のBGMを再生します
      rainMusic.setLooping(true);
      rainMusic.play();

      // カメラとSpriteBatchを生成します
      camera = new OrthographicCamera();
      camera.setToOrtho(false, 800, 480);
      batch = new SpriteBatch();
  }
  ```
### バケツの追加
バケツの画面内での位置を管理するために四角形を用意します。四角形は64x64の大きさで、左下の位置を指定します。
1. `Drop.java`の`private SpriteBatch batch;`の下に以下のようにプライベートフィールドを追加します:
  ``` java

  // ..以上省略..
  public class Drop extends ApplicationAdapter {
      private Texture dropImage;
      private Texture bucketImage;
      private Sound dropSound;
      private Music rainMusic;
      private OrthographicCamera camera;
      private SpriteBatch batch;
      private Rectangle bucket;  // ← このコードを追加します
      // ..以下省略..
  ```
2. `onCreate`メソッドの末尾に以下のようにコードを追加します:
  ``` java
  @Override
  public void create() {
      // 64x64サイズの水滴とバケツの画像を読み込みます
      dropImage = new Texture(Gdx.files.internal("droplet.png"));
      bucketImage = new Texture(Gdx.files.internal("bucket.png"));

      // 水滴の効果音と雨のBGMを読み込みます
      dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
      rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));

      // 雨のBGMを再生します
      rainMusic.setLooping(true);
      rainMusic.play();

      // カメラとSpriteBatchを生成します
      camera = new OrthographicCamera();
      camera.setToOrtho(false, 800, 480);
      batch = new SpriteBatch();

      // バケツをプログラムで扱うための四角形を生成します
      bucket = new Rectangle();
      bucket.x = 800 / 2 - 64 / 2; // 横方向の中心にバケツを配置します
      bucket.y = 20; // バケツの左下が画面下端から20離れた位置になるように配置します
      bucket.width = 64;
      bucket.height = 64;
  }
  ```
#### バケツの描画
バケツを画面内に描画するプログラムを書きます。<br/>
1. まず、`render`メソッドの冒頭に以下のようにコードを追加し、スクリーンをダーク・ブルーに塗りぶします:
  ``` java

  @Override
  public void render() {
     // スクリーンをダーク・ブルーに塗りつぶします。
     // glClearColorの引数は、赤/緑/青/透明度の4つで、
     // 0から1の範囲の小数で指定します。指定した色が画面色になります。
     Gdx.gl.glClearColor(0, 0, 0.2f, 1);
     Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
  }
  ```
2. 次に、カメラ(camera)にアップデートを伝えます。今回のゲームではカメラの位置やアングルは変わりませんが、より複雑なゲームになってくると、カメラの位置やアングルを状況によって変えたいことがあります。そういう場合に、以下のように`camera.update();`を呼び出します:
  ``` java
  @Override
  public void render() {
     // スクリーンをダーク・ブルーに塗りつぶします。
     // glClearColorの引数は、赤/緑/青/透明度の4つで、
     // 0から1の範囲の小数で指定します。指定した色が画面色になります。
     Gdx.gl.glClearColor(0, 0, 0.2f, 1);
     Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

     // カメラ用の配列をアップデートします
     camera.update();
  }
  ```
前述のように、今回はカメラの位置やアングルは変わりませんが、上記のように`render`メソッド内でカメラをアップデートする習慣にしましょう。

3. 最後に、以下のコードを`render`メソッドの末尾に追加して、バケツを画面内に描画します:
  ``` java
  @Override
  public void render() {
     // スクリーンをダーク・ブルーに塗りつぶします。
     // glClearColorの引数は、赤/緑/青/透明度の4つで、
     // 0から1の範囲の小数で指定します。指定した色が画面色になります。
     Gdx.gl.glClearColor(0, 0, 0.2f, 1);
     Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

     // カメラ用の配列をアップデートします
     camera.update();

     // SpriteBatchに、カメラで指定された座標系に
     // レンダリングするよう命令します
     batch.setProjectionMatrix(camera.combined);

     // 新しいバッチを開始して、バケツを描画します
     batch.begin();
     batch.draw(bucketImage, bucket.x, bucket.y);
     batch.end();
  }
  ```
画面内への画像の描画は、スプライトバッチ(SpriteBatch)に情報を渡して行います。

実行して確認すると、バケツが画面中央下に表示されるのが確認できますが、何も操作できません。
#### タッチでバケツを移動
`render`メソッド内に以下のコードを追加して、タッチでバケツを移動させられるようにします:
  ``` java
  @Override
  public void render() {
      // ..途中省略..

      // 新しいバッチを開始して、バケツを描画します
      batch.begin();
      batch.draw(bucketImage, bucket.x, bucket.y);
      batch.end();

      // ユーザーの入力を処理します
      if(Gdx.input.isTouched()) {
          Vector3 touchPos = new Vector3();
          touchPos.set(Gdx.input.getX(), Gdx.input.getY(), 0);
          camera.unproject(touchPos);
          bucket.x = touchPos.x - 64 / 2;
      }
  }
  ```
上記のコードでは、タッチが発生しているかどうかを確認し、タッチが発生している場合にはタッチの位置をカメラの座標空間内の位置に変換し、変換後の位置をバケツの位置として設定しています。

実行して画面を指で触れると、バケツの位置を左右に操作できることが確認できます。

### 水滴の追加
画面内に水滴を追加します<br/>
1. 最初に、水滴の位置を管理するための配列を用意します。水滴は画面内に複数表示するため、配列を使って管理します。`private Rectangle bucket;`の下に以下のように新しいプライベートフィールドを追加します:
  ``` java

  // ..以上省略..
  public class Drop extends ApplicationAdapter {
      private Texture dropImage;
      private Texture bucketImage;
      private Sound dropSound;
      private Music rainMusic;
      private OrthographicCamera camera;
      private SpriteBatch batch;
      private Rectangle bucket;
      private Array<Rectangle> raindrops;  // ← このコードを追加します
      // ..以下省略..
  ```
また、水滴を画面内に一定間隔で追加するために、以下のプライベートフィールドも`private Array<Rectangle> raindrops;`の下に追加します:
  ``` java
  private long lastDropTime;
  ```
このフィールドを使って、前回画面に水滴を追加した時間を記録し、それからどれだけの時間が経過したのかをチェックします<br/>
2. `Drop`クラスに、以下の`spawnRaindrop`メソッドを追加します:
  ``` java
  @Override
  public void create() {
      // ..途中省略..
  }

  private void spawnRaindrop() {
      Rectangle raindrop = new Rectangle();
      raindrop.x = MathUtils.random(0, 800-64);
      raindrop.y = 480;
      raindrop.width = 64;
      raindrop.height = 64;
      raindrops.add(raindrop);
      lastDropTime = TimeUtils.nanoTime();
  }

  @Override
  public void render() {
      // ..途中省略..
  }
  ```
`spawnRaindrop`メソッドでは、水滴が画面内の横方向のランダムの位置に生成されるように設定しています。縦方向の位置は画面上端に設定しています。水滴のサイズは、画像サイズと同じ64x64です。

また、水滴を生成した時間を`lastDropTime`に記録しています<br/>
3. `onCreate`メソッドの末尾に、以下のコードを追加します:
  ``` java
  public void create() {
      ..途中省略..

      // 水滴用の配列を生成し、最初の水滴を生成します
      raindrops = new Array<Rectangle>();
      spawnRaindrop();
  }
  ```
４． `render`メソッドの末尾に、以下のコードを追加します:
  ``` java
  @Override
  public void render() {
      // ..途中省略..

      // 新しい水滴を生成すべきかチェックします
      if(TimeUtils.nanoTime() - lastDropTime > 1000000000) spawnRaindrop();
  }
  ```
前回水滴を生成してから1秒(1000000000ナノ秒)以上経過しているかチェックし、経過している場合は、新しい水滴を生成する`spawnRaindrop`メソッドを呼び出しています<br/>
5. 4で追加したコードの下に、さらに以下のコードを追加します:
  ``` java
  @Override
  public void render() {
      // ..途中省略..

      // 新しい水滴を生成すべきかチェックします
      if(TimeUtils.nanoTime() - lastDropTime > 1000000000) spawnRaindrop();

      // 水滴を下に動かします。
      // 画面下端に到達した水滴や、バケツに触れた水滴は削除します。
      // 水滴がバケツに触れた場合は、水滴の効果音を再生します。
      Iterator<Rectangle> iter = raindrops.iterator();
      while(iter.hasNext()) {
          Rectangle raindrop = iter.next();
          raindrop.y -= 200 * Gdx.graphics.getDeltaTime();
          if(raindrop.y + 64 < 0) iter.remove();
          if(raindrop.overlaps(bucket)) {
              dropSound.play();
              iter.remove();
          }
      }
  }
  ```
`raindrops`配列からそれぞれの水滴の現在の位置を取り出し、`raindrop.y -= 200 * Gdx.graphics.getDeltaTime();`により水滴の次の位置を計算しています。

`if(raindrop.y + 64 < 0) iter.remove();`では、水滴が画面下端に到達したら、水滴を削除しています。

`raindrop.overlaps(bucket)`で水滴がバケツに触れているかどうかをチェックし、触れている場合は水滴の効果音を再生し、水滴を削除しています。<br/>
6. 最後に、`raindrops`配列中の各水滴の位置情報を使い、SpriteBatchを使って水滴画像を画面に描画します。`render`メソッドのSpriteBatchの部分に以下のコードを追加します:
``` java

  // 新しいバッチを開始して、バケツとすべての水滴を描画します
  batch.begin();
  batch.draw(bucketImage, bucket.x, bucket.y);
  for(Rectangle raindrop: raindrops) {                // ← このコードを追加します
      batch.draw(dropImage, raindrop.x, raindrop.y);  // ← このコードを追加します
  }                                                   // ← このコードを追加します
  batch.end();
```
### クリーンアップ
アプリが終了した際に、読み込んだゲームアセット等が適切に破棄されるように`dispose`メソッドに以下のようにコードを追加します:
  ``` java

  @Override
  public void dispose() {
      // 読み込んだリソースを破棄します
      dropImage.dispose();
      bucketImage.dispose();
      dropSound.dispose();
      rainMusic.dispose();
      batch.dispose();
  }
  ```

## ゲーム完成！
実行してみましょう。

画面を指でタッチすると、バケツが移動することが確認できます。また、バケツと水滴が触れると、水滴が落ちる効果音が鳴って水滴が消えることが確認できます。

これまでに書いたコードをもう一度見直して、ゲームの仕組みを解明してみましょう。

## ソースコード全体
今回作成したゲームの全ソースコードは以下の通りです:
### `AndroidLauncher.java`
``` java
package com.example.drop;

import android.os.Bundle;

import com.badlogic.gdx.backends.android.AndroidApplication;
import com.badlogic.gdx.backends.android.AndroidApplicationConfiguration;

public class AndroidLauncher extends AndroidApplication {
	@Override
	protected void onCreate (Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();
		config.useAccelerometer = false;  // 加速度センサーを無効にする
		config.useCompass = false;        // GPSセンサーを無効にする
		initialize(new Drop(), config);
	}
}
```
### `Drop.java`
```java
package com.example.drop;

import java.util.Iterator;

import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.Input.Keys;
import com.badlogic.gdx.audio.Music;
import com.badlogic.gdx.audio.Sound;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.OrthographicCamera;
import com.badlogic.gdx.graphics.Texture;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.math.MathUtils;
import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.math.Vector3;
import com.badlogic.gdx.utils.Array;
import com.badlogic.gdx.utils.TimeUtils;

public class Drop extends ApplicationAdapter {
   private Texture dropImage;
   private Texture bucketImage;
   private Sound dropSound;
   private Music rainMusic;
   private OrthographicCamera camera;
   private SpriteBatch batch;
   private Rectangle bucket;
   private Array<Rectangle> raindrops;
   private long lastDropTime;

   @Override
   public void create() {
      // 64x64サイズの水滴とバケツの画像を読み込みます
      dropImage = new Texture(Gdx.files.internal("droplet.png"));
      bucketImage = new Texture(Gdx.files.internal("bucket.png"));

      // 水滴の効果音と雨のBGMを読み込みます
      dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
      rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));

      // 雨のBGMを再生します
      rainMusic.setLooping(true);
      rainMusic.play();

      // カメラとSpriteBatchを生成します
      camera = new OrthographicCamera();
      camera.setToOrtho(false, 800, 480);
      batch = new SpriteBatch();

      // バケツをプログラムで扱うための四角形を生成します
      bucket = new Rectangle();
      bucket.x = 800 / 2 - 64 / 2; // 横方向の中心にバケツを配置します
      bucket.y = 20; // バケツの左下が画面下端から20離れた位置になるように配置します
      bucket.width = 64;
      bucket.height = 64;

      // 水滴用の配列を生成し、最初の水滴を生成します
      raindrops = new Array<Rectangle>();
      spawnRaindrop();
   }

   private void spawnRaindrop() {
      Rectangle raindrop = new Rectangle();
      raindrop.x = MathUtils.random(0, 800-64);
      raindrop.y = 480;
      raindrop.width = 64;
      raindrop.height = 64;
      raindrops.add(raindrop);
      lastDropTime = TimeUtils.nanoTime();
   }

   @Override
   public void render() {
      // スクリーンをダーク・ブルーに塗りつぶします。
      // glClearColorの引数は、赤/緑/青/透明度の4つで、
      // 0から1の範囲の小数で指定します。指定した色が画面色になります。
      Gdx.gl.glClearColor(0, 0, 0.2f, 1);
      Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

      // カメラ用の配列をアップデートします
      camera.update();

      // SpriteBatchに、カメラで指定された座標系に
      // レンダリングするよう命令します
      batch.setProjectionMatrix(camera.combined);

      // 新しいバッチを開始して、バケツとすべての水滴を描画します
      batch.begin();
      batch.draw(bucketImage, bucket.x, bucket.y);
      for(Rectangle raindrop: raindrops) {
         batch.draw(dropImage, raindrop.x, raindrop.y);
      }
      batch.end();

      // ユーザーの入力を処理します
      if(Gdx.input.isTouched()) {
         Vector3 touchPos = new Vector3();
         touchPos.set(Gdx.input.getX(), Gdx.input.getY(), 0);
         camera.unproject(touchPos);
         bucket.x = touchPos.x - 64 / 2;
      }

      // 新しい水滴を生成すべきかチェックします
      if(TimeUtils.nanoTime() - lastDropTime > 1000000000) spawnRaindrop();

      // 水滴を下に動かします。
      // 画面下端に到達した水滴や、バケツに触れた水滴は削除します。
      // 水滴がバケツに触れた場合は、水滴の効果音を再生します。
      Iterator<Rectangle> iter = raindrops.iterator();
      while(iter.hasNext()) {
         Rectangle raindrop = iter.next();
         raindrop.y -= 200 * Gdx.graphics.getDeltaTime();
         if(raindrop.y + 64 < 0) iter.remove();
         if(raindrop.overlaps(bucket)) {
            dropSound.play();
            iter.remove();
         }
      }
   }

   @Override
   public void dispose() {
      // 読み込んだリソースを破棄します
      dropImage.dispose();
      bucketImage.dispose();
      dropSound.dispose();
      rainMusic.dispose();
      batch.dispose();
   }
}
```

## ゲームを発展させよう
* [タッチの代わりにスマートフォンの傾きを利用してバケツを操作する](https://github.com/kojima/app-creator-challenge/wiki/Extending-the-Android-game-version-1)
* [ゲーム画面の切り替え＆ゲームスコアの表示](https://github.com/kojima/app-creator-challenge/wiki/Extending-the-Android-game-version-2)

## 参考: ゲームアセット
* <a href="https://www.box.com/s/peqrdkwjl6guhpm48nit" target="_blank">水滴画像</a>
* <a href="https://www.box.com/s/605bvdlwuqubtutbyf4x" target="_blank">バケツ画像</a>
* <a href="http://www.freesound.org/people/junggle/sounds/30341/" target="_blank">水滴が落ちる音</a> (<a href="https://creativecommons.org/licenses/by/3.0/" target="_blank">CC 3.0</a>)
* <a href="http://www.freesound.org/people/acclivity/sounds/28283/" target="_blank">雨の音</a> (<a href="https://creativecommons.org/licenses/by/3.0/" target="_blank">CC 3.0</a>)

### フリー利用可能なゲームアセット (※各アセットのライセンス要確認)
* <a href="http://opengameart.org/" target="_blank">OpenGameAsset.org</a>
* <a href="http://www.freesound.org/" target="_blank">FreeSound.org</a>