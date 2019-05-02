以下の語はkitシステムやその他に予約されているためアプリケーションの中で使用(定義)することができません。

また、他のアプリケーションとの競合を防ぐため、IDやクラス、変数名は「(アプリケーション名)-(名前)」の形式にすることが推奨されます。
### 使用できないタグ
- headerタグ
- footerタグ
- sectionタグ
> 代わりに、divタグなどを使用してください。
### 使用できない変数/関数
- process[]変数
- Systemクラス/NotifictionクラスおよびLoad()関数
- launch(),close(),kill()関数
> システム関数の説明はヘルプを確認してください。
### 使用できないID
- #kit-から始まるID
- #desktop-から始まるID
- #desktops, #launch, #notifications
### 使用できないクラス
- .window, .wt, .wm, .wx, .wincクラス