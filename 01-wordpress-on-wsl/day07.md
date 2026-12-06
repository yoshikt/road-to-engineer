# Day 7：Web の仕組みと Apache

| 項目 | 内容 |
|---|---|
| 所要時間 | 約60分 |
| 前提 | Day 6 が終わっている（`ss -tlnp` でポートを確かめられる、アクセスログの `200` / `404` が読める） |
| ゴール | Windows のブラウザで `http://localhost` が開く |

> 🎯 **今日の理解の目安**
>
> 「ブラウザが **リクエスト**（ください）を送り、Apache が **レスポンス**（どうぞ）を返す」という流れが言えて、Apache を入れてブラウザでページを表示できれば十分です。URL の各部分の名前や、`curl` のオプションは覚えなくて大丈夫です。
>
> 前の Day のコマンドは、今日もたくさん出てきます。思い出せなかったら、Day 5・6 の「今日使ったコマンド」の表や、自分のメモを見返しましょう。

### 第2部から変わること

今日から第2部「LAMP の構築」です。第1部より、少しだけ自分で考える量が増えます。

| | 第1部 | 第2部 |
|---|---|---|
| 前に習ったコマンド | ✏️ で自分で打つ | 同じ（✏️ で自分で打つ） |
| 🔍 **何をしている？** | いつも見えている | 前に習ったコマンドの分は、折りたたみの中に入れる（思い出せないときだけ開く） |
| 🔎 **調べてみよう** | なし | 習ったコマンドや Web の検索を使って、自分で答えを探す課題が出る |

🔎 の課題で答えが分からなくても、先に進んで構いません。答えは折りたたみの中にあります。

## 今日やること

1. Web の仕組み（10分）
2. Apache を入れる（15分）
3. ブラウザで開く（15分）
4. Apache のログを見る（15分）
5. 振り返り（5分）

---

## 1. Web の仕組み（10分）

### リクエストとレスポンス

Day 6 で、小さな Web サーバーに `curl` でアクセスしたとき、ログに `"GET /greeting.txt HTTP/1.1" 200` と残りました。あのとき起きていたことを、言葉にするとこうなります。

1. `curl`（やブラウザ）が、サーバーに「`/greeting.txt` をください」と頼む。これを **リクエスト** と呼びます
2. サーバーが、「はい、どうぞ（`200`）」と中身を返す。これを **レスポンス** と呼びます

| 用語 | 誰が送る | 中身の例 |
|---|---|---|
| リクエスト | ブラウザ（`curl`） | `GET /greeting.txt`（`/greeting.txt` をください） |
| レスポンス | Web サーバー | `200`（どうぞ）と、ファイルの中身 |

このやりとりの決まりごとを **HTTP** と呼びます。ログにあった `HTTP/1.1` は、「HTTP の 1.1 版で話しました」という意味です。

Web のページを見るときは、いつもこの「リクエスト → レスポンス」が起きています。今日入れる **Apache** は、レスポンスを返す側のソフト（Web サーバー）です。Day 6 の小さな Web サーバーの、本格的な版だと思ってください。

### URL を分解する

ブラウザに入れる `http://localhost:8000/greeting.txt` のような文字列を **URL** と呼びます。URL は、Day 6 で学んだことの組み合わせでできています。

| 部分 | 例 | 意味 |
|---|---|---|
| `http://` | `http://` | HTTP で話します |
| ホスト名 | `localhost` | どのコンピューターか（Day 6 の「住所」） |
| `:` のあとの数字 | `:8000` | どのポートか（Day 6 の「部屋番号」） |
| パス | `/greeting.txt` | 何をくださいと頼むか |

> 🤔 **予想しよう**：今日のゴールの `http://localhost` には、ポート番号が書いてありません。ブラウザは、何番のポートにリクエストを送るでしょうか？ Day 6 の「IP アドレスとポート」の表がヒントです。
>
> ✋ **予想をメモしてから、答えを開きましょう。**

<details>
<summary>答え合わせ</summary>

**80番** です。`http://` の URL でポート番号を省略すると、ブラウザは80番に送ります。Web の「いつもの部屋番号」が80番だからです。

