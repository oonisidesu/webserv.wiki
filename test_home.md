使い方

ある程度完成したら、このテストケースをもとにテストし、問題点をissueとして立てる。
これらのテストケースにチェックを入れるのは最終確認の時とし、それまではこれをコピーして使う

---

Mandatory Part
# Preliminary Test
- [ ] エラーや警告なしにコンパイルすることができる

# Makefile
- [ ] [test_Makefile](https://github.com/oonisidesu/webserv/wiki/test_Makefile)

# Basic Test
- [ ] 適切な設定ファイルを用いて`./webserv configuration_file`と実行すると、webservが起動する
- [ ] 引数なしで実行すると、デフォルトのパスを用いてwebservが起動する

# Config File
## Parse Test
- [ ] [test_Config_Parse](https://github.com/oonisidesu/webserv/wiki/test_Config_Parse)

## Behavior Test
- [ ] 

# Request Test
## Parse Test
- [ ] [test_request_requestline](https://github.com/oonisidesu/webserv/wiki/test_request_requestline)

# Methods Test
## GET Test
- [ ] 

## POST Test
- [ ] 

## DELETE Test
- [ ] 

# CGI Test
## Response Parse
- [ ] Document Response (Statusヘッダなし)
- [ ] Document Response (Status: 200)
- [ ] Document Response (Status: 200以外)
- [ ] Document Response (bodyが空)
- [ ] Local Redirect
- [ ] Client Redirect (bodyなし, Statusなし)
- [ ] Client Redirect (Statusあり、Content-Typeあり、bodyなし)
- [ ] Client Redirect (bodyなし、Status 302)
- [ ] Client Redirect (bodyなし、Status 302以外)
- [ ] Client Redirect (bodyあり、Status 302)
- [ ] Client Redirect (bodyあり、Status 302以外)
- [ ] Response Error (レスポンスが空)
- [ ] Response Error (LocationがNULL)
- [ ] Response Error (Locationが相対パスなど)
- [ ] Response Error (Location重複)
- [ ] Response Error (Content-Type重複)
- [ ] Response Error (Status重複)
- [ ] Response Error (ヘッダなし + bodyあり)
- [ ] Response Error (Statusヘッダ + Content-Typeなし + bodyあり)
- [ ] Response Error (Document Response + 空行なし)
- [ ] Response Error (Local Redirect + Statusヘッダ)
- [ ] Response Error (Local Redirect + Content-Typeヘッダ)
- [ ] Response Error (Local Redirect + body)
- [ ] Response Error (Client Redirect + body + Content-Typeなし)
- [ ] Response Error (Client Redirect + body + Statusなし)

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
- [ ] Tor Browser (cannot connect to localhost by default)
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


