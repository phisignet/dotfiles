# zsh環境構築の備忘録

作成日：2026-12-19

---

## 0. 最終的な構成

| 役割 | 使っているもの |
|---|---|
| シェル | zsh |
| 土台の設定 | Oh My Zsh（テーマなし） |
| プロンプト | Starship |
| プラグイン | 必要なものだけ（sudo、z、fzf など） |

### `~/.zshrc` の要点

```bash
export ZSH="$HOME/.oh-my-zsh"

ZSH_THEME=""                 # テーマなし（Starshipに任せる）
HIST_STAMPS="yyyy-mm-dd"     # 履歴の日付形式（任意）

plugins=(
  sudo
  z
  extract
  colored-man-pages
  command-not-found
  fzf
  # zsh-syntax-highlighting を使う場合は必ず最後に書く
)

source $ZSH/oh-my-zsh.sh

# ---- ここから下は source の行より後に書く ----
export EDITOR='nvim'
# export PATH="$HOME/.local/bin:$PATH"   # starship を ~/.local/bin に入れた場合
[[ -f ~/.zshrc.local ]] && source ~/.zshrc.local   # 秘密の設定用（Gitに入れない）

eval "$(starship init zsh)"   # 最後
```

### `.zshrc` の書く場所のルール

- `ZSH_THEME`、`plugins`、`HIST_STAMPS`、`zstyle ':omz:update'` など、Oh My Zshが読み込むときに参照する設定
  → `source $ZSH/oh-my-zsh.sh` より**前**
- `EDITOR`、`alias`、`PATH` など自分用の設定
  → `source $ZSH/oh-my-zsh.sh` より**後**
- `eval "$(starship init zsh)"` → 最後の方
- 変更の反映 → `exec zsh`

---

## 1. シェルの選び方

| シェル | 特徴 | 向いている人 |
|---|---|---|
| bash | ほぼすべてのLinuxに標準で入っている。スクリプトの事実上の標準 | サーバー作業が多い人、スクリプトを書く人 |
| zsh | bashとほぼ同じ書き方で、補完・履歴・プロンプトが強力。macOSの標準 | 迷ったらこれ |
| fish | 設定なしで予測表示や色付けが使える。ただしPOSIX非互換で、bash向けのワンライナーが動かないことがある | 設定せずに快適に使いたい人 |

**定番の使い分け：普段の対話シェルは zsh（または fish）、スクリプトは bash**

### bashとzshのカスタマイズの違い

bashもカスタマイズできる（`.bashrc`、`PS1`、Starship、bash-completion、Oh My Bash、ble.sh など）。
ただし zsh は次のような機能がシェル自体に組み込まれていて、拡張しやすい。

- 高機能な補完（メニュー選択、途中省略、説明付き候補）
- 右側のプロンプト（`RPROMPT`）
- 強力なファイル名パターン（`**/*.txt` など）
- 入力欄の動作を作り変えられる仕組み（ZLE）
- 打ち間違いの訂正、複数ターミナル間の履歴共有

### 豆知識

- 読み方：日本では「ゼットシェル」が一般的。英語では「ズィーシェル」（米）、「ゼッドシェル」（英）
- 名前の由来：作者 Paul Falstad が世話になったTA、Zhong Shao のログインIDが「zsh」だったから

---

## 2. zsh の初回起動画面（zsh-newuser-install）

`~/.zshrc` などの設定ファイルがないと表示される。

| キー | 動作 |
|---|---|
| q | 何もせず終了（次回も表示される） |
| 0 | コメントだけの空の `~/.zshrc` を作って終了（Oh My Zsh を入れる予定ならこれ） |
| 1 | 対話形式で1つずつ設定 |
| 2 | ディストリのおすすめ設定を `~/.zshrc` に書き込む（迷ったらこれ） |

- Ubuntu/Debian のおすすめ設定ファイル：`/etc/zsh/newuser.zshrc.recommended`
- 画面を再表示する方法：

```bash
autoload -Uz zsh-newuser-install
zsh-newuser-install -f
```

---

## 3. Oh My Zsh

zsh の設定をまとめて管理する無料のフレームワーク。

### インストール後に見た目が変わらないときのチェック

1. ターミナルを開き直す、または `exec zsh`
2. `echo $0` で zsh が動いているか確認（`bash` なら `chsh -s $(which zsh)` → ログインし直す）
3. `~/.zshrc` に `source $ZSH/oh-my-zsh.sh` の行があるか確認
   - なければテンプレートをコピー：

