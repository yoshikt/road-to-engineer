# Day 5：パッケージとサービス

| 項目 | 内容 |
|---|---|
| 所要時間 | 約60分 |
| 前提 | Day 4 が終わっている（`sudo` が何をするか説明できる） |
| ゴール | ソフトを入れて、起動・停止できる |

> 🎯 **今日の理解の目安**
>
> `apt` でソフトを入れる流れ（`update` → `install`）と、`systemctl` でサービスの状態を見る・止める・起動する、を教材を見ながらできれば十分です。余裕があれば、**active（今動いている）** と **enabled（起動時に自動で動く）** の違いを説明できるようにしましょう。Day 7 で Apache を入れるときに、そのまま使います。
>
> 前の Day のコマンドは、**覚えていなくて大丈夫です。** ✏️ で思い出せなかったら、前の Day の「今日使ったコマンド」の表や、自分のメモを見返しましょう。何度も見返すのは正常で、仕事でもエンジニアは毎日調べながら作業しています。よく使うコマンドは、見返しているうちに自然と手が覚えます。

## 今日やること

1. パッケージって何？（10分）
2. `apt` でソフトを入れる（20分）
3. サービスを起動・停止する（25分）
4. 振り返り（5分）

---

## 1. パッケージって何？（10分）

Day 4 の最初に、`lss` と打ち間違えて、次のような表示を見ました。

👀 **表示例**

```text
Command 'lss' not found, did you mean:
  command 'ls' from deb ...
  （似た名前のコマンドの候補が、何行か続きます）
```

今日は、この候補がどこから来ているのかを知るところから始めます。

### まだ入っていないコマンドを打ってみる

`tree` は、ディレクトリの中身を **木の形の図** で表示するコマンドです。Ubuntu には、最初は入っていません。

> 🤔 **予想しよう**：入っていないコマンドを打つと、どんな表示になるでしょうか？ Day 4 の `lss` のときと比べてみましょう。
>
> ✋ **予想をメモしてから、実行してみましょう。**

⌨️ **Ubuntu で入力**

```bash
tree
```

> 🔍 **何をしている？**
>
> `tree` コマンドを実行しようとしています。まだ入っていないので、エラーになります。

<details>
<summary>答え合わせ</summary>

👀 **表示例**（候補の行は環境によって違います）

```text
Command 'tree' not found, but can be installed with:
sudo apt install tree
```

「`tree` は見つかりません。でも、`sudo apt install tree` で入れられます」と、**入れ方** まで教えてくれました。

`lss` のときは「似た名前のコマンド」、`tree` のときは「入れ方」。どちらも、Ubuntu が **「どのソフトに、どのコマンドが入っているか」の一覧** を持っていて、そこから探して教えてくれているのです。

</details>

### パッケージと `apt`

Ubuntu では、ソフトは **パッケージ** という単位で配られています。パッケージは、ソフトのプログラムや設定ファイルなどを、ひとまとめにしたものです。

パッケージを扱うときに出てくる言葉は、次の4つです。通販のカタログで買い物をする場面にたとえてみます。

| 言葉 | 何のこと | 通販でいうと |
|---|---|---|
| パッケージ | ソフト1つ分のファイルのまとまり | 商品 |
| リポジトリ | パッケージが置いてある場所。**インターネット上** にある | 倉庫 |
| パッケージの一覧 | 「どのパッケージの、どの版が、倉庫にあるか」の一覧。**自分の Ubuntu の中（手元）** にコピーが置いてある | 手元のカタログ |
| `apt` | パッケージを探す・入れる・取り除くコマンド | 注文の窓口 |

ポイントは、**パッケージの一覧は手元に置いてある** ことです。`apt` は、何かするたびにインターネットへ一覧を見に行くわけではありません。手元のカタログを見て、必要なパッケージだけを倉庫（リポジトリ）から取ってきます。

手元のカタログは、放っておくと古くなります。そこで、ときどき `sudo apt update` で **カタログを最新のものに取り替えます。** Day 1 で実行した `sudo apt update && sudo apt upgrade -y` は、「カタログを最新にして（`update`）、入っているパッケージを全部新しくする（`upgrade`）」という作業でした。

さっきの `Command 'tree' not found` の案内も、この手元の一覧から探して出してくれたものです。

---

## 2. `apt` でソフトを入れる（20分）

### 1. 一覧を新しくする

