## 回答と解説

staticメソッドからstaticメソッドの呼び出し

staticメソッドから呼び出せるメソッドはstaticメソッドでなければならない

finalがつくメソッドはオーバーライドできない
main も static です。
・static メソッド
→ static メンバーのみを 直接 使用できる
・非 static メンバー
→ インスタンス経由でのみ使用可能

という制約があります。

subtract(int a, int b) は
どの Main オブジェクトの状態も使っていないため、
「クラスの共通機能」として static にするのが妥当、というだけです。