つまり、`http://localhost` と `http://localhost:80` は同じ意味です。Day 6 で `:8000` と書いたのは、80番ではない部屋だったからです。

パスも省略されていますが、そのときは `/`（いちばん上）を頼んだことになります。

</details>

---

## 2. Apache を入れる（15分）

### 1. 入れる

Day 5 の `tree` と同じ手順で、Apache を入れます。Ubuntu では、Apache のパッケージ名は **`apache2`** です（Apache の2系、という意味です）。

> 🤔 **予想しよう**：Day 5 で `tree` を入れたときは、確認されずに最後まで進みました。`apache2` を入れるときは、`[Y/n]` で確認されるでしょうか？ Day 5 の「`sudo` を付けて入れる」の説明がヒントです。
>
> ✋ **予想をメモしてから、次の ✏️ に進みましょう。**

> ✏️ **自分で打ってみよう**：パッケージの一覧を最新にしてから、`apache2` を入れてください。コマンドは2つです。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
sudo apt update
```

⌨️ **Ubuntu で入力**

```bash
sudo apt install apache2
```

<details>
<summary>🔍 何をしている？（Day 5 で学んだコマンド）</summary>

> - `sudo apt update`：手元のパッケージの一覧を最新にする
> - `sudo apt install apache2`：`apache2` というパッケージを入れる。システムの場所に書き込むので `sudo` が必要

</details>

</details>

`sudo apt install apache2` の途中で止まって、何かを聞かれたら、次の答え合わせを開きましょう。

<details>
<summary>答え合わせ</summary>

👀 **表示例**（一部だけ抜き出しています。パッケージ名や数字は環境によって違います）

```text
Installing:
  apache2

Installing dependencies:
  apache2-bin  apache2-data  apache2-utils  libapr1t64  libaprutil1t64
  ...

Summary:
  Upgrading: 0, Installing: 9, Removing: 0, Not Upgrading: 0
...
Continue? [Y/n]
```

**確認されます。** `Installing dependencies:` の下に、`apache2` 以外のパッケージが並んでいます。これは、Apache が動くために **一緒に必要なパッケージ**（依存パッケージ）です。ほかのパッケージも一緒に入るので、「これだけ入れますが、いいですか？」と聞いてくれたのです。

`y` を押して `Enter` を押すと、入れ始めます。プロンプトに戻ったら完了です。

> 💡 確認の文は、`Continue? [Y/n]` のことも、`Do you want to continue? [Y/n]` のこともあります。どちらも意味は同じです。

</details>

### 2. 動いているか確かめる

> 🤔 **予想しよう**：Day 5 の `cron` は、最初から動いていました。今入れたばかりの Apache は、もう動いているでしょうか？ それとも、`start` で起動するまで止まっているでしょうか？
>
> ✋ **予想をメモしてから、次の ✏️ で確かめましょう。**

> ✏️ **自分で打ってみよう**：`apache2` の状態を表示してください。

<details>
<summary>答え（コマンド）と答え合わせ</summary>

⌨️ **Ubuntu で入力**

```bash
systemctl status apache2
```

<details>
<summary>🔍 何をしている？（Day 5 で学んだコマンド）</summary>

> `systemctl status` で、サービス（`apache2`）の今の状態を表示します。見るだけなので `sudo` は要りません。

</details>

👀 **表示例**（いちばん上の塊だけ抜き出しています。日時や数字は環境によって違います）

```text
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-07 10:00:00 JST; 1min ago
```

**もう動いています。** Ubuntu の `apache2` は、入れた直後に自動で起動するようになっています。

- `Active:` が `active (running)`：今、動いている
- `Loaded:` が `enabled`：Ubuntu を起動したときにも、自動で動き出す

Day 5 と同じく、見るのは **いちばん上の塊の2行だけ** です。表示が長くてプロンプトが戻らないときは、`q` で戻ります。

</details>

### 3. どのポートで待っているか確かめる

> ✏️ **自分で打ってみよう**：待ち受けているポートと、待っているプログラムを表示してください。今回は `root` が動かしているプログラムも見たいので、`sudo` を付けます（Day 6 の 💡 を思い出しましょう）。

<details>
<summary>答え（コマンド）と答え合わせ</summary>

⌨️ **Ubuntu で入力**

```bash
sudo ss -tlnp
```

<details>
<summary>🔍 何をしている？（Day 6 で学んだコマンド）</summary>

> `ss -tlnp` で、待ち受けている（LISTEN）ポートと、待っているプログラムを表示します。`sudo` を付けると、ほかのユーザー（`root` など）が動かしているプログラムの名前も表示されます。

</details>

👀 **表示例**（ほかの行があっても大丈夫です。`*:80` は `0.0.0.0:80` や `[::]:80` のこともあります）

```text
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       511                 *:80               *:*      users:(("apache2",pid=2345,fd=4),("apache2",pid=2344,fd=4),("apache2",pid=2342,fd=4))
```

**80番** のポートで、`apache2` が待っています。1章の「ポート番号を省略すると80番」と、ちょうど合っています。

`("apache2",…)` が何度も並んでいるのは、Apache がたくさんのお客さんに同時に応えられるよう、**自分の分身をいくつか動かしている** からです。

</details>

---

## 3. ブラウザで開く（15分）

### 1. `curl` でレスポンスを見る

まず、Ubuntu の中からアクセスしてみます。今回は、ページの中身ではなく、**レスポンスの最初の部分** だけを見ます（Apache の最初のページは長いので、そのまま表示すると画面が埋まってしまうからです）。

⌨️ **Ubuntu で入力**

```bash
curl -I http://localhost/
```

> 🔍 **何をしている？**
>
> - `curl`：Web のページを取ってきて、文字で表示する（Day 6 で学んだコマンド）
> - `-I`（大文字のアイ）：ページの中身は取らず、レスポンスの **ヘッダー**（中身の前に付いてくる、送り状のような情報）だけを表示する
> - `http://localhost/`：このコンピューター自身の、80番のポートの、`/`（いちばん上）