パッケージを入れる前には、まず **手元のパッケージの一覧を最新にする** のが作法です。一覧が古いと、もう倉庫（リポジトリ）にない古い版を取りに行って、失敗することがあります。

> ✏️ **自分で打ってみよう**：Day 1 で使った、「どのソフトに新しい版があるか」の一覧を取ってくるコマンドを実行してください（ソフト自体の更新はしません）。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
sudo apt update
```

</details>

### 2. `sudo` なしで入れようとすると？

> 🤔 **予想しよう**：`sudo` を付けずに `apt install tree` を実行すると、どうなるでしょうか？ Day 4 で学んだことから考えてみましょう。
>
> ✋ **予想をメモしてから、実行してみましょう。**

⌨️ **Ubuntu で入力**

```bash
apt install tree
```

> 🔍 **何をしている？**
>
> `apt install` のうしろに書いたパッケージ（`tree`）を入れようとしています。今回は、わざと `sudo` を付けていません。

<details>
<summary>答え合わせ</summary>

👀 **表示例**

```text
Error: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
Error: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), are you root?
```

Day 4 で見た **Permission denied** が出ました。最後には「are you root?（あなたは root ですか？）」とも聞かれています。

パッケージを入れると、ソフトのプログラムが `/usr/bin` などの **システムの場所** に置かれます。そこは持ち主が `root` なので、`taro` のままでは書き込めません。だから `sudo` が必要なのです。

</details>

### 3. `sudo` を付けて入れる

> ✏️ **自分で打ってみよう**：今度は、管理者の権限で `tree` を入れてください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
sudo apt install tree
```

</details>

> 🔍 **何をしている？**（答えのコマンド）
>
> `sudo` を付けて、`root` として `apt install tree` を実行しています。

👀 **表示例**（一部だけ抜き出しています）

```text
Installing:
  tree
...
```

プロンプトに戻ったら完了です。`tree` のように、指定したパッケージだけを入れるときは、確認なしでそのまま最後まで進みます。

一緒にほかのパッケージも入る（または取り除かれる）ときは、途中で `Do you want to continue? [Y/n]`（続けますか？）と聞かれます。そのときは、何が入るかを見てから `y` を押して `Enter` を押します。

> 💡 Day 1 では `-y` を付けて実行しました。`-y` は「確認されたら、全部 yes と答えておいて」というオプションです。何が入るのか見てから決めたいときは、`-y` を付けずに実行しましょう。

### 4. 使ってみる

`tree` で、ホームディレクトリの中を図にしてみます。

⌨️ **Ubuntu で入力**

```bash
tree ~
```

> 🔍 **何をしている？**
>
> `~`（ホームディレクトリ）の中身を、ディレクトリの中まで含めて木の形で表示します。隠しファイルは表示されません。

👀 **表示例**（中身は人によって違います）

```text
/home/taro
├── notes
│   └── memo.md
└── practice
    ├── greeting.txt
    ├── hello.txt
    ├── site.conf
    └── site.conf.bak

2 directories, 5 files
```

> 💡 **確かめよう**：図の中のファイルは、自分が思っていた場所にありましたか？ `memo.md` は `notes` の中にありますか？ 思っていない場所にファイルやディレクトリがあったら、Day 3 で学んだ `mv` で正しい場所へ移しましょう（Day 4 の「`~notes` のようなディレクトリを作ってしまった人へ」も参考になります）。

`tree` は、ファイルの場所が分からなくなったときの強い味方です。これからは、迷ったら `tree` で全体を見てみましょう。

### 5. 入ったソフトはどこにある？

> 🤔 **予想しよう**：入れた `tree` のプログラムは、どのディレクトリに置かれたでしょうか？ また、その持ち主は誰でしょうか？
>
> ✋ **予想をメモしてから、次のコマンドで確かめましょう。**

⌨️ **Ubuntu で入力**

```bash
which tree
```

> 🔍 **何をしている？**
>
> `which` は、コマンドのプログラムが **どこにあるか** を表示します。

👀 **表示例**

```text
/usr/bin/tree
```

> ✏️ **自分で打ってみよう**：`/usr/bin/tree` の権限と持ち主を表示してください。

<details>
<summary>答え（コマンド）と読み方</summary>

⌨️ **Ubuntu で入力**

```bash
ls -l /usr/bin/tree
```

👀 **表示例**（大きさと日時は環境によって違います）

