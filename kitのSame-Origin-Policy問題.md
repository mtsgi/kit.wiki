## 概要
ローカルディレクトリ内でkitを展開している場合、同一生成元ポリシーによりajax要求が成立しない場合があります。この場合、デスクトップのアプリケーションショートカットの読み込みや一切のアプリケーションの起動など主要なkitシステム機能の多くがブロックされます。

## 対応

### Blink
ブラウザエンジンの起動時に引数`-allow-file-access-from-files`を渡す必要があります。

または、**Flags**の項目`out-of-blink-cors`を有効化することで永続的にポリシーを緩和します。

### Gecko

Firefox 68以上のバージョンでは`file:///`URI内で要求を行う場合、設定([about:config](about:config))の項目`privacy.file_unique_origin`を`false`にする必要があります。

- 詳細: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors/CORSRequestNotHttp