# 機能一覧 [feature list]
> - ChatLog -> サーバーに接続すると、そのサーバーでのチャット内容がログに記録され、あとから確認できます。<br>
           　　[When you connect to a server, the chat messages from that server are logged and can be reviewed later.]

# コマンド一覧 [command list]
> - /chatmanager help . /cm help<br>
    modのヘルプを表示します。[Displays help for mods.]

> - /chatmanager chatLog . /cm chatLog<br>
    Chat Log 機能を有効／無効に切り替えることができます。
    [You can enable or disable the Chat Log feature.]

> - /chatmanager autoLogCleanup . /cm autoLogCleanup<br>
    チャットログが一定数を超えた場合に、古いログを自動で削除するかどうかを切り替えることができます。
    [You can choose whether to automatically delete old chat logs when the number of logs exceeds a certain limit.]

> - /chatmanager autoLogCleanup maxLogFile . /chatmanager autoLogCleanup maxLogFile<br>
    現在、何件のログを保持した後に古いログを削除するかの設定値を確認できます。
    [You can check the current setting for how many chat logs are kept before old ones are deleted.]

> - /chatmanager autoLogCleanup maxLogFile <**count**> . /chatmanager autoLogCleanup maxLogFile <**count**><br>
    保持するチャットログの件数（ファイル上限）を指定できます。
    [You can specify the maximum number of chat log files to retain.]