```text
-rwxr-xr-x 1 root root 90000 Mar 10  2026 /usr/bin/tree
```

- 持ち主は `root` です。`sudo` が必要だった理由が、ここからも分かります。
- 全員に `x`（実行できる）が付いているので、`taro` も `tree` を使えます。
- `ls /usr/bin` で表示すると、`x` が付いているファイルは **緑色** で表示されます（Day 4 の「`ls` の色」の表を思い出しましょう）。

</details>

### `apt` のよく使う形

今日実際に使ったのは `update` と `install` です。残りは、必要になったときに見返せば十分です。

| コマンド | 何をする |
|---|---|
| `sudo apt update` | パッケージの一覧を最新にする（入れる前に必ず） |
| `sudo apt install パッケージ名` | パッケージを入れる |
| `sudo apt remove パッケージ名` | パッケージを取り除く |
| `sudo apt upgrade` | 入っているパッケージを全部新しくする |
| `apt search 言葉` | パッケージを探す（`sudo` は不要） |
| `apt show パッケージ名` | パッケージの説明を見る（`sudo` は不要） |

> 🤔 **予想しよう**：`apt search` と `apt show` には、`sudo` が要りません。なぜでしょうか？
>
> ✋ **予想をメモしてから、答えを開きましょう。**

<details>
<summary>答え合わせ</summary>

手元のパッケージの一覧を **読むだけ** で、システムの場所に何も書き込まないからです。インターネット上のリポジトリを見に行っているわけではありません（1章の「手元のカタログ」を思い出しましょう）。Day 4 で学んだとおり、`sudo` は「必要なときだけ」使います。システムを変える操作（入れる・取り除く・更新する）には必要で、読むだけの操作には要りません。

</details>

---

## 3. サービスを起動・停止する（25分）

### サービスって何？

これまで使ってきた `ls` や `tree` は、実行すると結果を表示して、すぐに終わります。

一方、Web サーバーの Apache は、いつブラウザからアクセスが来てもいいように、**裏でずっと動き続けて待っている** 必要があります。このように、裏で動き続けるソフトを **サービス** と呼びます。

サービスを動かしたり止めたりするのが、Day 1 で有効になっているか確かめた **systemd** です。systemd への指示は、`systemctl` コマンドで出します。

今日は、Ubuntu に最初から入っている **`cron`**（クーロン）というサービスで練習します。`cron` は「毎日3時にバックアップする」のように、決まった時刻にコマンドを実行してくれるサービスです。少しの間止めても困らないので、練習にちょうどいいのです。

### 状態を見る

⌨️ **Ubuntu で入力**

```bash
systemctl status cron
```

> 🔍 **何をしている？**
>
> `systemctl status` は、うしろに書いたサービス（`cron`）の **今の状態** を表示します。見るだけなので、`sudo` は要りません。

👀 **表示例**（日時や数字は環境によって違います。ログの行は、もっとたくさん出ることもあります）

```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-24 10:00:00 JST; 1h ago
       Docs: man:cron(8)
   Main PID: 210 (cron)
      Tasks: 1 (limit: 9400)
     Memory: 400K
     CGroup: /system.slice/cron.service
             └─210 /usr/sbin/cron -f -P

Nov 24 10:00:00 PC systemd[1]: Started cron.service - Regular background program processing daemon.
Nov 24 10:00:00 PC cron[210]: (CRON) INFO (Running @reboot jobs)
```

たくさん表示されますが、**見るのはいちばん上の塊だけ** です。`Loaded:` と `Active:` の行は、いちばん上の塊に1回ずつしか出てきません。空行のあとに続く行は、サービスの **ログ**（記録）で、今日は読まなくて大丈夫です（Day 6 で学びます）。

いちばん上の塊のうち、注目するのは次の2行です。

| 行 | 注目する言葉 | 意味 |
|---|---|---|
| `Active:` | `active (running)` | **今、動いている** |
| `Loaded:` | `enabled` | **Ubuntu を起動したときに、自動で動き出す** 設定になっている |

表示が画面に収まらないときは、Day 3 の `less` と同じ画面になります。`q` を押すとプロンプトに戻ります。

> 💡 `Unit cron.service could not be found.` と表示されたら、`cron` が入っていません。今日学んだ `apt` で入れてから（`sudo apt install cron`）、もう一度実行しましょう。

### 止める

⌨️ **Ubuntu で入力**

```bash
sudo systemctl stop cron
```

