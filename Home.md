リリース実施前の修正について付記します。<br />
このバージョンは包括的な検証は行っていないため、利用に際してはこれを踏まえ十分な確認を行ってください。<br />

mwx ライブラリの更新方法は https://mwx.twelite.info/revisions を参照ください。<br />
MWSDKライブラリの更新（依存MWSDKバージョンまたはより新しいもの）が必要になる場合があります。更新方法は https://sdk.twelite.info/latest を参照ください。

***

## [0.1.6b4]
* 商・余を計算する div100() をSerial等へ出力できるようにした (https://mwx.twelite.info/v/latest/api-reference/functions-1/utility/div100)
* smplbuf<> 配列クラスの実装変更。消費メモリの削減などを目的としてmwx::streamの継承をやめ、別途継承クラスとヘルパークラス定義した (https://mwx.twelite.info/v/latest/api-reference/classes/smplbuf)
* mwx_printf() mwx_snprintf() の関数を追加した (https://mwx.twelite.info/v/latest/api-reference/functions-1/utility/printf-utils)
* the_twelite.stop_watchdog(), the_twelite.restart_watchdog() を追加した (https://mwx.twelite.info/v/latest/api-reference/predefined_objs/the_twelite)
* mwx::stream のメンテナンス: operator bool() の廃止。読み出しタイムアウトの設定で 0xff を指定した場合(.set_timeout(0xff))タイムアウトを無効に。その他 << 演算子の定義を追加。(https://mwx.twelite.info/v/latest/api-reference/classes/twe-stream)

***

## [0.1.6b3]
* NOTICE PAL / PCA9632 のサポートを追加 (解説 https://mwx.twelite.info/v/latest/boards/pal/pal_notice, サンプル https://github.com/monowireless/Act_samples/tree/master/Unit_using_PAL_NOTICE)
* 除算を行わない 8bit と 0..1000 間のスケール関数を追加 (https://mwx.twelite.info/v/latest/api-reference/functions-1/utility/scale-utils)

***

## [6fd542c]
* 10,100,1000による除算（商と余を同時に計算） div10(), div100(), div1000() を追加。値域を制限し乗算とビットシフトを中心に構成。
* MWX_TWEWIRE_RCVBUFF のマクロ定義が冗長であったので削除。
* 暗号化パケットの対応メソッドを追加 
  - packet_rx::is_secure_pkt() : 受信パケットが暗号化されているかどうかの判定
  - STG_STD::u8encmode() : インタラクティブモードでの暗号化設定を取得
  - STG_STD::pu8enckeystr() : インタラクティブモードでの暗号化鍵バイト列の取得

***

## [0.1.6b2]
> mwxライブラリ: https://github.com/monowireless/mwx/releases/tag/0.1.6b2 <br />
> 依存MWSDKバージョン: https://github.com/monowireless/MWSDK_COMMON_SNAP/releases/tag/MWSDK2020_08_UNOFFICIAL

- Serial1: デフォルトのポートは半導体の仕様では I2C と重複する DIO14,15 だが、通常 I2C に割り当てられるため DIO11(TxD), DIO9(RxD) とした。
- Serial: ボーレートの指定で /100 が発生するが、主要なボーレートについてこの計算を省略するようにした。
- Serial: available(), read() を外部で実施するための代理関数の保持を void* のみとし、仕様メモリを 8bytes 削減。
- typedef boolean の追加
- ネットワーク: 暗号化の対応を追加。
  * 暗号化を有効にするには NWK_SIMPLE::secure_pkt(const uint8_t*, bool = false) を設定追加する。１番目のパラメータは暗号キー、２番目を true にすると、平文のパケットも受信する。
    ```	// Register Network
	auto&& nwk = the_twelite.network.use<NWK_SIMPLE>();
	nwk	<< NWK_SIMPLE::logical_id(0xFE) // set Logical ID. (0xFE means a child device with no ID)
		<< NWK_SIMPLE::secure_pkt((const uint8_t*)"0123456789ABCDEF");
		;
    ```
- SHT3xとBME280のセンサーサポート追加
- センサー: レガシーコード（Cライブラリのラッパクラス）で、設定パラメータや状態をやり取りするための仕掛けを追加した。
- センサー: SHT3x, BME280では I2C アドレスを指定可能とした。
- 設定: hide_items() を追加。不要な設定項目を削除可能。
- 設定: H/W UTIL メニューを追加。DIの状態表示、I2Cのプローブ、PAL EEPROM内容の表示。
- 設定: 暗号化関連のメニューの追加

***
## [4d8ce8b]
> mwxライブラリ: https://github.com/monowireless/mwx/tree/f444f8a2f862ea50e880f9ca5523c7d490ea027f  <br />
> 依存MWSDKバージョン: https://github.com/monowireless/MWSDK_COMMON_SNAP/releases/tag/MWSDK2020_08_UNOFFICIAL

* I2C関連の修正(TwoWireクラスを用いて実装されたコードとの親和性を向上するための修正）
  - requestFrom(false) の処理時に NO_STOP メッセージの送信コードが無かったため処理が正常に行われなかった。
  - TwoWire のクラス名エリアスを追加した。
  - begin() 処理で、多重初期化しないようにした。
  - setClock() メソッドを追加（ただしダミー関数で何もしない）
  - WIRE_CONF::WIRE_???KHZ を追加。バスクロックの主要な設定値を追加した。