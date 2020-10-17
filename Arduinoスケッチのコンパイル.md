## Boardの選択
STEP400はArduino Zero互換です。Arduino IDEのBoard Manegerから、"Arduino SAMD Boards (32-bits ARM Cortex-M0+)" をインストールしてください。この手順は以下のページが参考になります。

[Getting started with the Arduino Zero](https://www.arduino.cc/en/Guide/ArduinoZero)


## ライブラリのインストール
### インストールするライブラリ
以下のライブラリをArduino IDEの「ライブラリを管理...」よりインストールします。ライブラリをインストールする詳しい手順は[こちら](https://www.arduino.cc/en/guide/libraries)を参照してください。
- [OSC Library](https://github.com/CNMAT/OSC)
- [ArduinoJSON](https://arduinojson.org/)
- [Adafruit SleepyDog Arduino Library](https://github.com/adafruit/Adafruit_SleepyDog)
- [Ponoor PowerSTEP01 Library](https://github.com/ponoor/Ponoor_PowerSTEP01_Library)

### OSC libraryの注意点
OSCのためのライブラリはいくつか種類がありますが、CNMATの[OSC Library](https://github.com/CNMAT/OSC)をインストールします。Arduino IDEの「ライブラリを管理」から "OSC" という名称のライブラリをインストールしてください。製作者が組織名のCNMATではなく、Adrian Freed, Yotam Mann という個人名で表示されていますのでご注意ください。

![](http://ponoor.com/manage/wp-content/uploads/2020/09/OSC_library_manager.png)

## スケッチのコンパイル
レポジトリのファイルは、Visual Studio のプラグイン ([VisualMicro](https://www.visualmicro.com/)) のファイルが一緒にアップされていますが、そのまま Arduino IDE から開くことができます。
スケッチはこちらのファイルです。
https://github.com/kanta/STEP400_prototype/tree/master/rev4/STEP400_proto_r4_firmware/STEP400_proto_r4_firmware

Arduino IDEでボード "Arduino Zero (Native USB port)" を選択し、コンパイルしてください。

## 書き込み時の留意点
- 基板にUSBのみを接続した場合、スケッチの書き込みはできますが、モータドライバのチップが起動しないので、ドライバとメッセージのやり取りが発生する操作はできません。
- Arduino Zero の癖なのか、書き込みに失敗することがあるようです。その場合はRESETスイッチをダブルクリックして、bootloaderモードにして再試行してみてください。bootloaderモードではスケッチは起動せず、Lがゆっくりフェードする状態になります。また通常時とは別のシリアルポートになりますので、選択しなおしてください。