```bash
cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
```

### Oh My Zsh の3つの機能

**1. zsh の使い勝手を良くする初期設定**
- 補完：大文字・小文字を区別しない、メニューで選べる、`cd /u/lo/b` + Tab → `/usr/local/bin`
- 履歴：大量保存、複数ターミナル間で共有、途中まで入力して↑で前方一致検索
- ディレクトリ：フォルダ名だけで移動（auto_cd）、移動履歴の記録（`d` → 番号）
- ターミナルのタブ名の自動設定
- URL を貼り付けたときの自動エスケープ

**2. プラグイン（300種類以上）**
- `plugins=(...)` に名前を書くだけで有効になる
- 一覧：`~/.oh-my-zsh/plugins/`（各フォルダに README あり）

**3. 管理用の `omz` コマンド**

```bash
omz update          # 本体を更新
omz plugin list     # プラグイン一覧
omz theme list      # テーマ一覧
omz reload          # .zshrc を読み込み直す
```

### テーマ

- `ZSH_THEME="名前"` で指定
- `ZSH_THEME=""`（空欄）や行がない場合 → **テーマなし**（robbyrussell にはならない）
  - Starship なし → zsh の素のプロンプト（`ホスト名%`）
  - Starship あり → Starship の見た目
- robbyrussell が「標準」と呼ばれるのは、テンプレートの `.zshrc` に最初から書かれているから
- `ZSH_THEME="random"` → 起動のたびにランダム（試すのに便利）
- テーマは基本的に見た目だけに影響する。ただし
  - 表示する情報が多いと、プロンプトの表示が遅くなる（大きな Git リポジトリで特に）
  - 中身は普通の zsh スクリプトなので、ls の色などを少し変えるテーマもある
  - 確認：`~/.oh-my-zsh/themes/テーマ名.zsh-theme`

| 内蔵テーマ | 特徴 | 専用フォント |
|---|---|---|
| robbyrussell | 標準。シンプル | 不要 |
| agnoster | Powerline 風の色付きブロック | **必要** |
| af-magic | 落ち着いた配色 | 不要 |
| bira | 2行表示で見やすい | 不要 |
| ys | 2行表示で情報量多め | 不要 |
| avit | すっきりした2行表示 | 不要 |

外部テーマ：
- **Powerlevel10k**：`p10k configure` のウィザードが魅力。ただし現在はメンテナンスがほぼ止まっている（新機能なし、バグ修正もほぼなし）
- **Spaceship**：Starship の元になった zsh 用テーマ

---

## 4. Starship

**プロンプトの見た目だけ**を担当する独立したツール（Rust 製）。Oh My Zsh の一部ではない。

### インストール

```bash
# sudo が使える場合
curl -sS https://starship.rs/install.sh | sh

# sudo が使えない場合
mkdir -p ~/.local/bin
curl -sS https://starship.rs/install.sh | sh -s -- -b ~/.local/bin
```

- `~/.local/bin` に入れた場合、`.zshrc` に `export PATH="$HOME/.local/bin:$PATH"` が必要
  （Ubuntu では `.profile` が PATH に追加してくれるが、zsh は `.profile` を読まない）

### Oh My Zsh と共存させるときのポイント

1. `ZSH_THEME=""` にする
2. `eval "$(starship init zsh)"` を `source $ZSH/oh-my-zsh.sh` より**後**に書く
   （前に書くと Oh My Zsh のテーマで上書きされる）

| | Oh My Zsh | Starship |
|---|---|---|
| プロンプトの見た目 | ○（テーマ） | ◎ |
| 補完・履歴の設定 | ◎ | × |
| エイリアス | ◎ | × |
| プラグイン | ◎ | × |
| 対応シェル | zsh のみ | ほぼ全部 |

→ 「見た目は Starship、それ以外は Oh My Zsh」が定番の組み合わせ

### 主な機能

- フォルダの中身に応じて自動で情報を表示（Git の状態、Node.js や Python のバージョンなど）
- 時間がかかったコマンドの実行時間を表示（標準では2秒以上）
- コマンドが失敗するとプロンプトの記号が赤くなる
- SSH 接続中だけユーザー名とホスト名を表示

### 便利なコマンド

```bash
starship explain    # プロンプトの各部分の意味を説明
starship timings    # 各部分の表示にかかった時間
starship config     # 設定ファイルをエディタで開く
starship preset --list
starship preset no-nerd-font -o ~/.config/starship.toml
```

