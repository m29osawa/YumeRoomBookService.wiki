Welcome to the YumeRoomBookService wiki!

1.実行環境について<BR>
　.NetFramework4.7.2が必須です。<BR>
　動作確認済環境はWin7Pro(32bit) および Win10 Pro(64bit)です。<BR>
<p>
2.YumeRoomService(WCFサービス)について<BR>
　YumeRoomServiceBINフォルダを任意の場所においてください。
<P>
3.TestClientについて<BR>
　TestClientBinは、ビルド済のPGです。<BR>
　TestClientSourceはソースPGです。<BR>
<P>
4.動かす際には、下記に注意してください。<BR>
　* TestClient.exe.configの設定<BR>
　　　maxBufferPoolSize="2147483647"<BR>
　　　maxBufferSize="2147483647"<BR>
　　　maxReceivedMessageSize="2147483647"<BR>
　　　readerQuotas maxDepth="32"<BR>
　　　maxStringContentLength="2147483647"<BR>
　　　maxArrayLength="2147483647"<BR>
　　　maxBytesPerRead="2147483647"<BR>
　　　は、最大値としてください。<BR>
<P>
　　　endpoint addressについて、以下の記述の「localhost」部分を<BR>
　　　YumeRoomServiceBINフォルダを置いたPCのアドレスとしてください。<BR>
　　 "http://localhost:8585/YoyakuService"</P>
  * YumeRoomBookServiceの設定<BR>
　  YumeRoomBookService.exeを管理者として実行（右クリックで管理者として実行）してください。 <BR>
　　PORTを8585としていますので、ファイアウォールを設定してください。<BR>
<p>
<P>
   YumeRoomBookServiceBINフォルダの「GetData.XML」と「GetStay.XML」はテスト用のデータです。<BR>
<p>
<P>
YumeRoomBookServiceの停止は、Ctrl + C です。
　