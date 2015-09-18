Firefox OS をアドオンを使って可愛く作り替えるためのメモ共有 Wiki です。

## 開発・テスト環境
Firefox OS のアドオン機能はまだ開発初期段階であり、試すには Firefox と Firefox OS シミュレータの最新開発版ビルドが必要になります。Firefox Nightly をダウンロード、インストールて起動したら、Firefox OS Simulator の xpi (拡張機能パッケージ) ファイルのリンクをクリックしインストールしてください。xpi ファイルをダウンロード済みの場合は Firefox Nightly のウィンドウにドラッグアンドドロップすればインストールできます。

* [Firefox Nightly](https://nightly.mozilla.org/)
  * [リリース版](https://www.mozilla.org/ja/firefox/channel/#firefox)、[ベータ版](https://www.mozilla.org/ja/firefox/channel/#beta)、[Develoepr Edition](https://www.mozilla.org/ja/firefox/channel/#developer) ではなく [Firefox Nightly ビルド](https://nightly.mozilla.org/) をご利用ください。
* [Firefox OS Simulator](http://ftp.mozilla.org/pub/mozilla.org/b2g/nightly/latest-mozilla-central/)
  * [Windows 用 (fxos-simulator-2.5-win32.xpi)](http://ftp.mozilla.org/pub/mozilla.org/b2g/nightly/latest-mozilla-central/fxos-simulator-2.5-win32.xpi)
  * [Mac 用 (fxos-simulator-2.5-mac64.xpi)](http://ftp.mozilla.org/pub/mozilla.org/b2g/nightly/latest-mozilla-central/fxos-simulator-2.5-mac64.xpi)

実機で試したい場合は Firefox OS 開発用端末に Spark を有効にした Firefox OS の最新ビルドを入れてください。

## シュミレータでの開発手順
* アドオンインストール手順
  * アドオンを作る
  * WebIDE の Open Packaged App... でプロジェクトを追加
  * WebIDE の MY PROJECTS でアドオンをインストール
  * シミュレータの環境設定 (Settings) -> Add-ons でアドオンを有効化
  * 対象アプリを起動して確認
* アドオンの更新手順
  * アドオンを書き換える
  * WebIDE の MY PROJECTS でアドオンを再インストール
  * シュミレータのホーム長押しで対象アプリを終了
  * 対象アプリを再度起動
* System を変更するアドオンの更新手順
  * アドオンを書き換える
  * WebIDE の MY PROJECTS でアドオンを再インストール
  * WebIDE の RUNTIME APPS で System をリロード (シミュレータの再起動は不要)

## トラブルシューティング
* アドオンから読み込んだ js/css の内容が WebIDE から確認、修正できない
  * 2015/09 時点での制限事項です。いつか確認できるようになると期待しましょう。
* Simulator 再起動時に System を変更するアドオンが動かない
  * そういうこともあるようです。その場合も環境設定 (Settings) -> Add-ons で一旦無効化してから再度有効化することで読み込まれるハズです。
