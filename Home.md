リリース実施前の修正について付記します。<br />
このバージョンは包括的な検証は行っていないため、利用に際してはこれを踏まえ十分な確認を行ってください。<br />

mwx ライブラリの更新方法は https://mwx.twelite.info/revisions を参照ください。<br />
MWSDKライブラリの更新（依存MWSDKバージョンまたはより新しいもの）が必要になる場合があります。更新方法は https://sdk.twelite.info/latest を参照ください。

***
[1bff15c]
- NWK_SIMPLE 利用時に NWK_SIMPLE 形式でない他のパケット（ネットワーク利用無し）を受信する方法を追加。
  `<< NWK_SIMPLE::receive_nwkless_pkt()`を追加してNWK_SIMPLEを初期化する。
  このパケット情報を用いる場合は `.get_psRxDataApp()` による TWENET C ライブラリ層の構造体、および `.get_payload()` により得られるデータ配列 （`.get_psRxDataApp()->auData[]` を参照しているため、こちらを利用しても構いません）のみを利用してください。受信パケット(`auto&& rx = the_twelite.receiver.read()`)の他のメソッドから得られる情報は不定です。

[9d39fc1]
- get_stream_helper() コードのリファインと読み書き位置のAPIの整備。

[67bf238]
- EEPROMクラスオブジェクトを追加 (https://mwx.twelite.info/v/latest/api-reference/predefined_objs/eeprom)
  - サンプル (https://github.com/monowireless/Act_samples/tree/master/Unit_EEPROM)
- smplbuf::get_stream_helper()の不具合修正

[af986ec]
- pktparserクラスを追加しました (https://mwx.twelite.info/v/latest/api-reference/classes/pktparser)
  - サンプル (https://github.com/monowireless/Act_samples/tree/master/Unit_PktParser)
- serparser/pktparser を他のプラットフォームでビルドできるようサンプルを用意しました
  (https://github.com/monowireless/mwx/tree/master/stdio)

以下詳細
- added pktparser which analyzes bytes array as serial message into packet detailed information.
- modified twenet_instance_manager to pass a parameter when constructing an object.
- added EncodeVolt(), DecodeVolt() to compress 16bit voltage value into 8bit.
- modified CRC_u8Calc() or others to be passed const uint8_t*.
- modified smplbuf which copy constructor/assigin operator is supported with alloc_local() allocator.
- added build support for serparser/pktparser to build at standard io based platform at `stdio' folder. (tested only on macOS)