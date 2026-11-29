# 第1部の練習問題（1題10分）

第1部（Day 1〜6）の内容を、手を動かしておさらいする練習問題です。本編とは別に、**いつでも、どこからでも** 取り組めます。

- 1題は約10分です。時間がない日や、少しだけ手を動かしたい日に、1題だけやってみましょう。
- 「前提」の Day が終わっていれば、どの順番でも構いません。
- 📝 の付いた問題は、**ターミナルを使わずに** 紙やメモだけで解けます。PC を開く気力がない日にどうぞ。
- 答えは見ても大丈夫です。思い出せないときは、本編の「今日使ったコマンド」の表や、自分のメモを見ながら解きましょう。調べながら解くのも、立派な練習です。
- 練習用のファイルは、`~/drill` というディレクトリの中に作ります。本編の `practice` とは分けておきます。

## はじめに（最初の1回だけ）

練習用のディレクトリを作ります。

⌨️ **Ubuntu で入力**

```bash
mkdir ~/drill
```

> 🔍 **何をしている？**
>
> ホームディレクトリの中に `drill` というディレクトリを作ります（Day 2）。2回目以降に打って `File exists`（もうあります）と表示されても、問題ありません。

## 問題の一覧

| 番号 | 題名 | 前提 | ターミナル |
|---|---|---|---|
| [1](#1-ディレクトリの散歩) | ディレクトリの散歩 | Day 2 | 使う |
| [2](#2-パスの読み取りクイズ) | パスの読み取りクイズ | Day 2 | 📝 使わない |
| [3](#3-図のとおりに作る) | 図のとおりに作る | Day 3 | 使う |
| [4](#4-vim-の基本操作) | vim の基本操作 | Day 3 | 使う |
| [5](#5-設定ファイルを安全に書き換える) | 設定ファイルを安全に書き換える | Day 3 | 使う |
| [6](#6-権限の読み取りクイズ) | 権限の読み取りクイズ | Day 4 | 📝 使わない |
| [7](#7-permission-denied-の原因探し) | Permission denied の原因探し | Day 4 | 使う |
| [8](#8-ソフトを入れて取り除く) | ソフトを入れて取り除く | Day 5 | 使う |
| [9](#9-サービスの点検) | サービスの点検 | Day 5 | 使う |
| [10](#10-ログから探す) | ログから探す | Day 6 | 使う |
| [11](#11-ポート番号を当てる) | ポート番号を当てる | Day 6 | 使う |
| [12](#12-自分用のコマンド表を作る) | 自分用のコマンド表を作る | Day 6 | 使う（メモを書く） |

---

## 1. ディレクトリの散歩

**前提**：Day 2

ホームディレクトリから出発して、次の順に移動します。移動するたびに、**Enter を押す前に、プロンプトがどう変わるか予想** してから実行しましょう。

1. `/etc` に移動する
2. `/var/log` に移動する
3. ひとつ上（`/var`）に移動する
4. ホームディレクトリに戻る（2通りの方法で）
5. `practice` に移動して、今いる場所の **絶対パス** を表示する

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
cd /etc
cd /var/log
cd ..
cd ~
cd
cd ~/practice
pwd
```

- 4 は、`cd ~` と `cd`（何も付けない）のどちらでもホームディレクトリに戻れます。
- 5 の `pwd` は `/home/taro/practice` のように表示されます（`taro` は自分のユーザー名）。

</details>

---

## 2. パスの読み取りクイズ

**前提**：Day 2　📝 ターミナルを使わない

今、`/home/taro/practice` にいるとします。次の書き方は、それぞれどこを指しますか？ 絶対パス（`/` から始まる書き方）で答えましょう。

1. `greeting.txt`
2. `..`
3. `../notes/memo.md`
4. `~/notes`
5. `/notes`
6. `~root`

<details>
<summary>解答</summary>

1. `/home/taro/practice/greeting.txt`
2. `/home/taro`
3. `/home/taro/notes/memo.md`
4. `/home/taro/notes`（どこにいても同じ）
5. `/notes`（いちばん上のディレクトリの中。`~/notes` とは別の場所）
6. `/root`（`root` というユーザーのホームディレクトリ。Day 4）

</details>

---

## 3. 図のとおりに作る

**前提**：Day 3（Day 5 まで終わっていれば、最後に `tree` で確かめられます）

`~/drill` の中に、次の図のとおりにディレクトリとファイルを作りましょう。ファイルの中身は空でも、1行だけ書いても構いません。

🗺️ **ディレクトリの図**

```text
~/drill
└── shop
    ├── menu
    │   ├── coffee.txt
    │   └── tea.txt
    └── staff
        └── list.txt
```

作り終わったら、次の変更もしてみましょう。

1. `tea.txt` を `staff` の中へ移動する（間違えたことにする）
2. 間違いに気付いたので、`tea.txt` を `menu` の中へ戻す
3. `coffee.txt` のコピーを `coffee.txt.bak` という名前で作る

<details>
<summary>ヒント</summary>

- ディレクトリを作る：`mkdir`（Day 2）
- 空のファイルは、`vim ファイル名` で開いて、何も書かずに `:wq` で作れます（Day 3）
- 移動する：`mv`、コピーする：`cp`（Day 3）
- 今いる場所に迷ったら、`pwd` と `ls`（Day 2）

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
cd ~/drill
mkdir shop
mkdir shop/menu
mkdir shop/staff
vim shop/menu/coffee.txt
vim shop/menu/tea.txt
vim shop/staff/list.txt
mv shop/menu/tea.txt shop/staff/
mv shop/staff/tea.txt shop/menu/
cp shop/menu/coffee.txt shop/menu/coffee.txt.bak
```

`vim` の行は、開いたら `:wq` で保存して閉じます。

Day 5 まで終わっている人は、`tree ~/drill` で図と同じになっているか確かめましょう（`coffee.txt.bak` が増えているはずです）。

</details>

---

## 4. vim の基本操作

**前提**：Day 3

`~/drill/fruits.txt` を `vim` で作り、次の5行を入力して保存します。

⌨️ **vim の画面で入力**

```text
apple
banana
cherry
durian
elderberry
```

保存したら、もう一度開いて、次の操作をします。**マウスは使いません。**

1. `cherry` の行を消す
2. やっぱり消すのをやめる（元に戻す）
3. `durian` を探して、その行にカーソルを移す
4. ファイルの最後の行へ移動して、その下に `fig` を書き足す
5. 保存して閉じる

最後に、`cat` で中身を表示して、6行になっていることを確かめます。

<details>
<summary>ヒント</summary>

Day 3 の「覚えておくと便利な操作」の表を見ましょう。困ったら `Esc` → `:q!` で、保存せずにやり直せます。

</details>

<details>
<summary>解答例</summary>

1. 矢印キーで `cherry` の行に移動して `dd`
2. `u`
3. `/durian` → `Enter`
4. `G` → `o` → `fig` と入力 → `Esc`
5. `:wq` → `Enter`

⌨️ **Ubuntu で入力**

```bash
cat ~/drill/fruits.txt
```

👀 **表示例**

```text
apple
banana
cherry
durian
elderberry
fig
```

</details>

---

## 5. 設定ファイルを安全に書き換える

**前提**：Day 3

`~/drill/app.conf` を作り、次の内容を書いて保存します。

⌨️ **vim の画面で入力**

```text
# App settings
name=drill-app
port=3000
# log=on
```

次の作法どおりに、設定を書き換えましょう。

1. バックアップを取る
2. `port` を `4000` にし、`log=on` を有効にする（コメントアウトを外す）
3. どこを変えたか確かめる（**意図した2か所だけ** が変わっていること）
4. うまくいかなかったことにして、元に戻す
5. 元に戻ったことを確かめる

<details>
<summary>ヒント</summary>

Day 3 の4章「設定ファイルを安全に書き換える」と同じ流れです。使うコマンドは `cp`、`vim`、`diff`、`cat` です。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
cd ~/drill
cp app.conf app.conf.bak
vim app.conf
diff app.conf.bak app.conf
cp app.conf.bak app.conf
cat app.conf
```

`diff` の表示例：

👀 **表示例**

```text
3,4c3,4
< port=3000
< # log=on
---
> port=4000
> log=on
```

</details>

---

## 6. 権限の読み取りクイズ

**前提**：Day 4　📝 ターミナルを使わない

あなたは `taro` で、`taro` グループと `sudo` グループに入っています。次のファイルやディレクトリについて、`taro` が **できること** を答えましょう。

```text
1. -rw-r--r-- 1 taro     taro     120 Nov 30 10:00 diary.txt
2. -rw------- 1 root     root      80 Nov 30 10:00 secret.conf
3. -rwxr-xr-x 1 root     root    9000 Nov 30 10:00 backup.sh
4. drwxr-x--- 2 www-data www-data 4096 Nov 30 10:00 site
5. -r--r--r-- 1 taro     taro      50 Nov 30 10:00 readonly.txt
```

それぞれ、「読める / 書ける / 実行できる（ディレクトリなら中に入れる）」のどれができるか考えましょう。最後に、**`sudo` が必要になるのはどれか** も答えます。

<details>
<summary>解答</summary>

| 番号 | `taro` は何者？ | 使われる権限 | できること |
|---|---|---|---|
| 1 | 持ち主 | `rw-` | 読める、書ける |
| 2 | それ以外の人 | `---` | 何もできない |
| 3 | それ以外の人 | `r-x` | 読める、実行できる（書き換えはできない） |
| 4 | それ以外の人（`www-data` グループではない） | `---` | 一覧も、中に入ることもできない |
| 5 | 持ち主 | `r--` | 読めるだけ。書き換えるには、自分で `chmod u+w` すればよい（持ち主なので `sudo` は不要） |

`sudo` が必要になるのは、**2**（読むにも書くにも）、**3**（書き換えるとき）、**4**（中を見るとき）です。持ち主が `root` や `www-data` で、`taro` には権限がないからです。

</details>

---

## 7. Permission denied の原因探し

**前提**：Day 4

まず、次のコマンドで「なぜか読めないファイル」を作ります（このコマンドは、そのまま打って構いません）。

⌨️ **Ubuntu で入力**

```bash
cd ~/drill
vim mystery.txt
```

> 🔍 **何をしている？**
>
> `~/drill` に移動して、`mystery.txt` を `vim` で開きます。`i` で何か1行書いて、`Esc` → `:wq` で保存します。

⌨️ **Ubuntu で入力**

```bash
chmod a-r mystery.txt
```

> 🔍 **何をしている？**
>
> 全員（`a`）から読む権限（`r`）を取り除いています。ここから先は、何が起きたか知らないふりをして進めます。

**お題**：`cat mystery.txt` を実行すると、`Permission denied` になります。Day 4 で学んだ **2つの確認** をしてから、原因を言葉で説明し、`sudo` を使わずに直してください。

<details>
<summary>ヒント</summary>

「Permission denied」が出たら、**自分は誰か** と **相手の権限** を確かめます（Day 4 の4章）。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
whoami
ls -l mystery.txt
chmod u+r mystery.txt
cat mystery.txt
```

- `whoami` → `taro`
- `ls -l` → `--w------- 1 taro taro …` のように、持ち主は `taro` だが、持ち主の `r` がない
- 原因：持ち主の `taro` に、読む権限がないから
- 直し方：持ち主なので、`sudo` なしで `chmod u+r` で読む権限を付けられる

</details>

---

## 8. ソフトを入れて取り除く

**前提**：Day 5

`cowsay` という、牛がセリフをしゃべる絵を表示する遊びのソフトがあります。次の順に操作しましょう。

1. `cowsay` がどんなパッケージか、説明を見る
2. 入れる（入れる前の作法も忘れずに）
3. `cowsay Hello` を実行して、牛にしゃべらせる
4. `cowsay` のプログラムがどこにあるか調べる
5. 取り除く
6. もう一度 `cowsay Hello` を実行して、どうなるか確かめる

<details>
<summary>ヒント</summary>

Day 5 の「`apt` のよく使う形」の表を見ましょう。プログラムの場所を調べるコマンドも Day 5 に出てきました。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
apt show cowsay
sudo apt update
sudo apt install cowsay
cowsay Hello
which cowsay
sudo apt remove cowsay
cowsay Hello
```

- `which cowsay` は `/usr/games/cowsay` と表示されます。遊びのソフトは `/usr/bin` ではなく `/usr/games` に置かれる決まりです。
- 取り除いたあとは、`Command 'cowsay' not found, but can be installed with: …` のように、Day 5 で見た「入れ方」の表示に戻ります。

</details>

---

## 9. サービスの点検

**前提**：Day 5

`cron` サービスについて、次の4つを調べて、メモに書きましょう。

1. 今、動いているか（active か）
2. Ubuntu を起動したときに、自動で動き出すか（enabled か）
3. いつから動いているか
4. 再起動して、3 の時刻が変わることを確かめる

<details>
<summary>ヒント</summary>

`systemctl status` の `Active:` と `Loaded:` の行を見ます（Day 5 の3章）。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
systemctl status cron
sudo systemctl restart cron
systemctl status cron
```

1. `Active: active (running)` なら動いている
2. `Loaded:` の行に `enabled` があれば、自動で動き出す
3. `Active:` の行の `since` のうしろが、動き始めた時刻
4. 再起動したあとは、`since` のうしろが今の時刻になる

</details>

---

## 10. ログから探す

**前提**：Day 6

`cron` を止めて、また起動します。そのあと、ログの中から **止めた時刻** と **起動した時刻** を探して、メモに書きましょう。

<details>
<summary>ヒント</summary>

止める・起動するは `systemctl`（Day 5）、ログを見るのは `journalctl`（Day 6）です。ログでは、止めたときに `Stopped`、起動したときに `Started` という言葉が出ます。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**

```bash
sudo systemctl stop cron
sudo systemctl start cron
journalctl -u cron -n 10
```

`Stopped cron.service …` の行と `Started cron.service …` の行の、左端の日時を読みます。ログが出ないときは、`sudo` を付けて `journalctl` を実行します。

</details>

---

## 11. ポート番号を当てる

**前提**：Day 6

Day 6 の小さな Web サーバーを、今度は **8080番** のポートで動かします。2つのタブを使います。

1. 1つ目のタブで、`~/drill` を8080番で公開する
2. 2つ目のタブで、何番のポートで何が待っているか確かめる
3. 2つ目のタブで、`curl` を使って Web サーバーにアクセスする。`~/drill` の中のファイル名が表示されれば成功
4. 1つ目のタブのログで、`200` が出ていることを確かめる
5. Web サーバーを止めて、ポートの一覧から8080番が消えたことを確かめる

<details>
<summary>ヒント</summary>

Day 6 の3章と同じ流れです。ポート番号のところを `8000` から `8080` に変えます。

</details>

<details>
<summary>解答例</summary>

⌨️ **Ubuntu で入力**（1つ目のタブ）

```bash
cd ~/drill
python3 -m http.server 8080
```

⌨️ **Ubuntu で入力**（2つ目のタブ）

```bash
ss -tlnp
curl http://localhost:8080/
```

1つ目のタブで `Ctrl + C` を押して止めてから、2つ目のタブでもう一度 `ss -tlnp` を実行します。

</details>

---

## 12. 自分用のコマンド表を作る

**前提**：Day 6

Day 1〜6 の「今日使ったコマンド」の表を見ながら、**自分の言葉で** コマンド表を作り、`~/notes/memo.md` に書き足しましょう。

- 本編の表を丸写しするのではなく、「いつ使うか」を自分の言葉で書くのがコツです。
- 自分がよく忘れるコマンドには、印を付けておきましょう。

📝 **メモの例**

```markdown
## コマンド表（第1部）

### 場所
- pwd：迷子になったら最初に打つ
- cd ~/practice：どこにいても practice へ行ける

### 権限
- ls -l：Permission denied が出たら、まずこれ ★よく忘れる
```

このメモは、Day 15 で自分の手順書を作るときの材料になります。第2部に進んでからも、書き足していきましょう。

---

## 片付け

練習問題が全部終わったら、`~/drill` は消しても構いません。残しておいて、あとで見返しても大丈夫です。

⌨️ **Ubuntu で入力**

```bash
rm -r ~/drill
```

> 🔍 **何をしている？**
>
> `~/drill` を中身ごと削除します（Day 3）。消したものは戻せないので、残したいファイルがないか、先に確かめましょう。