| プリセット | 特徴 | Nerd Font |
|---|---|---|
| no-nerd-font | 標準からフォント依存の記号を除いたもの | 不要 |
| plain-text-symbols | 記号の代わりに文字 | 不要 |
| pure-preset | ミニマルな Pure 風 | 不要 |
| pastel-powerline / tokyo-night | 色付きブロック | 必要 |

### 設定例（`~/.config/starship.toml`）

```toml
add_newline = false

[cmd_duration]
min_time = 3_000

[time]
disabled = false

# 今どのシェルにいるか表示
[shell]
disabled = false
zsh_indicator = "zsh"
bash_indicator = "bash"
fish_indicator = "fish"
```

- 設定ファイルがなくても標準の見た目で動く

### フォントについて

- Nerd Font は**ターミナルアプリを動かしている側（手元の PC）**に入れる。SSH 先のサーバーに入れても意味がない
- 定番：JetBrainsMono Nerd Font、HackGen Console NF（日本語対応）

### 複数のシェルで使う

| シェル | 設定ファイル | 追加する行 |
|---|---|---|
| zsh | `~/.zshrc` | `eval "$(starship init zsh)"` |
| bash | `~/.bashrc` | `eval "$(starship init bash)"` |
| fish | `~/.config/fish/config.fish` | `starship init fish \| source` |
| PowerShell | `$PROFILE` | `Invoke-Expression (&starship init powershell)` |

- 設定ファイル（starship.toml）は全シェル共通
- シェルごとに変えたいとき：`export STARSHIP_CONFIG=~/.config/starship-bash.toml`
- `STARSHIP_SHELL` 変数：Starship が今のシェルを認識するためのもの
- ファイルへの追記は `>>`。`>` だと中身が消えて上書きされるので注意

### 元に戻す

`eval "$(starship init zsh)"` の行を消す（またはコメントアウト）→ `exec zsh`

---

## 5. プラグイン

### おすすめ（Oh My Zsh に同梱）

| プラグイン | できること |
|---|---|
| sudo | Esc を2回押すと先頭に sudo を付ける |
| z | `z 名前の一部` でよく行くディレクトリにジャンプ |
| extract | `x ファイル名` で形式を気にせず解凍 |
| colored-man-pages | man に色を付ける |
| command-not-found | 未インストールのコマンドを打つと、apt のパッケージ名を教えてくれる |
| git | Git のエイリアス（約200個）と補完 |
| docker / docker-compose | 補完の強化 |
| fzf | fzf 本体が必要。Ctrl+R（履歴検索）、Ctrl+T（ファイル検索）、Alt+C（フォルダ移動） |

SSH 先のサーバーではあまり役に立たないもの：copypath / copyfile（クリップボード）、web-search（ブラウザ）

### 外部プラグイン

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

- zsh-autosuggestions：履歴をもとに候補を薄く表示。→キーで確定。履歴が少ないうちはあまり出ない
- zsh-syntax-highlighting：コマンドに色付け。**plugins の最後**に書く

Oh My Zsh なしで使う場合（apt で入れたとき）：

```bash
source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

### fzf プラグインのエラー

`[oh-my-zsh] fzf plugin: Cannot find fzf installation directory.`
→ fzf 本体が入っていない。

```bash
which fzf                  # 確認
sudo apt install fzf       # sudo が使える場合

