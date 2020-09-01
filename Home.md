リリース実施前の修正について、修正内容について付記します。

[4d8ce8b] https://github.com/monowireless/mwx/tree/f444f8a2f862ea50e880f9ca5523c7d490ea027f
* I2C関連の修正(他のプラットフォーム向けに実装されたコードとの親和性を向上するための修正）
  - requestFrom(false) の処理時に NO_STOP メッセージの送信コードが無かったため、このコールがあると I2C の処理が正常に行われなかった。
  - TwoWire のクラス名エリアスを追加した。
  - begin() 処理で、多重初期化しないようにした。
  - setClock() メソッドを追加（ただしダミー関数で何もしない）
  - WIRE_CONF::WIRE_???KHZ を追加。バスクロックの主要な設定値を追加した。