> 🔍 **何をしている？**
>
> `systemctl stop` で、サービスを止めます。システム全体に関わる操作なので、`sudo` が必要です。成功しても、何も表示されません。

> 🤔 **予想しよう**：止めたあとに `systemctl status cron` を実行すると、`Active:` と `Loaded:` の行は、それぞれどう変わるでしょうか？
>
> ✋ **予想をメモしてから、実行してみましょう。**

> ✏️ **自分で打ってみよう**：`cron` の状態をもう一度表示してください。

<details>
<summary>答え（コマンド）と答え合わせ</summary>

⌨️ **Ubuntu で入力**

```bash
systemctl status cron
```

👀 **表示例**

```text
○ cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: inactive (dead) since Mon 2026-11-24 11:05:00 JST; 5s ago
...
```

- `Active:` は `inactive (dead)` に変わりました。**今は止まっています。** 先頭の `●` も `○` に変わっています。
- `Loaded:` の `enabled` は **変わっていません。** 「起動したときに自動で動く」設定はそのままです。

</details>

### 起動する

> ✏️ **自分で打ってみよう**：止めた `cron` を、もう一度動かしてください。ヒント：「止める」は `stop` でした。「起動する」は英語で何でしょうか？

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
sudo systemctl start cron
```

</details>

> ✏️ **自分で打ってみよう**：`cron` の状態を表示して、`Active:` が `active (running)` に戻ったことを確かめてください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
systemctl status cron
```

</details>

> 💡 同じコマンドを何度も打つときは、Day 4 で覚えた **↑キー** が便利です。

### 再起動する

設定ファイルを書き換えたあとは、サービスに読み込み直してもらう必要があります。そのときに使うのが **再起動**（restart）です。Day 8 で Apache の設定を変えるときに、何度も使います。

⌨️ **Ubuntu で入力**

```bash
sudo systemctl restart cron
```

> 🔍 **何をしている？**
>
> `systemctl restart` で、サービスを止めてから、すぐにまた起動します。

> ✏️ **自分で打ってみよう**：`cron` の状態を表示して、`Active:` の行の `since`（いつから動いているか）の時刻が、今の時刻に変わったことを確かめてください。

<details>
<summary>答え（コマンド）</summary>

⌨️ **Ubuntu で入力**

```bash
systemctl status cron
```

`since` のあとの時刻が、`restart` を実行した時刻になっていれば、再起動できています。

</details>

### active と enabled の違い

> 🤔 **予想しよう**：`sudo systemctl stop cron` で止めたまま、Ubuntu を起動し直したとします。起動したあと、`cron` は動いているでしょうか？
>
> ✋ **予想をメモしてから、答えを開きましょう。**

<details>
<summary>答え合わせ</summary>

**動いています。** `stop` で止まるのは「今」だけです。`Loaded:` の行が `enabled` のままなので、起動したときに自動で動き出します。

| | 意味 | 変えるコマンド |
|---|---|---|
| active / inactive | **今** 動いているか | `start` / `stop` |
| enabled / disabled | **起動したとき** に自動で動くか | `enable` / `disable` |

この2つは別々に決まります。サーバーでは、Apache のようなサービスは「active で、しかも enabled」にしておくのが普通です。そうしておけば、サーバーを再起動しても Web サイトが止まりません。

今日は `enable` と `disable` は実行しません（`cron` は enabled のままにしておきます）。

</details>

---

## 4. 振り返り（5分）

### チェックリスト

> 💡 GitHub 上ではチェックボックスをクリックできません。自分のメモに書き写して、できたものに印を付けていきましょう。

- [ ] 「Command '…' not found」の候補や入れ方がどこから来ているか説明できる
- [ ] `sudo apt update` → `sudo apt install` で `tree` を入れられた
- [ ] `apt install` に `sudo` が必要な理由を説明できる
- [ ] `tree ~` で、自分のファイルが思った場所にあることを確かめた
- [ ] `systemctl status` で、サービスが動いているか確かめられる
- [ ] `systemctl stop` / `start` / `restart` でサービスを止める・起動する・再起動することができた
- [ ] active と enabled の違いを説明できる
- [ ] `~/notes/memo.md` に今日のメモを書いた

### 今日使ったコマンド

