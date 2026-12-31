# lis Office

**日本語** | [English](README.en.md)

文書・表・スライドを、1つのアプリで作って編集できるオフィスソフトです。`.docx`・`.xlsx`・`.pptx` をそのまま開いて保存します。独自の形式には変えません。

無料で使えます。大切なファイルは、写しを取ってから開いてください。

> [!WARNING]
> **0.1.7 までの版では、円グラフを入れたファイルを保存しないでください。** 円グラフの色が全部黒くなります。0.1.8 で直しました。新しい版を入れてください。前の版で黒くなったファイルは、色を付け直してください。

## ダウンロード

**安定版 0.1.10**（ふつうは、こちら）

| お使いのパソコン | ダウンロード | 大きさ |
|---|---|---|
| Mac（M1 以降、macOS 15 以降） | [**lis-Office-0.1.10-mac-arm64.pkg**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.10/lis-Office-0.1.10-mac-arm64.pkg) | 約 210 MB |
| Windows 11（64ビット） | [**lis-Office-0.1.10-windows-x64-setup.exe**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.10/lis-Office-0.1.10-windows-x64-setup.exe) | 約 154 MB |

[変わった点を見る](https://github.com/Lis-louis/lis-office-releases/releases/latest) ・ [前の版を見る](https://github.com/Lis-louis/lis-office-releases/releases)

<details>
<summary><b>ベータ版</b>（新しい機能を先に試したい人向け）</summary>

ベータ版には、不具合が残っていることがあります。大切なファイルには安定版を使ってください。問題が見つからなければ、同じものが安定版になります。

いまのベータ版は 0.1.11 です。

| お使いのパソコン | ダウンロード | 大きさ |
|---|---|---|
| Mac（M1 以降、macOS 15 以降） | [**lis-Office-0.1.11-mac-arm64.pkg**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.11/lis-Office-0.1.11-mac-arm64.pkg) | 約 210 MB |
| Windows 11（64ビット） | [**lis-Office-0.1.11-windows-x64-setup.exe**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.11/lis-Office-0.1.11-windows-x64-setup.exe) | 約 154 MB |

</details>

## 入れ方（Mac）

必要なもの: Apple シリコン（M1 以降）の Mac、macOS 15 以降、約 600MB の空き

1. 上の表から、Mac 用の `.pkg` をダウンロードする
2. ダブルクリックする。「開けません」と出たら、いったん閉じる
3. 「システム設定」→「プライバシーとセキュリティ」を開き、下のほうの「このまま開く」を押す
4. 案内に沿って進める。lis Office が「アプリケーション」フォルダに入る

2 と 3 が要るのは、Apple の有料の署名と確認（公証）をまだ受けていないためです。自分でダウンロードした正しいファイルか確かめたいときは、`shasum -a 256 ファイル名` の結果を `SHA256SUMS.txt` と比べてください。

更新: 0.1.9 からは、新しい版（約200MB）を裏で受け取り、準備ができるとアプリの上のほうに知らせが出ます。「更新する」を押すと、Mac の許可（パスワードなど）を求めて入れ替え、開き直します。自分で確かめるときは「設定」の「更新を確認」を押してください。0.1.8 までの版では、画面のいちばん上のメニューバーにある「lis Office」→「更新を確認…」です。自動の更新は「設定」で止められます。

消すときは、「アプリケーション」の lis Office をゴミ箱に入れます。

## 入れ方（Windows）

必要なもの: Windows 11（64ビット）、約 1.2GB の空き（更新のときは、前の版の分も一時的に使います）

1. 上の表から、Windows 用の `setup.exe` をダウンロードする
2. ダブルクリックする。「Windows によって PC が保護されました」と出たら、「詳細情報」→「実行」を押す
3. 案内に沿って進める。自分のアカウントだけに入るので、管理者のパスワードは要らない。スタートメニューの「lis Office」から開く

2 が要るのは、有料の署名を付けていないためです。正しいファイルか確かめたいときは、PowerShell の `Get-FileHash ファイル名` の結果を `SHA256SUMS.txt` と比べてください。

更新: 0.1.9 からは、新しい版を裏で受け取り、lis Office を閉じたときに自動で入れ替えます。すぐに入れるときは「更新する」を押してください。自動の更新は「設定」で止められます。消すときは、「設定」→「アプリ」→「インストールされているアプリ」から消します。

Windows 版は、Arm の Mac の中の仮想の Windows 11 で確かめました。**ふつうの Windows パソコンと、印刷・日本語入力・ほかのアプリとのコピーは、まだ確かめていません。**

## できること

- 文書: 見出し、表、画像、ヘッダーとフッター、ページ番号、目次
- 表: 数式と関数、グラフ、テーブル、ピボットテーブル
- スライド: テーマ、アニメーション、スライドショー
- 3つの連携: 表やグラフをスライドや文書に貼り、元が変わったら更新する。スライドから文書、文書の表から Excel への変換
- 変換して保存（「ファイル」メニュー、または右上の「変換して保存」）。元のファイルは変わりません
  - 文書: PDF、Word 97-2003（.doc）、OpenDocument（.odt）、リッチテキスト、テキスト、Web ページ、電子書籍（.epub）
  - 表: PDF、Excel 97-2003（.xls）、OpenDocument（.ods）、CSV（今開いているシートだけ）、Web ページ
  - スライド: PDF、PowerPoint 97-2003（.ppt）、OpenDocument（.odp）、画像（1枚ずつの PNG）
- 印刷、自動保存、前の版に戻す
- AI に手伝ってもらう（0.1.9 から。同じパソコンに [lisorizon](https://github.com/Lis-louis/lisorizon-MLX) が要ります）

## 知っておいてほしいこと

- Microsoft Office で開いたときの見え方は、まだ確かめていません。提出する前に、PDF に書き出して確かめることをおすすめします
- 出どころのわからないファイルは開かないでください。エンジンの部品に、細工されたファイルで固まるおそれのある問題が残っています（修正版が出たら更新します）
- ファイルの中のマクロは実行しません
- ＭＳ 明朝などが無い Mac では、近い書体で表示するので、行の折り返しが変わることがあります

## 不具合と要望

[Issues](https://github.com/Lis-louis/lis-office-releases/issues/new/choose) から知らせてください。**だれでも見られるので、個人の情報や大切な文書は付けないでください。** 文書を開くだけでプログラムが動くなど、安全にかかわる不具合は、[SECURITY](SECURITY.md) の方法で知らせてください。

## ライセンスとソース

lis Office は無料で使えますが、オープンソースではありません。**無断での再配布、改変、販売は禁止です。** 個人でも仕事でも使え、作った文書は自由に使えます。くわしくは [LICENSE.txt](LICENSE.txt) を見てください。ほかの人が作った部品には、それぞれのライセンスが優先します。

- 編集エンジンは Collabora Office（LibreOffice の技術を元にしたもの、主に MPL-2.0）です。プログラムの変更は、表に打った日付と円の読み方と、それが入りきらないときに列を広げることだけです（変更点は、下の `bridge` のソースの `engine-patches`）。ほかに、使わない辞書を外し、表の関数の説明を日本語で出すために訳のデータ（`sc.mo`）に見出しを足しました（足す道具は、同じソースの `function-help.py`）。元のソース: <https://github.com/CollaboraOnline/online.mirror/tree/37956547b5b56ba3f63f22b096347b7b723bf47d>
- エンジンとつなぐ部分（`bridge`、MPL-2.0）のソースは、それぞれの版のページにある `lis-bridge-（版の番号）-source.zip` です
- 使っている部品の一覧と全文は、アプリの設定の「使っている部品」にあります

lis Office は、Microsoft、Collabora、The Document Foundation とは関係のない個人の開発です。Word、Excel、PowerPoint は Microsoft の商標です。
