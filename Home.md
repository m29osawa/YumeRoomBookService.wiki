Welcome to the YumeRoomBookService wiki!

1.実行環境について

　.NetFramework4.7.2が必須です。


2.YumeRoomService(WCFサービス)について

　YumeRoomServiceBINフォルダを任意の場所においてください。


3.TestClientについて

　TestClientBinは、ビルド済のPGです。

　TestClientSourceはソースPGです。


4.動かす際には、下記に注意してください。

　* TestClientの設定

　　　maxBufferPoolSize="2147483647"

　　　maxBufferSize="2147483647" 

　　　maxReceivedMessageSize="2147483647"

　　　readerQuotas maxDepth="32"

　　　maxStringContentLength="2147483647"

　　　maxArrayLength="2147483647"

　　　maxBytesPerRead="2147483647"

　　　は、最大値としてください。

  　endpoint addressについて、以下の記述の「localhost」部分をサーバのアドレスとしてください。

　　 "http://localhost:8585/YoyakuService"

  * YumeRoomBookServiceの設定

　  YumeRoomBookService.exeを管理者として実行（右クリックで管理者として実行）してください。 

　　PORTを8585としていますので、サーバのファイアウォールの許可を設定してください。


　