👀 **表示例**（日時や数字は環境によって違います）

```text
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 01:05:00 GMT
Server: Apache/2.4.66 (Ubuntu)
Last-Modified: Mon, 07 Dec 2026 01:00:00 GMT
ETag: "29af-63a1b2c3d4e5f"
Accept-Ranges: bytes
Content-Length: 10671
Vary: Accept-Encoding
Content-Type: text/html
```

全部を読まなくて大丈夫です。**見るのは次の3行だけ** です。

| 行 | 意味 |
|---|---|
| `HTTP/1.1 200 OK` | 結果は **`200`（成功）**。Day 6 のログで見た数字と同じです |
| `Server: Apache/2.4.66 (Ubuntu)` | 返事をしたのは **Apache**（Ubuntu 版の 2.4.66） |
| `Content-Type: text/html` | 中身は **HTML**（Web ページ）です |

> 💡 `Date:` の時刻が9時間ずれて見えるのは、日本時間ではなく、世界の標準時刻（GMT）で書かれているからです。

### 2. Windows のブラウザで開く

いよいよ、今日のゴールです。

🌐 **Windows のブラウザで開く**

```text
http://localhost
```

**Apache2 Ubuntu Default Page** と書かれたページが表示され、その下に **It works!**（動いています！）と出ていれば成功です。Apache を入れると最初に置かれる、お試しのページです。

おめでとうございます。これで、Windows のブラウザ → Ubuntu の Apache という、**本物の Web サーバーへのリクエスト** が通りました。

> 💡 表示されないときは、次の順に試しましょう。
>
> 1. `http://127.0.0.1` で開いてみる（`localhost` と同じ意味の IP アドレスです）
> 2. Ubuntu で `hostname -I` と打ち、表示された IP アドレス（たとえば `172.20.10.5`）を使って `http://172.20.10.5` で開いてみる。いくつか表示されたら、いちばん左のものを使います
> 3. それでも表示されなければ、Ubuntu の中で `curl -I http://localhost/` が `200 OK` になっていれば、今日は OK です。ふりかえりで教えてください

### 3. このページはどこにある？

