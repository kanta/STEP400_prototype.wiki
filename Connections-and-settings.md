## Power connection
### Available power supplies
The STEP400 is capable of inputting from 12V DC to 72V DC. This voltage is supplied directly to the motor driver. It is also stepped down to 5V and 3.3V on the board for control power.
If a PC or other device is connected to the USB port, only the control power is supplied. The required current depends on the type and number of motors and drive voltage.

If you are going to arrange for a power supply, it is better to choose one that can flow at least 3A at 24V. It can be used for a wide variety of purposes.
![Power Supply](http://ponoor.com/manage/wp-content/uploads/2020/08/IMG_0167.jpg)

### Power supply terminals
The terminal has four screw types, two on the left hand side are negative and two on the right hand side are positive. The screw diameter is M3. The core wire of the cable can be directly tightened, but special terminals can be used for a more secure connection.
The following are examples of compatible terminals;

- NICHIFU TMEX1.25-3N
![Power Input Polarity](http://ponoor.com/data/img/STEP400/STEP400_powerin.jpg)

## Motor connection
STEP400はバイポーラ型ステッピングモータで、相電流が5A程度以下のものが使用可能です。
使用可能なモータの例についてはこちらを参照してください。
The STEP400 can be used with bipolar stepping motors with a phase current of around 5A or less.
Please refer to this page for examples of usable motors.

### 接続端子
![motor connector](http://kanta.but.jp/ponoor.com/data/img/STEP800/STEP800_motorcon_1.JPG)
基板上は3.81mm（0.150インチ）ピッチのヘッダ（ユーロスタイル・ターミナルブロック）になっています。嵌合するコネクタには以下のものがあります。

- TE Connectivity AMP Connectors 284507-4
- Ningbo Kangnex Elec WJ15EDGK-3.81-4P

![Bridge Outputs pin assign](http://ponoor.com/data/img/STEP400/STEP400_bridgeOut.jpg)
接続端子は、左から順に A1, A2, B2, B1 です。A1とA2のペアに一つのコイル、B1とB2のペアにもう一つのコイルがつながるようにします。ペア同士が入れ替わったりペアの中で配線が逆になると、モータ回転方向が逆になります。基板全体で接続ルールが統一されていると使用時に便利です。


## センサ/スイッチの接続
各軸に対してHOMEとLIMITの2つの端子があり、センサやスイッチを接続できます。各端子の役割は以下のようになっています。

### HOME
原点検出用入力端子です。ステッピングモータは自分の位置を検出することができないため、別途センサを使って起動時に原点復帰の動作が必要です。
モータドライバICに直接接続されていて、ドライバでの座標管理に使用することができます。入力端子はドライバIC内部で3.3Vでプルアップされています。

### LIMIT
原点とは別に、動作範囲のリミットセンサなどに使用可能な端子です。設定でモータを停止する機能を持たせることもできますが、全く独立して使用することもできます。
入力端子は3.3Vにプルアップされています。

### 接続端子
JST（日本圧着端子製造株式会社）のXAシリーズコネクタです。適合するコネクタは下記を参照してください。

| 品名 | 型番 | 備考 |
| ---- | ---- | ---- |
| （参考）基板ポスト | B03B-XASK-1 (LF)(SN) | 基板上へ実装されている部品|
| ハウジング | XAP-03V-1 | 差し込むコネクタ部本体 |
| コンタクト | BXA-001T-P0.6 | ハウジングへ挿入する接続部 |

### ピン配置
ピン配置はHOMEとLIMIT共通です。

| ピン番号 | 機能 |
| ---- | ---- |
| 1 | GND |
| 2 | SW/センサ入力 |
| 3 | 5V出力 | 

ドライバ側は、入力端子がHigh(3.3v)からLow(0V)に遷移したタイミングで反応しますので、通常時に接点が開いている（ノーマルオープン）状態になるように機構とセンサ（またはスイッチ）を組み合わせる必要があります。

## DIPスイッチの設定
STEP400のIDを設定します。IDはOSCメッセージの返答に使われるほか、IPアドレスや送信ポート番号にも反映されます。  
IDは2進数で設定します。DIPスイッチによる2進数での設定はこちらが参考になります。  
[ディップスイッチによるチャンネル設定](https://www.soundhouse.co.jp/howto/light/dmx-dip/)


## ネットワークの設定
### 初期設定
| 項目 | 初期値 |
| ---- | ---- |
| IPアドレス | 10.0.0.100+ID |
| MACアドレス | 0x60, 0x95, 0xCE, 0x10, 0x02, 0x00+ID |
| 返信先アドレス | 10.0.0.10 |
| OSC受信ポート | 50000 |
| OSC送信ポート | 50100+ID |

### MACアドレス
STEP400には個別のMACアドレスを割り振っていますが、初期値は上記の通りになっています。使用開始時にMACアドレスの設定をお願いします。

### SETUPスイッチ
このスイッチを押しながらリセットあるいは電源投入をすると、セットアップモードに入る、という機能を作る予定ですが、まだ機能が実装されていないので現状では押しても何も起きません！ネットワーク設定を変更する場合はファームウェアを直接書き換えて書き込みなおす必要があります。

### microSDカード
同じくまだ何も作っていないのですが、設定をSDカード経由でできる方法を検討中です。
