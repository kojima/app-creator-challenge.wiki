# 画面遷移&スコア表示
[水滴をキャッチするゲーム](https://github.com/kojima/app-creator-challenge/wiki/Android-game)に画面遷移(画面の切り替え)とスコア表示を加えます。

画面遷移は、あらゆるゲームにおいて必要な仕組みです。また、スコア表示もゲームを盛り上げる重要な要素です。

## メインメニュー画面(`MainMenuScreen`)の作成
メインメニュー画面(`MainMenuScreen`)は、ゲームのスタート画面です。ゲームのタイトルを表示したり、ゲームメニューを表示したりします。

最初に、メインメニュー画面を処理する`MainMenuScreen`クラスを作成します:

1. AndroidStudioの「File > New > Java Class」をクリックします
2. 「Create New Class」ダイアログ中に以下の内容を入力します:
 * Name: __MainMenuScreen__
 * Kind: __Class__
 * Superclass: 空欄
 * Interface(s): __com.badlogic.gdx.Screen__
 * Package: __com.example.drop__
 * Visibility: __Public__
 * Modifiers: __None__
3. 「OK」をクリックします

## `MainMenuScreen`クラスのコンストラクタの実装
コンストラクタとは、`MainMenuScreen`クラスが利用される時に、最初に呼び出される処理です。

`MainMenuScreen`を以下のようにプログラムします:
  ``` java
  package com.example.drop;

  import com.badlogic.gdx.Screen;
  import com.badlogic.gdx.graphics.OrthographicCamera;

  /**
   * Created by hide on 2016/11/02.
   */

  public class MainMenuScreen implements Screen {

      final Drop game;

      OrthographicCamera camera;

      public MainMenuScreen(final Drop game) {
          this.game = game;

          camera = new OrthographicCamera();
          camera.setToOrtho(false, 800, 480);
      }

      @Override
      public void render(float delta) {
      
      }

      @Override
      public void resize(int width, int height) {

      }

      @Override
      public void pause() {

      }

      @Override
      public void resume() {

      }

      @Override
      public void show() {

      }

      @Override
      public void hide() {

      }

      @Override
      public void dispose() {

      }
  }
  ```

## `Drop`クラスの変更
既にプログラムした`Drop`クラスを、以下のようにプログラムしなおします:
  ``` java
  package com.example.drop;

  import com.badlogic.gdx.Game;
  import com.badlogic.gdx.graphics.g2d.BitmapFont;
  import com.badlogic.gdx.graphics.g2d.SpriteBatch;

  public class Drop extends Game {

	public SpriteBatch batch;
	public BitmapFont font;

	public void create() {
		batch = new SpriteBatch();

		// LibGDXのデフォルトフォント(Arial)を利用します
		font = new BitmapFont();
		this.setScreen(new MainMenuScreen(this));
	}

	public void render() {
		super.render();	// 重要！ 書き忘れ注意
	}

	public void dispose() {
		// 読み込んだリソースを破棄します
		batch.dispose();
		font.dispose();
  	}
  }
  ```

## ゲーム画面(`GameScreen`)の作成
ゲーム画面(`GameScreen`)は、ゲームのプレイ画面です。

ゲーム画面を処理する`GameScreen`クラスを作成します:

1. AndroidStudioの「File > New > Java Class」をクリックします
2. 「Create New Class」ダイアログ中に以下の内容を入力します:
 * Name: __GameScreen__
 * Kind: __Class__
 * Superclass: 空欄
 * Interface(s): __com.badlogic.gdx.Screen__
 * Package: __com.example.drop__
 * Visibility: __Public__
 * Modifiers: __None__
3. 「OK」をクリックします

## `GameScreen`クラスのコンストラクタの実装
`GameScreen`を以下のようにプログラムします:
  ``` java
  package com.example.drop;

  import com.badlogic.gdx.Screen;
  import com.badlogic.gdx.graphics.OrthographicCamera;

  /**
   * Created by hide on 2016/11/02.
   */

  public class GameScreen implements Screen {

    final Drop game;

    OrthographicCamera camera;

    public GameScreen(final Drop game) {
        this.game = game;

        camera = new OrthographicCamera();
        camera.setToOrtho(false, 800, 480);
    }

    @Override
    public void render(float delta) {

    }

    @Override
    public void resize(int width, int height) {

    }

    @Override
    public void pause() {

    }

    @Override
    public void resume() {

    }

    @Override
    public void show() {

    }

    @Override
    public void hide() {

    }

    @Override
    public void dispose() {

    }
  }
  ```

## `MainMenuScreen`の`render`メソッドのプログラム
`render`メソッドは、画面に表示する内容を処理するメソッドです。

画面をタップすると、ゲーム画面(`GameScreen`)に切り替わるようにします。

`MainMenuScreen`の`render`メソッドを以下のようにプログラムします:
  ``` java
    @Override
    public void render(float delta) {
        Gdx.gl.glClearColor(0, 0, 0.2f, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

        camera.update();
        game.batch.setProjectionMatrix(camera.combined);

        game.batch.begin();
        game.font.draw(game.batch, "Welcome to Drop!!!", 100, 150);
        game.font.draw(game.batch, "Tap anywhere to begin!", 100, 100);
        game.batch.end();

        // 画面がタッチされたら、ゲーム画面に切り替えます
        if (Gdx.input.isTouched()) {
            game.setScreen(new GameScreen(game));
            dispose();
        }
    }
  ```

## ゲーム画面(`GameScreen`)のプログラム
ゲームプレイ画面を処理するために、`GameScreen`クラスを以下のようにプログラムします:
  ``` java
  package com.example.drop;
  
  import com.badlogic.gdx.Gdx;
  import com.badlogic.gdx.Screen;
  import com.badlogic.gdx.audio.Music;
  import com.badlogic.gdx.audio.Sound;
  import com.badlogic.gdx.graphics.GL20;
  import com.badlogic.gdx.graphics.OrthographicCamera;
  import com.badlogic.gdx.graphics.Texture;
  import com.badlogic.gdx.math.MathUtils;
  import com.badlogic.gdx.math.Rectangle;
  import com.badlogic.gdx.math.Vector3;
  import com.badlogic.gdx.utils.Array;
  import com.badlogic.gdx.utils.TimeUtils;
  
  import java.util.Iterator;
  
  /**
   * Created by hide on 2016/11/02.
   */
  
  public class GameScreen implements Screen {
  
      final Drop game;
  
      private Texture dropImage;
      private Texture bucketImage;
      private Sound dropSound;
      private Music rainMusic;
      private OrthographicCamera camera;
      private Rectangle bucket;
      private Array<Rectangle> raindrops;
      private long lastDropTime;
  
      public GameScreen(final Drop game) {
          this.game = game;
  
          // 64x64サイズの水滴とバケツの画像を読み込みます
          dropImage = new Texture(Gdx.files.internal("droplet.png"));
          bucketImage = new Texture(Gdx.files.internal("bucket.png"));
  
          // 水滴の効果音と雨のBGMを読み込みます
          dropSound = Gdx.audio.newSound(Gdx.files.internal("drop.wav"));
          rainMusic = Gdx.audio.newMusic(Gdx.files.internal("rain.mp3"));
  
          // 雨のBGMを読み込みます
          rainMusic.setLooping(true);
  
          // カメラを生成します
          camera = new OrthographicCamera();
          camera.setToOrtho(false, 800, 480);
  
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
      public void render(float delta) {
          // スクリーンをダーク・ブルーに塗りつぶします。
          // glClearColorの引数は、赤/緑/青/透明度の4つで、
          // 0から1の範囲の小数で指定します。指定した色が画面色になります。
          Gdx.gl.glClearColor(0, 0, 0.2f, 1);
          Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
  
          // カメラ用の配列をアップデートします
          camera.update();
  
          // SpriteBatchに、カメラで指定された座標系に
          // レンダリングするよう命令します
          game.batch.setProjectionMatrix(camera.combined);
  
          // 新しいバッチを開始して、バケツとすべての水滴を描画します
          game.batch.begin();
          game.batch.draw(bucketImage, bucket.x, bucket.y);
          for(Rectangle raindrop: raindrops) {
              game.batch.draw(dropImage, raindrop.x, raindrop.y);
          }
          game.batch.end();
  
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
      public void resize(int width, int height) {
  
      }
  
      @Override
      public void pause() {
  
      }
  
      @Override
      public void resume() {
  
      }
  
      @Override
      public void show() {
          // ゲーム画面が表示されたらBGMの再生を開始します
          rainMusic.play();
      }
  
      @Override
      public void hide() {
  
      }
  
      @Override
      public void dispose() {
          // 読み込んだリソースを破棄します
          dropImage.dispose();
          bucketImage.dispose();
          dropSound.dispose();
          rainMusic.dispose();
      }
  }
  ```
実行すると、画面左下に'Welcome to Drop!!!(ようこそ水滴ゲームへ!!!) Tap anywhere to begin!(タップしてゲームスタート!)'と表示され、画面をタップすると水滴キャッチゲームが開始します。

## スコアの追加
1. ゲーム画面(`GameScreen`)にバケツがキャッチした水滴の数をスコアとして表示します。<br/>
`GameScreen`クラスに、スコア管理用のフィールドを追加します:
  ``` java

  // ..以上省略..
  public class GameScreen implements Screen {

      final Drop game;

      private Texture dropImage;
      private Texture bucketImage;
      private Sound dropSound;
      private Music rainMusic;
      private OrthographicCamera camera;
      private Rectangle bucket;
      private Array<Rectangle> raindrops;
      private long lastDropTime;
      private int dropsGathered = 0;  // ← このフィールドを追加します

      // ..以下省略..
  ```
2. `render`メソッドに以下のようにコードを追加します:
  ``` java
    @Override
    public void render(float delta) {

        // ..途中省略..

        // 新しいバッチを開始して、バケツとすべての水滴を描画します
        game.batch.begin();
        game.font.draw(game.batch, "Drops Collected: " + dropGathered, 0, 480);  // ← この行を追加します: スコアを表示するプログラム
        game.batch.draw(bucketImage, bucket.x, bucket.y);
        for(Rectangle raindrop: raindrops) {
            game.batch.draw(dropImage, raindrop.x, raindrop.y);
        }
        game.batch.end();

        // ..途中省略..

        // 水滴を下に動かします。
        // 画面下端に到達した水滴や、バケツに触れた水滴は削除します。
        // 水滴がバケツに触れた場合は、水滴の効果音を再生します。
        Iterator<Rectangle> iter = raindrops.iterator();
        while(iter.hasNext()) {
            Rectangle raindrop = iter.next();
            raindrop.y -= 200 * Gdx.graphics.getDeltaTime();
            if(raindrop.y + 64 < 0) iter.remove();
            if(raindrop.overlaps(bucket)) {
                dropGathered++;  // ← この行を追加します: スコアを1点増やすプログラム
                dropSound.play();
                iter.remove();
            }
        }
    }
  ```
実行してゲームをプレイすると、バケツで水滴をキャッチする毎に画面左上のスコアが増えることが確認できます。