> 🤔 **予想しよう**：Day 6 の小さな Web サーバーは、起動したディレクトリ（`~/practice`）の中のファイルを見せていました。今ブラウザに表示されたページのファイルは、Ubuntu のどこにあるのでしょうか？ Day 2 の「よく使うディレクトリ」の表に、Web サイトのファイルの置き場所がありました。
>
> ✋ **予想をメモしてから、答えを開きましょう。**

<details>
<summary>答え合わせ</summary>

**`/var/www/html`** というディレクトリにあります。Day 2 の表にあった、Web サイトのファイルの置き場所 `/var/www` の中です（`www` は World Wide Web、つまり Web のことです）。Apache は、ここに置かれたファイルを Web で見せる設定になっています。

> ✏️ **自分で打ってみよう**：`/var/www/html` の中身を、権限と持ち主も含めて表示してください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
ls -l /var/www/html
```

</details>

👀 **表示例**（大きさと日時は環境によって違います）

```text
-rw-r--r-- 1 root root 10671 Dec  7 10:00 index.html
```

`index.html` が、さっきのページの正体です。`curl -I` で見た `Content-Length: 10671`（中身の大きさ）と、ここの `10671` が同じ数字になっているはずです。確かめてみましょう。

ブラウザでは `/`（いちばん上）を頼んだだけなのに、`index.html` が返ってきました。Apache は、ディレクトリを頼まれると、その中の **`index.html` を代わりに返す** 決まりになっているからです。

持ち主は `root` です。このファイルを書き換えて自分のページを作るのは、Day 8 でやります。

</details>

---

## 4. Apache のログを見る（15分）

### 1. ログ置き場をのぞく

Day 6 で、「Apache を入れると `/var/log` に `apache2` というディレクトリが増える」と予告しました。

> 🤔 **予想しよう**：`sudo` を付けずに、`/var/log/apache2` の中身を表示できるでしょうか？ ログはシステムの大事な記録なので、Day 4 の `/root` のように、のぞけないかもしれません。
>
> ✋ **予想をメモしてから、次の ✏️ で確かめましょう。**

> ✏️ **自分で打ってみよう**：`sudo` を付けずに、`/var/log/apache2` の中身を表示してください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
ls /var/log/apache2
```

</details>

👀 **表示例**（表示できた場合）

```text
access.log  error.log  other_vhosts_access.log
```

表示できた人と、`Permission denied` になった人がいるかもしれません。どちらでも、次の 🔎 に進みましょう。

> 🔎 **調べてみよう**：なぜ表示できた（またはできなかった）のでしょうか？ Day 4 で学んだコマンドを2つ使うと、理由が分かります。
>
> ヒント：「`/var/log/apache2` の権限と持ち主・グループ」と、「自分がどのグループに入っているか」を調べます。Day 4 の確認問題に、よく似た問題がありました。

<details>
<summary>答え（コマンド）と考え方</summary>

⌨️ **Ubuntu で入力**

```bash
ls -ld /var/log/apache2
```

👀 **表示例**

```text
drwxr-x--- 2 root adm 4096 Dec  7 10:00 /var/log/apache2
```

⌨️ **Ubuntu で入力**

```bash
id
```

👀 **表示例**（自分のユーザー名で表示されます）

```text
uid=1000(taro) gid=1000(taro) groups=1000(taro),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
```

`/var/log/apache2` の権限を、Day 4 と同じように3つに分けて読みます。

| 誰の権限 | 文字 | 意味 |
|---|---|---|
| 持ち主（`root`） | `rwx` | 読む・書く・入ることができる |
| グループ（`adm`）の人 | `r-x` | 読む・入ることができる |
| それ以外の人 | `---` | 何もできない |

- `id` の `groups=` に **`4(adm)` がある人**：`adm` グループの人なので、`r-x` が使われて **表示できます**
- **`adm` がない人**：「それ以外の人」なので `---` が使われて、**Permission denied** になります

`adm` は、ログを読む係のためのグループです。WSL の Ubuntu では、最初に作ったユーザーが `adm` に入っていることが多いのです。Permission denied になった人は、この先のコマンドの先頭に `sudo` を付けてください。

</details>

### 2. アクセスログを見ながら、ブラウザで開く

