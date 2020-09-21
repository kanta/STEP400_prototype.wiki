## Ovewview
If you insert the micoSD card with a configuration file written in it into STEP400, you can initialize it with the settings written in the file at boot.
The configuration files can be exported using the Config Tool.

If you boot without a microSD card inserted, the default values written in the firmware will be used.

## Preparing the microSD card
Only microSD or microSDHC cards can be used, and they must be formatted in FAT16 or FAT32. The file name is limited to 8 characters and the extension is limited to 3 characters.

詳しくは [SDライブラリのリファレンス](https://www.arduino.cc/en/Reference/SD)を参照してください。

## 設定ツール (Config Tool)
設定ファイルはHTMLとJavaScriptによって構成されています。こちらにあるファイルを使用してください。（現在パッケージを準備中です）
https://github.com/kanta/STEP400_prototype/tree/master/rev4/configTool

ページの一番上で、過去に書きだした設定ファイルを読み込むことができます。
設定はページ末尾の "Export" ボタンを押してダウンロードしてください。ファイル名は `config.txt`です。ファイル形式はJSONですが、拡張子が3文字までしか使えないため`.json`ではなく`.txt`になっています。

このファイルをmicroSDカードの一番上の階層へコピーしたうえでSTEP400に差し込みます。この状態で起動、あるいはリセットしてください。設定は起動時にのみ読み込まれます。