# sudo が使えない場合
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install             # key bindings / completion は y、設定ファイルの更新は n
```

### 注意

- プラグインを増やすほど起動が遅くなる。2〜3個ずつ試す
- `plugins=()` にすると git のエイリアスなどはなくなるが、Oh My Zsh 本体の機能は残る

---

## 6. エイリアス

### 確認方法

```bash
alias               # 一覧
alias | grep ls     # 絞り込み
alias | wc -l       # 数
whence -v ll        # 1つの中身を確認
```

入力中に **Alt+?**（または Esc → ?）でも確認できる。
（`which-command=whence` というエイリアスはこのショートカットのためのもの）

### Oh My Zsh 本体のエイリアス

| よく使う度 | エイリアス | 説明 |
|---|---|---|
| ◎ | `...` `....` | 2つ上、3つ上へ移動（引数にも使える） |
| ◎ | `-` | 直前のディレクトリへ（`cd -`） |
| ◎ | `l` `la` `ll` | ls の詳細表示 |
| ○ | `md` | `mkdir -p` |
| ○ | `1`〜`9` | `d` で表示される移動履歴の番号へ移動 |
| ○ | `_` | `sudo` |
| 自動 | `ls` `grep` | 色付け、`.git` などの除外 |
| 自動 | `history` | 履歴表示の改良版 |
| 裏方 | `which-command` | Alt+? 用 |
| 裏方 | `egrep` `fgrep` | 非推奨の egrep/fgrep を `grep -E/-F` に置き換え |
| ほぼ使わない | `rd` `lsa` `globurl` | |

**まず覚える4つ：`...`、`-`、`ll`、`d` → 番号**

### git プラグインの主なエイリアス

| エイリアス | 中身 |
|---|---|
| `gst` | git status |
| `ga` | git add |
| `gcmsg "msg"` | git commit -m |
| `gp` | git push |
| `gl` | git pull |
| `glog` | git log --oneline --decorate --graph |

**危険なもの（作業内容が消える）**：`grhh`（reset --hard）、`gwipe`、`gpristine`、`gpf!`（強制 push）

### bash（Ubuntu の .bashrc）と Oh My Zsh の比較

| エイリアス | bash | Oh My Zsh |
|---|---|---|
| `l` | `ls -CF`（一覧＋記号） | `ls -lah`（詳細・全部） |
| `la` | `ls -A`（隠しファイルも一覧） | `ls -lAh`（隠しファイルも詳細） |
| `ll` | `ls -alF`（詳細・全部＋記号） | `ls -lh`（詳細・**隠しファイルなし**） |
| `ls` | `ls --color=auto` | `ls --color=tty`（意味は同じ） |
| `lsa` | なし | `ls -lah` |

Oh My Zsh での使い分け：
- `ll`：普通のファイルだけ詳しく
- `la`：隠しファイルも詳しく
- `l`：`.` と `..` も含めて全部

上書きしたいときは `source $ZSH/oh-my-zsh.sh` より後に書く：

```bash
alias ll='ls -lhF'
```

`ll` は Starship ではなく Oh My Zsh が定義している。zsh は `.bashrc` を読まないので、bash の `ll` は zsh では使えない。

### ls のオプション

| オプション | 意味 |
|---|---|
| `-l` | 詳細表示 |
| `-a` | 隠しファイルと `.` `..` も表示 |
| `-A` | 隠しファイルを表示（`.` `..` は除く） |
| `-h` | サイズを読みやすい単位で（50K など） |
| `-F` | 末尾に種類の記号（`/` ディレクトリ、`*` 実行可能、`@` シンボリックリンク、`\|` FIFO、`=` ソケット） |
| `-C` | 複数列・縦方向の順（ターミナルでの標準。パイプ先でも複数列にしたいときに使う） |
| `-x` | 複数列・横方向の順 |
| `-1` | 1行に1ファイル |

- `-a` で表示される `.` の行から、今いるディレクトリ自体の権限や所有者がわかる
- `-l` と `-F` を併用すると、シンボリックリンクは `名前 -> リンク先` 表示になる

---

## 7. 履歴の仕組み

| | Ubuntu の bash | 素の zsh | Oh My Zsh |
|---|---|---|---|
| 保存先 | `~/.bash_history` | なし（保存されない） | `~/.zsh_history` |
| ファイルに残す件数 | 2,000件 | 0件 | 10,000件 |
| 起動中に覚える件数 | 1,000件 | 少ない | 50,000件 |
| ファイルに書くタイミング | 終了時 | ― | コマンドを実行するたび |
| 複数ターミナルで共有 | しない | ― | する |
| 実行日時の記録 | なし | ― | あり |

```bash
echo $HISTFILE $HISTSIZE $SAVEHIST   # 設定の確認
```

- **直前と同じコマンド**は保存しない（`ls` を10回続けても1回分。残るのは最初の1回）
- 間に別のコマンドを挟めば保存される。`ls` と `ls -la` は別物として記録される
- **先頭にスペース**を付けたコマンドは保存されない（パスワードを含むコマンドなどに）
- `HIST_STAMPS="yyyy-mm-dd"` で `history` の日付表示を日本式に
- ファイルができるのを待つときは：`watch -n 2 ls -la`（Ctrl+C で終了）

---

## 8. シェルスクリプト

### シバン（shebang）

スクリプトの1行目の `#!` から始まる行。「このファイルをどのプログラムで実行するか」を OS に伝える。