Apache のアクセスログは `/var/log/apache2/access.log` です。Day 6 の小さな Web サーバーはタブにログを表示していましたが、Apache はログを **ファイルに書き込みます**。

ファイルに書き込まれていくログを、書き込まれるそばから表示するコマンドを使ってみましょう。

⌨️ **Ubuntu で入力**

```bash
tail -f /var/log/apache2/access.log
```

> 🔍 **何をしている？**
>
> - `tail`：ファイルの **最後の数行**（しっぽ＝tail）を表示する。ログは新しいものが下にあるので、ログを見るときによく使う
> - `-f`：follow（追いかける）の略。表示したあとも終わらずに、ファイルに行が足されるたびに表示し続ける
>
> `Permission denied` になったら、先頭に `sudo ` を付けて実行します。

👀 **表示例**（さっきの `curl` などの行が表示されます）

```text
127.0.0.1 - - [07/Dec/2026:10:05:00 +0900] "HEAD / HTTP/1.1" 200 255 "-" "curl/8.14.1"
127.0.0.1 - - [07/Dec/2026:10:06:00 +0900] "GET / HTTP/1.1" 200 3460 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) ..."
```

プロンプトが戻ってこないのは、Day 6 の Web サーバーと同じく、**動き続けている** からです。このままにして、Windows のブラウザで `http://localhost` を **再読み込み**（`F5` キー）してみましょう。押すたびに、ターミナルに行が増えるはずです。

1行は長いですが、Day 6 のログと同じところを探せば読めます。

| 部分 | 例 | 意味 |
|---|---|---|
| 誰が | `127.0.0.1` | どこからアクセスしてきたか（環境によって違う数字のこともあります） |
| いつ | `[07/Dec/2026:10:06:00 +0900]` | `+0900` は「日本時間（標準時刻＋9時間）」 |
| 何を頼まれたか | `"GET / HTTP/1.1"` | `/` をください |
| 結果 | `200` | 成功 |
| 何を使って | `"Mozilla/5.0 (Windows NT 10.0; …)"` | アクセスしてきたブラウザやコマンドの名前 |

> 💡 `curl -I` の行は `GET` ではなく `HEAD` になっています。`HEAD` は「中身は要らないので、ヘッダーだけください」というリクエストです。`-I` を付けたからです。

### 3. ないページを頼むと？

> ✏️ **自分で打ってみよう**：Windows のブラウザで、ないページ `http://localhost/nothing.html` を開いてください。そして、ブラウザの表示と、`tail -f` のタブに増えた行を見比べましょう。ログの結果の数字は、Day 6 で見た「あの数字」になっているでしょうか？

<details>
<summary>答え合わせ</summary>

ブラウザには **Not Found** と表示され、ログには次のような行が増えます。

👀 **表示例**

```text
127.0.0.1 - - [07/Dec/2026:10:08:00 +0900] "GET /nothing.html HTTP/1.1" 404 435 "-" "Mozilla/5.0 (Windows NT 10.0; …)"
```

**`404`** です。Day 6 の小さな Web サーバーと同じ決まり（HTTP）で話しているので、同じ数字になります。

</details>

> 💡 ブラウザで1回開いただけなのに、`"GET /favicon.ico …" 404` という行が増えていることがあります。`favicon.ico` は、ブラウザのタブに出る小さなアイコンの画像です。ブラウザが「アイコンもください」と自動で頼んだのですが、Apache には置いていないので `404` になりました。気にしなくて大丈夫です。

### 4. 止めると、どうなる？

最後に、Apache を止めたときの見え方を確かめます。まず、`tail -f` を止めます。

> ✏️ **自分で打ってみよう**：動き続けている `tail -f` を止めて、プロンプトに戻ってください（Day 6 で、Web サーバーを止めたときと同じ操作です）。

<details>
<summary>答え（操作）</summary>

`Ctrl` キーを押しながら `c` を押します（`Ctrl + C`）。

</details>

> ✏️ **自分で打ってみよう**：Apache（`apache2`）を止めてください。止めたら、Windows のブラウザで `http://localhost` を再読み込みします。

<details>
<summary>答え（コマンド）と答え合わせ</summary>

