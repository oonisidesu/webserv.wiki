使い方

ある程度完成したら、このテストケースをもとにテストし、問題点をissueとして立てる。
これらのテストケースにチェックを入れるのは最終確認の時とし、それまではこれをコピーして使う

---

Mandatory Part
# Preliminary Test
- [ ] エラーや警告なしにコンパイルすることができる

# Makefile
- [ ] 変数`NAME`が存在する
- [ ] 実行ファイルの名前が指定通りになっている(webserv)
- [ ] ソースファイルの名前が明示的に示されている
- [ ] コンパイラは`c++`になっている
- [ ] C++98を使っている
- [ ] サブジェクトに指定された必須のコンパイルオプションを使っている(`-Wall -Wextra -Werror`)
- [ ] ターゲット`all`、`clean`、`fclean`、`re`が存在しており、適切な処理が設定されている

# Basic Test
- [ ] 適切な設定ファイルを用いて`./webserv configuration_file`と実行すると、webservが起動する
- [ ] 引数なしで実行すると、デフォルトのパスを用いてwebservが起動する

# Config File
## Parse Test
- [ ] 

## Behavior Test
- [ ] 

# Request Test
## Parse Test
- [ ] 

# Methods Test
## GET Test
- [ ] 

## POST Test
- [ ] 

## DELETE Test
- [ ] 

# CGI Test
- [ ] 

# Redirect Test
- [ ] Redirectがループしており、CGIがClient Redirect Responseを返すとき(基本的にはクライアントが対応するべき問題なので、特に何もする必要はないかも)
- [ ] Redirectがループしており、CGIがLocal Redirect Responseを返すとき

# Load Test
- [ ] siegeなどのツールを使って、負荷テストを行う

# Browser Test
## Major Browser
- [ ] Google Chrome
- [ ] Mozilla Firefox
- [ ] Microsoft Edge
- [ ] Apple Safari (macOS only, Windows version deprecated)
- [ ] Opera
- [ ] Brave
- [ ] Vivaldi
- [ ] Tor Browser
## Lightweight / Niche Browsers
- [ ] Midori
- [ ] Falkon (Linux/Windows)
- [ ] GNOME Web (Epiphany) (Linux Only)
- [ ] Otter Browser
- [ ] Qutebrowser
- [ ] Pale Moon
- [ ] Waterfox
- [ ] Basilisk
## Developer-Oriented / Special Purpose Browsers
- [ ] Blisk (Windows/macOS)
- [ ] Min
- [ ] Beaker Browser
- [ ] LibreWolf
## CLI (Command Line Interface) Browsers
- [ ] w3m (Linux/macOS)
- [ ] lynx
- [ ] links
- [ ] elinks
## Emerging / Trending Browsers
- [ ] Arc Browser (macOS only, Windows in beta)
- [ ] Orion Browser (macOS only)
- [ ] SigmaOS (macOS only)
- [ ] Sidekick

# Leaks
- [ ] 上記のテストをメモリやファイルディスクリプタのリークを調べながら実行する

---

Bonus Part

# Cookie and Sessions
- [ ] 

# Multiple CGI
- [ ] 

---

# Crazy Test
- [ ] 