| シバン | 実行に使われるもの | よく使われる場面 |
|---|---|---|
| `#!/bin/bash` | `/bin/bash` | 昔からの定番 |
| `#!/usr/bin/env bash` | PATH から探した bash | **最近の推奨** |
| `#!/bin/sh` | `/bin/sh`（Ubuntu では dash） | POSIX sh で書くスクリプト |
| `#!/usr/bin/env python3` | Python | 他の言語 |

- `env` を使うと、macOS の Homebrew 版 bash、FreeBSD、NixOS などでも動く
- `#!/usr/bin/env bash -e` のようにオプションを付けると Linux ではエラー → オプションは2行目以降に

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- シバンなしで `./script.sh` を実行すると、呼び出したシェルによって動きが変わる

### スクリプトの呼び方

| 呼び方 | 使うシェル | 実行権限 | 変数の共有 |
|---|---|---|---|
| `./script.sh` | シバンで決まる | 必要（`chmod +x`） | しない |
| `bash script.sh` | 必ず bash（シバンは無視） | 不要 | しない |
| `source script.sh` / `. script.sh` | 呼び出し元と同じ | 不要 | **する** |

- 基本は `./script.sh`（どのシェルで動かすかは呼ばれる側が決める）
- `bash -x script.sh`：実行されるコマンドを1行ずつ表示（デバッグ用）
- `source`：共通の関数や設定を読み込みたいとき
- `./` は「今いるディレクトリ」が基準。スクリプトと同じフォルダのファイルを確実に呼ぶには：

```bash
script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
"$script_dir/other.sh"
```

### スクリプトを bash で書く理由

- ほぼすべての Linux に入っている（zsh は入っていない環境がある）
- 解説やサンプルがほとんど bash 前提
- ShellCheck（スクリプトの間違いを指摘するツール）が使える（zsh は非対応）
- 例外：macOS の bash は古い（3.2）、Alpine などには bash がない

### POSIX sh

Unix 系シェルの共通規格。この範囲で書けば `/bin/sh` がどのシェルでも動く。

使われる場面：
- **OS の起動スクリプトなど**：軽くて速い dash で実行できる。`/bin/sh` はどの Unix 系 OS にも必ずある
- **Docker の ENTRYPOINT**：Alpine には bash がない、distroless にはシェル自体がない

| ベースイメージ | シェル |
|---|---|
| ubuntu / debian | bash と dash |
| alpine | BusyBox の ash のみ |
| distroless など | なし |

ENTRYPOINT スクリプトの例：

```sh
#!/bin/sh
set -eu

if [ ! -f /app/config.yml ]; then
  cp /app/config.default.yml /app/config.yml
fi

exec "$@"   # シェル自身を本来のコマンドに置き換える（停止の合図が正しく届く）
```

| やりたいこと | bash | POSIX sh |
|---|---|---|
| 条件判定 | `[[ $a == "x" ]]` | `[ "$a" = "x" ]` |
| 配列 | `arr=(a b c)` | なし |
| 連番 | `{1..5}` | `seq 1 5` |
| ファイル読み込み | `source file` | `. file` |

- Ubuntu の `/bin/sh` は dash。`#!/bin/sh` で bash の機能を使うとエラーになる
- 確認方法：シバンを `#!/bin/sh` にして ShellCheck にかける、`dash script.sh` で実行してみる
- 普段は bash で書き、はっきりした理由があるときに POSIX sh を選ぶ

---

## 9. dotfiles の管理

### Gist かリポジトリか

| | Gist | リポジトリ |
|---|---|---|
| 向いている規模 | 2〜3ファイル | ファイルが増えても OK |
| フォルダ構造 | 作れない | 作れる |
| 非公開 | Secret でも URL を知っていれば見られる | Private にできる |

→ 小さく始めるなら Gist、長く使うなら **Private の `dotfiles` リポジトリ**

### フォルダ構成（GNU Stow 方式）

```
dotfiles/
├── README.md          # インストール手順のメモ
├── .gitignore         # .zshrc.local を書く
├── zsh/
│   └── .zshrc
├── starship/
│   └── .config/
│       └── starship.toml
└── nvim/
    └── .config/
        └── nvim/
```