⌨️ **Ubuntu で入力**

```bash
sudo systemctl stop apache2
```

ブラウザには「このサイトにアクセスできません」「接続が拒否されました」のような表示が出ます（文面はブラウザによって違います）。80番の部屋で、誰も待っていないからです。

</details>

> ✏️ **自分で打ってみよう**：Apache を起動し直して、ブラウザで再び **It works!** が表示されることを確かめてください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
sudo systemctl start apache2
```

</details>

Web サイトが表示されないときは、Day 6 で学んだ3つの順番で調べます。今日、そのすべてを Apache で使いました。

| 順番 | 調べること | 今日使ったコマンド |
|---|---|---|
| 1 | サービスは動いているか | `systemctl status apache2` |
| 2 | ポートで待ち受けているか | `sudo ss -tlnp` |
| 3 | ログに何と書かれているか | `tail -f /var/log/apache2/access.log` |

> 🔎 **調べてみよう**：`200` と `404` のほかにも、Web のレスポンスにはいろいろな数字があります。Web で「HTTP ステータスコード 403」と検索して、**403** が何を意味するか、一言でメモしましょう。Day 8 で出会うかもしれません。

<details>
<summary>答え</summary>

`403 Forbidden`（禁止されています）です。ファイルはあるけれど、見せることを許されていない、という意味です。Day 4 の Permission denied の、Web 版のようなものです。

</details>

---

## 5. 振り返り（5分）

### チェックリスト

> 💡 GitHub 上ではチェックボックスをクリックできません。自分のメモに書き写して、できたものに印を付けていきましょう。

- [ ] リクエストとレスポンスの流れを、一言で説明できる
- [ ] `http://localhost` のポート番号が80番だと分かる
- [ ] `apache2` を入れて、`systemctl status` で動いていることを確かめた
- [ ] `sudo ss -tlnp` で、80番で `apache2` が待っていることを確かめた
- [ ] Windows のブラウザで **It works!** のページが表示された
- [ ] 表示されたページのファイルが `/var/www/html/index.html` だと分かる
- [ ] `tail -f` でアクセスログを見ながら、ブラウザで再読み込みして行が増えるのを見た
- [ ] Apache を止めると、ブラウザで表示できなくなることを確かめた
- [ ] `~/notes/memo.md` に今日のメモを書いた（Apache を入れた手順は、Day 15 の手順書で使います）

### 今日使ったコマンド

| コマンド | 何をする |
|---|---|
| `sudo apt install apache2` | Apache を入れる |
| `systemctl status apache2` | Apache の状態を表示する |
| `sudo ss -tlnp` | 待ち受けているポートと、待っているプログラムを表示する（`root` のものも） |
| `curl -I URL` | レスポンスのヘッダーだけを表示する |
| `tail -f ファイル` | ファイルの最後の数行を表示し、増えた行も表示し続ける（`Ctrl + C` で止める） |
| `sudo systemctl stop apache2` / `start apache2` | Apache を止める / 起動する |
| `hostname -I` | このコンピューターの IP アドレスを表示する（ブラウザで `localhost` が開けないとき用） |

| 場所 | 何がある |
|---|---|
| `/var/www/html` | Apache が Web で見せるファイルの置き場所 |
| `/var/log/apache2/access.log` | Apache のアクセスログ |
| `/var/log/apache2/error.log` | Apache のエラーログ（Day 8 以降で使います） |

### 確認問題

1. ブラウザで Web ページを開くとき、ブラウザとサーバーの間で何が起きていますか？ 「リクエスト」と「レスポンス」という言葉を使って説明してください。
2. `http://localhost/about.html` は、どのコンピューターの、何番のポートに、何を頼んでいますか？
3. ブラウザで `http://localhost` が表示されなくなりました。どんな順番で調べますか？
4. アクセスログに `"GET /images/logo.png HTTP/1.1" 404` という行がありました。何が起きていますか？

<details>
<summary>解答</summary>

