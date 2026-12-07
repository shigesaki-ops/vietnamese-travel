ベトナム語会話 Webアプリ

内容:
- index.html: アプリ本体
- manifest.webmanifest: ホーム画面追加用設定
- sw.js: オフライン表示用キャッシュ
- icon-192.png / icon-512.png: アプリアイコン

公開方法:
このZIPを解凍し、フォルダ内のファイル一式をHTTPS対応の静的ホスティングへアップロードしてください。
例: GitHub Pages / Netlify など。
公開URLをiPhoneのSafariで開き、「共有」→「ホーム画面に追加」を選びます。

注意:
- PWAとしてインストール・Service Workerによるオフライン表示を使うにはHTTPS配信が必要です（localhostを除く）。
- 音声読み上げはiPhone/Safariの音声合成機能とベトナム語音声の有無に依存し、オフライン音声を保証しません。
- 初回アクセス後、アプリ本体とフレーズ表示はキャッシュから利用できます。
