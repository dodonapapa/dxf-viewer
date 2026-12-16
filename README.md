# DXFビューア（GitHub Pages用）

スマホやPCのブラウザでDXF図面を開く3Dビューアです。図面は端末のブラウザの中だけで読み込み、どこにも送信しません。

## GitHub Pagesに置く手順

1. GitHubで新しいリポジトリを作ります（例: `dxf-viewer`）。
   - 無料プランでは、Pagesを使うにはリポジトリを **Public** にする必要があります（Pro以上ならPrivateでも可）。
   - どちらにしても、Pagesで出したページとこのフォルダのプログラムは誰でも見られます。図面を置かなければ問題ありません。
2. リポジトリの「Add file」→「Upload files」で、このフォルダのファイルを全部アップロードして「Commit changes」を押します。
   - `index.html` `sw.js` `manifest.webmanifest` `icon-*.png` `THIRD_PARTY_LICENSES.txt` `.gitignore` `README.md`
3. 「Settings」→「Pages」を開き、「Build and deployment」の Source を「Deploy from a branch」、Branch を「main」「/(root)」にして「Save」を押します。
4. 1〜2分たつと `https://ユーザー名.github.io/リポジトリ名/` で開けます（Pagesの画面にURLが出ます）。
5. iPhoneではSafariでそのURLを開き、共有ボタン →「ホーム画面に追加」。一度開けば、ネットがなくても動きます。

## 守ること

- **DXFなどの図面は、リポジトリに絶対にアップロードしないでください。** ビューアはスマホの中のファイルを開くだけなので、リポジトリに図面は要りません。
- `.gitignore` で `*.dxf` `*.dwg` `*.step` などをgitの対象外にしています。ただし、これが効くのはgitコマンドやGitHub Desktopで扱うときだけで、ブラウザの「Upload files」では効きません。アップロードするファイルは自分で確認してください。
- ページは、同じサイト以外へ通信しないようにブラウザの設定（Content-Security-Policy）で制限しています。解析ツールやCookieも使っていません。
- `THIRD_PARTY_LICENSES.txt` は、使っているライブラリ（three.js、dxf-parser、どちらもMIT）の著作権表示です。一緒に置いてください。

## 更新するとき

`index.html` と `sw.js` を新しいものに差し替えてコミットします。スマホ側は、アプリを1〜2回開き直すと新しい版になります（画面右の「レイヤー」→ 一番下の「版」で確認できます）。

## 1ファイル版（dxf-viewer.html）

中身は `index.html` と同じです。ラズパイやPCにコピーして、Chromium・Chrome・Edgeで開けばネットなしで使えます。iPhoneはファイルアプリからHTMLを開くと動かないことが多いので、Pages版を使ってください。

## 表示できるもの

- 線、円、円弧、楕円、ポリライン（ふくらみ付き）、スプライン、点、2D塗り（SOLID）、文字（TEXT・MTEXT・属性）、ブロック（配列含む）、寸法
- 立体: 3DFACE、ポリフェイスメッシュ、ポリゴンメッシュ、3Dポリライン、厚み付きの線・円・ポリライン
- 文字コード: UTF-8、Shift_JIS（古い日本語DXF）

表示できないもの: 3Dソリッド（3DSOLID・BODY・REGION）、ハッチ、画像、バイナリ形式のDXF。3DソリッドはCADでメッシュ（ポリフェイス）に変換して書き出すと表示できます。
