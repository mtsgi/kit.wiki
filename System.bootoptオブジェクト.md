`System > bootoptオブジェクト`
## S.bootopt
bootoptオブジェクトには、kitの起動オプションが格納されています。起動オプションは、URLSearchParamsの持つメソッドを用いて取り出すことが可能です。
### 例
例えば、セーフブート時は起動オプションsafe=trueが与えられますが、これは以下のように取得することができます。
> System.bootopt.get("safe")

これは、セーフブート時にはtrueを返します。

`対応カーネル:v0.1.1以降`