1. ブラウザが「このページをください」というリクエストをサーバーに送り、サーバーが結果の数字（`200` など）とページの中身をレスポンスとして返している
2. このコンピューター自身（`localhost`）の、80番のポートに、`/about.html` をくださいと頼んでいる（ポート番号を省略すると80番）
3. ① `systemctl status apache2` で Apache が動いているか → ② `sudo ss -tlnp` で80番で待っているか → ③ ログ（`/var/log/apache2/` の中や `journalctl -u apache2`）に何と書かれているか
4. `/images/logo.png` を頼まれたが、そのファイルが見つからなかった（`404 Not Found`）

</details>

---

## つまずきやすいポイント

| 症状 | 原因と対処 |
|---|---|
| `Unable to locate package apache2` | パッケージ名の打ち間違い（`apache` ではなく `apache2`）か、`sudo apt update` を忘れています |
| `[Y/n]` で止まっている | 確認を待っています。`y` → `Enter` で続けます |
| `systemctl status apache2` で `Active: inactive (dead)` | Apache が止まっています。`sudo systemctl start apache2` で起動します |
| `ss -tlnp` に80番は出るが、`apache2` の名前が出ない | `sudo` を付け忘れています。`root` が動かしているプログラムの名前は、`sudo` を付けないと表示されません |
| `curl: (7) Failed to connect to localhost port 80` | Apache が動いていません。`systemctl status apache2` で確かめます |
| Windows のブラウザで表示されない | 3章の 💡 の順に、`http://127.0.0.1` → `hostname -I` の IP アドレスを試します |
| `tail: cannot open '/var/log/apache2/access.log' for reading: Permission denied` | `adm` グループに入っていません。先頭に `sudo ` を付けます |
| `tail -f` のあと、プロンプトが戻らない | 正常です。ログを追いかけ続けています。止めるときは `Ctrl + C` |
| ブラウザで再読み込みしても、ログの行が増えない | `tail -f` を止めてしまったか、ブラウザが前の表示を使い回しています。`Ctrl + F5` で強制的に再読み込みします |

---

## ふりかえりを送ろう

下の枠をコピーして、埋めてから Slack に送ってください（この枠はコピーして構いません）。翌日以降の教材の難しさの調整や、教材の表示の修正に使います。

📋 **コピーして Slack に送る**

```text
【Day 7 ふりかえり】
かかった時間：約　分
むずかしさ：1 2 3 4 5（1 = かんたん、5 = むずかしい）
コマンドの意味：だいたい分かった / 半分くらい分かった / ほぼ分からないまま打った
✏️ の問題：自分で打てた / 半分くらい / ほぼ答えを見た
🔎 の課題：自分で答えにたどり着いた / 途中まで / 答えを見た
リクエストとレスポンスの流れ：説明できる / なんとなく / まだあいまい
前の Day の見返し：ほぼ見なかった / ときどき見た / よく見た
止まった・迷ったところ：
自分で調べたこと：
予想が外れた問い：
ひとこと：

【教材と画面の違い】（分かる範囲で。空欄でも OK）
apt install apache2 の確認の文（Continue? [Y/n] か Do you want to continue? [Y/n] か）：
sudo ss -tlnp の80番の行の Local Address:Port（例：*:80）：
curl -I の Server: の行：
Windows のブラウザで http://localhost が表示された：はい / いいえ（127.0.0.1 や hostname -I の IP なら表示された：　）
ブラウザのページの見出し（Apache2 Ubuntu Default Page か）：
ls /var/log/apache2 は sudo なしで表示できた：はい / いいえ
ブラウザでアクセスしたときのログの先頭（例：127.0.0.1）：
favicon.ico の行は増えた：はい / いいえ
その他、教材と表示が違ったところ：
```

---

## 次回予告

Day 8 では、Apache の設定を学びます。今日の **It works!** のページを、自分で書いた HTML のページに置き換えて、ブラウザで表示します。持ち主が `root` の `/var/www/html` に、どうやってファイルを置くか、Day 4 の権限の知識を使って考えます。今日の `tail -f` と、まだ使っていない `error.log` も活躍します。

> 💡 時間があるときや、少しだけ手を動かしたい日には、[第1部の練習問題](exercises-part1.md) に取り組んでみましょう。1題10分で、どこからでも始められます。
