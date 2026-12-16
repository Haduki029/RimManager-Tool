# RimManager

RimTalk などの Mod が AI に送る会話を、RimWorld の外の「中継」から送るための Windows のツールです。
API キーを RimWorld の設定ファイルに置かずに済みます。
あわせて、Mod の一覧・Mod の DLL の検査・Mod のローカル版（Steam の自動更新から守る）が使えます。

このリポジトリは**配布専用**です。ビルド済みの zip だけを [Releases](https://github.com/Haduki029/RimManager-Tool/releases) に置いています（ソースコードは公開していません）。

> **正規版は、このリポジトリの [Releases](https://github.com/Haduki029/RimManager-Tool/releases) でだけ配ります。**
> ほかの場所にある物（別のサイト・ファイル共有・動画の説明欄・個人から渡された zip など）は、正規版ではありません。
> 改変されていたり、有害な物が混ぜられていたりするおそれがあるので、使わないでください。
> Discord などで新しい版を知らせるときも、ここへのリンクだけを貼ります。

> いまはテスト版です。不具合があり得ます。大事なセーブデータは、使う前に控えを取ってください。

## 中継で API キーを守る仕組み

![RimTalk に直接キーを入れた場合と、RimManager の中継を通した場合の比較](images/key-compare.svg)

RimTalk の設定に API キーを直接入れると、キーは RimWorld のメモリーと設定ファイルに平文のまま残ります。
同じゲームの中で動くほかの Mod は、そのキーを読めます。

RimManager は、本物のキーを中継（ゲームとは別のプロセス）だけに持たせます。
RimTalk には、この PC の中でしか通じないローカルトークンを渡します。
中継はトークンを確かめてから本物のキーに付け替え、AI の会社へ送ります。中継の受け口は `127.0.0.1` だけで、PC の外からは届きません。

| | 本物の API キー | ローカルトークン |
|---|---|---|
| 使える場所 | どこからでも（ネットの向こうの誰でも） | この PC の `127.0.0.1` からだけ |
| 使われる量 | AI の会社で決めた上限まで | 中継の上限まで |
| 漏れたときの手当て | AI の会社のサイトで失効させ、作り直す | RimManager で作り直し、RimTalk の設定へ書き直す |

守る相手は、ゲームの中で動く Mod・ブラウザ・PC の外です。PC そのものが乗っ取られた場合（同じ Windows のユーザーで動くマルウェアなど）は守れません。

## ダウンロード

[Releases](https://github.com/Haduki029/RimManager-Tool/releases) の、いちばん上の版の `RimManager-<版>.zip` を落としてください。
GitHub のアカウントは要りません。

リンクを開いたら、アドレスが `https://github.com/Haduki029/RimManager-Tool/releases` で始まることを確かめてください。
名前の似たリポジトリやサイトに注意してください。

## 本物かの確かめ方

各版のページに、zip の SHA-256 を書いています。PowerShell で次を打ち、出た値が同じか比べてください
（大文字と小文字の違いは気にしなくて大丈夫です）。

```powershell
Get-FileHash .\RimManager-<版>.zip -Algorithm SHA256
```

値が違えば、使わずに消してください。

## 要るもの

- Windows 10 / 11 の 64 ビット（x64）。管理者の権限は要りません
- RimWorld と RimTalk（確かめた版は zip の中の README.txt に書いています）
- 会話に使う AI のどれか: Google（Gemini）・Anthropic（Claude）の API キー、ChatGPT のプラン、
  またはこの PC の Ollama・LM Studio
- 画面は日本語だけです

## はじめかた

1. zip を右クリックして「すべて展開」し、展開したフォルダの中の `RimManager.exe` を起動します
   （zip を開いたまま起動すると、Mod の検査が動きません）
2. 「Windows によって PC が保護されました」と出たら、先に SHA-256 で本物か確かめてから、
   「詳細情報」→「実行」で起動します（署名をしていないため出ます）。「管理者として実行」はしないでください
3. 続きは、zip の中の `README.txt` を読んでください

## Mod の検査でできること・できないこと

Mod の検査は、DLL を動かさずに読み、知られている悪い手口に当たる組み合わせを調べる補助の仕組みです。
ウイルス対策ソフトの代わりにはならず、何も見つからなくても安全とは限りません。
「危険」「要確認」は悪い Mod という決めつけではなく、正当な Mod にも当たります。
くわしくは zip の中の `README.txt` を読んでください。

ウイルス対策ソフトが `scan-rules.json` を止めることがあります（悪い Mod を見分けるための見本の語を並べたファイルのため）。
対処も `README.txt` に書いています。

## 不具合・質問

配布用の Discord のスレッドで知らせてください。知らせ方（送ってよい物・送らないでほしい物）は `README.txt` にあります。
**API キー・トークン・ログをこのリポジトリや公開の場に貼らないでください。**

## 利用条件

[LICENSE.txt](LICENSE.txt) を読んでください。個人的で営利でない目的で、自分の PC で使うことだけを許しています。
再配布・改変した物の配布・販売はできません。無保証です。

## 非公式のツールです

Portions of the materials used to create this content/mod are trademarks and/or copyrighted works of Ludeon Studios Inc.
All rights reserved by Ludeon. This content/mod is not official and is not endorsed by Ludeon.

RimManager は、Ludeon Studios（RimWorld）・RimTalk の作者・Google・Anthropic・OpenAI が作った物でも、認めた物でもありません。
各社の名前は、各社の商標です。
