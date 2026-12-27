# Meridian — Pixel Watch 用ウォッチフェイス

アナログ針と必要な情報をすっきりまとめた、Pixel Watch（初代 / 2 / 3 / 4）向けのハイブリッド型ウォッチフェイスです。
Google 推奨の **Watch Face Format (WFF) v1** で作っているため、コードを含まず、電池への負担が小さいのが特長です。

![preview](watchface/src/main/res/drawable-nodpi/preview.png)

## 表示内容

上半分に 4 つの情報、下半分をカレンダー専用にしたレイアウトです。

| 位置 | 内容 | 補足 |
|---|---|---|
| 一番上 | 日付と曜日（例：11月23日 月） | |
| 上段の左 | 天気 | コンプリケーション。最初は空なので、カスタマイズ画面で天気アプリを選ぶ |
| 上段の右 | 心拍数（選択式） | コンプリケーション。初期状態（「なし」）では心拍数を表示し、計測値がないときは `--`。ほかの情報にも変更できる |
| 中段の左 | バッテリー残量 ＋ 左のゲージ | 15% 以下で数値とゲージが赤、充電中は数値がテーマカラーになる |
| 中段の右 | 歩数 ＋ 右のゲージ | ゲージは歩数目標に対する達成率。10,000 歩以上は数値を少し小さく表示 |
| 下半分 | 次の予定 | コンプリケーション。枠なしで、時刻と予定名（2 行まで）を大きく表示 |
| 針 | 時針・分針・秒針 | 時針と分針はスケルトン風のスリット入り。秒針はテーマカラー |

## カスタマイズ（ウォッチフェイスを長押し →「カスタマイズ」）

- **テーマカラー**: シャンパン / グレイシャー / セージ / コーラル / ラベンダー / グラファイト
- **秒針**: オン / オフ
- **バッテリー / 歩数ゲージ**: オン / オフ
- **天気の枠・心拍数の枠**: 天気、日の出・日の入り、タイマーなどを選べます（短いテキスト・アイコン・進捗リングの形式に対応）。心拍数の枠は「なし」にすると、ウォッチフェイス内蔵の心拍数を表示します
- **下半分の枠**: 次の予定のほか、長いテキストに対応したコンプリケーションを選べます

![themes](docs/preview_sheet.png)

左から「シャンパン、グレイシャー、セージ、コーラル」「ラベンダー、グラファイト、常時表示（AOD）、低バッテリー時」の順です。

### 常時表示（アンビエント）モード
画面の焼き付きと電池消費を抑えるため、秒針・目盛り・ゲージ・上半分の 4 つの丸枠は非表示になり、日付とカレンダーは減光して表示します。

## プロジェクト構成

```
tools/generate.py                       デザインの元データ（XMLとプレビュー画像を生成）
watchface/src/main/res/raw/watchface.xml  ウォッチフェイス本体（自動生成。直接編集しない）
watchface/src/main/res/values*/strings.xml 表示文字列（英語・日本語、自動生成）
watchface/src/main/res/xml/watch_face_info.xml
watchface/src/main/AndroidManifest.xml
.github/workflows/build.yml             CI（公式バリデータでの検証と APK / AAB のビルド）
```

### デザインを変更するとき
`tools/generate.py` の定数（寸法・色・テーマ）を編集してから、次のコマンドを実行します。

```bash
pip install pillow          # プレビュー画像の生成に使う
python3 tools/generate.py   # XML・文字列・プレビュー画像をまとめて再生成
```

## ビルドとインストール

### GitHub Actions を使う（おすすめ）
push するたびに CI が次の処理を行います。

1. `watchface.xml` が生成スクリプトの出力と一致しているか確認する
2. Google 公式の WFF バリデータで XML を検証する
3. デバッグ APK とリリース AAB をビルドし、Artifacts（`meridian-watchface`）として保存する

### ローカルでビルドする
Android Studio（または Android SDK と JDK 17）がある環境で、次のコマンドを実行します。

```bash
./gradlew :watchface:assembleDebug
```

### Pixel Watch にインストールする
1. ウォッチで「設定 → システム → デバイス情報 → バージョン」を開き、「ビルド番号」を 7 回タップして開発者向けオプションを有効にする
2. 「開発者向けオプション → ワイヤレスデバッグ」をオンにする
3. PC から次のコマンドを実行する
   ```bash
   adb pair <IP>:<ペア設定用ポート>     # ウォッチに表示されたコードを入力
   adb connect <IP>:<ポート>
   adb install -r watchface/build/outputs/apk/debug/watchface-debug.apk
   ```
4. ウォッチフェイスを長押しし、一覧から「Meridian」を選ぶ

### インストールとスクリーンショットを自動で行う（Windows）
`tools/watch-install.ps1` を使うと、`adb connect` のあとの作業をまとめて実行できます。
1. ダウンロードフォルダにある最新の `meridian-watchface*.zip` を展開する（すでに展開済みなら最新の APK を使う）
2. 上書きインストールする（`adb install -r`）
3. Meridian をウォッチフェイスに設定し、画面を点灯する
4. スクリーンショットをダウンロードフォルダに保存して開く

```powershell
adb connect 192.168.x.x:ポート
powershell -ExecutionPolicy Bypass -File .\watch-install.ps1
# スクリーンショットだけ撮るとき
powershell -ExecutionPolicy Bypass -File .\watch-install.ps1 -ScreenshotOnly
```

### 更新するとき
テスト用の署名鍵（`watchface/debug.keystore`）を固定しているので、新しい APK は `adb install -r` で上書きインストールできます。アンインストールは不要で、テーマなどの設定も残ります。
この鍵はテスト専用です。Google Play で公開するときは使わないでください。

## Google Play で公開するとき
- `watchface/build.gradle.kts` の `applicationId` と `namespace` を、自分専用の ID に変更してください
- リリース用の署名鍵を用意し、AAB に署名してください
- 必要に応じて `tools/generate.py` の `PREVIEW_TIME` やプレビュー画像を調整してください

## 動作要件
- Wear OS 4（API 33）以降。Pixel Watch（初代 / 2 / 3 / 4）が対象です
- 初代 Pixel Watch で使う場合は、システムアップデートで Wear OS 4 以降にしてください（「設定 → システム → デバイス情報 → バージョン」で確認できます）
- 心拍数と歩数は、端末の権限設定によっては、初回に許可を求められるか、許可するまで表示されません