| コマンド | 何をする |
|---|---|
| `sudo apt update` | パッケージの一覧を最新にする |
| `sudo apt install パッケージ名` | パッケージを入れる |
| `tree ディレクトリ` | ディレクトリの中身を木の形で表示する |
| `which コマンド` | コマンドのプログラムがどこにあるか表示する |
| `systemctl status サービス名` | サービスの状態を表示する |
| `sudo systemctl stop サービス名` | サービスを止める |
| `sudo systemctl start サービス名` | サービスを起動する |
| `sudo systemctl restart サービス名` | サービスを再起動する（設定を読み込み直す） |

### 確認問題

1. パッケージを入れる前に `sudo apt update` を実行するのはなぜですか？
2. `apt install tree` で `are you root?` と表示されました。どうすればよいですか？
3. `systemctl status apache2` で `Active: inactive (dead)` と表示されました。何が起きていますか？ どうすれば動かせますか？
4. `Loaded:` の行に `disabled` と表示されているサービスは、Ubuntu を起動し直したあと、どうなりますか？

<details>
<summary>解答</summary>

1. 手元のパッケージの一覧を最新にするため。一覧が古いと、もうリポジトリにない古い版を取りに行って、失敗することがある
2. `sudo` を付けて、`sudo apt install tree` と実行する。パッケージを入れるにはシステムの場所に書き込む必要があり、管理者の権限が要る
3. Apache が止まっている。`sudo systemctl start apache2` で起動する
4. 自動では動き出さない（止まったまま）。動かすには `start` が必要。起動時に自動で動かしたいなら `enable` にする

</details>

---

## つまずきやすいポイント

| 症状 | 原因と対処 |
|---|---|
| `Could not open lock file …` / `are you root?` | `sudo` を付け忘れています。↑キーで呼び出して、先頭に `sudo ` を足しましょう |
| `Could not get lock …`（`lock` を含むエラー） | ほかの `apt` が動いています。少し待ってからやり直しましょう |
| `Unable to locate package …` | パッケージ名の打ち間違いか、`sudo apt update` を忘れています |
| `Do you want to continue? [Y/n]` で止まっている | 確認を待っています。`y` → `Enter` で続けます |
| `systemctl status` のあと、プロンプトに戻らない | `less` と同じ画面です。`q` で戻ります |
| `systemctl status` の表示が長くて、どこを見ればいいか分からない | いちばん上の塊の `Loaded:` と `Active:` の2行だけ見ます。空行のあとはログです。サービス名（`cron`）を付け忘れると、全部のサービスの状態が出てくるので、打った内容も確かめましょう |
| `systemctl stop` でパスワードを聞かれたり、`Access denied` と表示されたりする | `sudo` を付け忘れています |
| `Unit … could not be found.` | サービス名の打ち間違いか、そのソフトが入っていません |

---

## ふりかえりを送ろう

下の枠をコピーして、埋めてから Slack に送ってください（この枠はコピーして構いません）。翌日以降の教材の難しさの調整や、教材の表示の修正に使います。

📋 **コピーして Slack に送る**

```text
【Day 5 ふりかえり】
かかった時間：約　分
むずかしさ：1 2 3 4 5（1 = かんたん、5 = むずかしい）
コマンドの意味：だいたい分かった / 半分くらい分かった / ほぼ分からないまま打った
✏️ の問題：自分で打てた / 半分くらい / ほぼ答えを見た
active と enabled の違い：説明できる / なんとなく / まだあいまい
前の Day の見返し：ほぼ見なかった / ときどき見た / よく見た
止まった・迷ったところ：
自分で調べたこと：
予想が外れた問い：
ひとこと：

【教材と画面の違い】（分かる範囲で。空欄でも OK）
tree を打ったときの表示の1行目：
sudo なしの apt install tree のエラーの1行目（Error: か E: か）：
systemctl status cron で cron が見つかった：はい / いいえ（入れてから使った）
systemctl status cron の Loaded: の行：
その他、教材と表示が違ったところ：
```

---

## 次回予告

Day 6 では、ログとネットワークの基礎を学びます。今日の `systemctl status` のいちばん下に出ていた数行は、実はサービスの **ログ**（記録）の一部です。サービスが動かないときに原因を探す方法と、どのサービスがどの **ポート** で待っているかを確かめる方法を学びます。

> 💡 時間があるときや、少しだけ手を動かしたい日には、[第1部の練習問題](exercises-part1.md) に取り組んでみましょう。1題10分で、終わった Day の問題から好きな順に選べます。
