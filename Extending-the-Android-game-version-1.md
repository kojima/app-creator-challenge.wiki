# スマートフォンの傾きを利用する
スマートフォンの傾きを利用して、[バケツで水滴をキャッチするゲーム](https://github.com/kojima/app-creator-challenge/wiki/Android-game)のバケツを操作します

## 加速度センサーを利用する
### `AndroidLauncher`クラスの設定を変更する
加速度センサーの利用を有効にすることで、ゲーム中で傾き情報を利用できるようにします。

1. プロジェクトパネルの中から、__AndroidLauncher__をダブルクリックします
2. `AndroidLauncher`クラスの`onCreate`メソッドを以下のように書き換えます:
  ``` java

  @Override
  protected void onCreate (Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();
      config.useAccelerometer = true;   // 加速度センサーを有効にする   ← falseからｔrueに変更します
      config.useCompass = false;        // GPSセンサーを無効にする
      initialize(new Drop(), config);
  }
  ```

### 傾きを利用してバケツを移動させる
`Drop`クラスの`render`メソッド内で加速度センサーから傾き情報を取得し、バケツを移動させる処理を行います。

1. プロジェクトパネルの中から、__Drop__をダブルクリックします
1. `render`メソッドに以下のようにコードを追加します:
  ``` java

  @Override
  public void render() {

      // ..途中省略..

      // ユーザーの入力を処理します
      if(Gdx.input.isTouched()) {
          Vector3 touchPos = new Vector3();
          touchPos.set(Gdx.input.getX(), Gdx.input.getY(), 0);
          camera.unproject(touchPos);
          bucket.x = touchPos.x - 64 / 2;
      }

      // ↓ 以下を追加    この行は書きません
      // 傾きが一定(0.2)より大きい場合
      if (Math.abs(Gdx.input.getAccelerometerY()) > 0.2) {
          // 傾いた分だけバケツを横方向に移動する
          bucket.x += 200 * Gdx.input.getAccelerometerY() * Gdx.graphics.getDeltaTime();
      }
      // ↑ 以上を追加    この行は書きません

      // 新しい水滴を生成すべきかチェックします
      if(TimeUtils.nanoTime() - lastDropTime > 1000000000) spawnRaindrop();

      // ..途中省略..

  }
  ```
2. バケツが画面外に出ていってしまわないように、`render`メソッドにさらに以下のコードを追加します
  ``` java

  @Override
  public void render() {

      // ..途中省略..

      // 傾きが一定(0.2)より大きい場合
      if (Math.abs(Gdx.input.getAccelerometerY()) > 0.2) {
          // 傾いた分だけバケツを横方向に移動する
          bucket.x += 200 * Gdx.input.getAccelerometerY() * Gdx.graphics.getDeltaTime();
      }

      if (bucket.x < 0) {               // バケツが画面左端より左に移動した場合
          bucket.x = 0;
      } else if (bucket.x > 800 - 64) { // バケツが画面右端より右に移動した場合
          bucket.x = 800 - 64;
      }

      // ..途中省略..

  }
  ```
3. 実行してスマートフォンを傾けてみると、傾けた方向にバケツが動くことが確認できます