```bash
sudo apt install stow
mkdir -p ~/dotfiles/zsh
mv ~/.zshrc ~/dotfiles/zsh/
cd ~/dotfiles
stow zsh                 # ~/.zshrc -> dotfiles/zsh/.zshrc のリンクができる

# sudo が使えない場合
ln -s ~/dotfiles/zsh/.zshrc ~/.zshrc
```

### 入れるもの

| カテゴリ | ファイル |
|---|---|
| シェル | `.zshrc`、`.zprofile` / `.zshenv`、`.bashrc`、`starship.toml` |
| Git | `.gitconfig`（最優先）、`.config/git/ignore` |
| エディタ | `.config/nvim/`、`.vimrc` |
| ターミナル | `.tmux.conf`、`.ssh/config`（Private リポジトリのみ）、ターミナルアプリの設定 |
| その他 | `~/.config/` 以下の各ツールの設定 |

### 入れないもの

- 秘密鍵（`~/.ssh/id_*`）
- 履歴（`.zsh_history`、`.bash_history`）
- 認証情報（`.aws/credentials`、`.kube/config`、`.npmrc`、`.netrc`、`.config/gh/hosts.yml`）
- `~/.oh-my-zsh/`（公式コマンドで入れ直す。自動更新で中身が変わる。それ自体が Git リポジトリ）
  - ただし `~/.oh-my-zsh/custom/` に自分で作ったファイルがあれば管理する
- 外部プラグイン（README に clone の手順をメモ）
- `starship.toml` は、作っていなければ不要（ファイルがなくても動く）

### 秘密の設定は別ファイルに

```bash
# ~/.zshrc の最後
[[ -f ~/.zshrc.local ]] && source ~/.zshrc.local
```

`.zshrc.local` は `.gitignore` に書いて Git に入れない。

### README にメモしておくこと

- Oh My Zsh のインストール
- Starship のインストール（入れないと `.zshrc` の `eval` 行でエラーになる）
- 外部プラグインの clone、fzf のインストール

### VS Code などの GUI アプリ

- **Settings Sync**（歯車 → Backup and Sync Settings）で同期するのが簡単
- 自分で管理する場合の場所：
  - Linux：`~/.config/Code/User/`
  - macOS：`~/Library/Application Support/Code/User/`
  - Windows：`%APPDATA%\Code\User\`
- 拡張機能の一覧：

```bash
code --list-extensions > extensions.txt
xargs -L 1 code --install-extension < extensions.txt
```

- Remote-SSH で接続している場合、設定はほぼ手元の PC 側にある
- プロジェクトの `.vscode/settings.json` はそのプロジェクトのリポジトリで管理
- 目安：GUI アプリは同期機能、CLI ツールは dotfiles

---

## 10. トラブルシューティング集

| 症状 | 原因と対処 |
|---|---|
| Oh My Zsh を入れたのに見た目が変わらない | `exec zsh` / `echo $0` で zsh か確認 / `.zshrc` に `source $ZSH/oh-my-zsh.sh` があるか確認（なければテンプレートをコピー） |
| ログイン時に bash が起動する | `grep ユーザー名 /etc/passwd` で確認 → `chsh -s $(which zsh)` → ログインし直す |
| Starship に変わらない | `ZSH_THEME=""` にする / starship の行を `source` の行より後に / `which starship` で確認 |
| `command not found: starship` | `~/.local/bin` を PATH に追加（zsh は `.profile` を読まない） |
| 記号が `?` や四角に化ける | 手元の PC に Nerd Font を入れてターミナルで選ぶ / フォント不要のテーマ・プリセットを使う |
| `ll` で隠しファイルが出ない | Oh My Zsh の `ll` は `ls -lh`。`la` か `l` を使う |
| fzf プラグインのエラー | fzf 本体をインストール、または plugins から外す |
| 予測表示が出ない | zsh-autosuggestions が必要 / 履歴が少ないうちは出にくい |
| `#!/bin/sh` のスクリプトが Ubuntu でエラー | `/bin/sh` は dash。bash の機能を使っているなら `#!/usr/bin/env bash` に |
| `.bashrc` の中身が消えた | `>` で上書きした。追記は `>>` |

### 状況確認に便利なコマンド

```bash
echo $0                     # 今のシェル
echo $SHELL                 # ログインシェル
which starship              # コマンドの場所
whence -v ll                # エイリアスや関数の中身
grep -n -e ZSH_THEME -e 'oh-my-zsh.sh' -e starship ~/.zshrc   # .zshrc の関係する行
env | grep -i shell         # シェル関連の環境変数
```