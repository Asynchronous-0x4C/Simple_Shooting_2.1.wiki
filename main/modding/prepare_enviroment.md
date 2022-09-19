# 環境の準備
ここでは、Simple_shooting_2.1を弄るための環境の準備について説明していきます。
## 1. Processing4のダウンロード
まずは、Processing4をダウンロードします。
<br>[ダウンロードページ](https://processing.org/download)
## 2. ライブラリの追加
1. Processingをダウンロードしたら、まずは```Document\Processing\libraries```を開いておきます。
2. 次に、最新版のSimple_shooting_2.1のソフトウェアの方をダウンロードし、libというフォルダの中にあるantlr.jar、JOCL.jar、JOCL_2_0_4-windows-x86_64.dll、parser.jarを適当な場所に移しておきます。
3. 最後に、一番初めに開いておいた```Document\Processing\libraries```の中に、JOCLの場合は```antlr\library```というディレクトリを作成した中にJOCL.jarとJOCL_2_0_4-windows-x86_64.dllを入れ、他のものも```ファイルの名前\library\ファイルの名前.jar```となるようにすれば、ソースコードをProcessingで実行出来るようになります。
<br>もし分からない場合は、processing 外部ライブラリ 追加 と検索したら分かりやすいサイトが見つかると思います。
<br>↓完成した時の```Document\Processing\libraries```
![lib_file](/img/lib_file.png)
## 3. ソースコードのダウンロード/実行
Releasesから下の方にあるSimple_shooting_2.1のソースコードをダウンロードし、Processingで開いて実行できれば環境の準備は終わりです。
<br>これで、晴れてSimple_shooting_2.1を弄ることができます。