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
- [ ] [test_config_parse](https://github.com/oonisidesu/webserv/wiki/test_config_parse)

## Behavior Test
- [ ] 

# Request Test
## Parse Test
- [ ] [test_request_requestline](https://github.com/oonisidesu/webserv/wiki/test_request_requestline)

# Methods Test
## GET Test
- [ ] 通常ファイルの取得テスト
- [ ] 存在しないファイルの取得テスト
- [ ] ディレクトリのインデックスファイル取得テスト
- [ ] ディレクトリの自動インデックス表示テスト
- [ ] 権限なしファイルの取得テスト
- [ ] 空ディレクトリの自動インデックス表示テスト
- [ ] 空ディレクトリのインデックスファイル取得テスト
- [ ] 権限なしディレクトリの取得テスト

## HEAD Test
- [ ] 通常ファイルのヘッダー取得テスト（最終更新時刻を含む）
- [ ] 存在しないファイルのヘッダー取得テスト
- [ ] ディレクトリのインデックスファイルヘッダー取得テスト（最終更新時刻を含む）
- [ ] ディレクトリの自動インデックスヘッダー取得テスト
- [ ] 権限なしファイルのヘッダー取得テスト
- [ ] 空ディレクトリのヘッダー取得テスト
- [ ] 空ディレクトリのインデックスファイルヘッダー取得テスト
- [ ] 権限なしディレクトリのヘッダー取得テスト

## POST Test
- [ ] シンプルなPOSTリクエストテスト
- [ ] 通常のPOSTリクエストテスト
- [ ] URLエンコードフォームデータ投稿テスト（成功ケース）
- [ ] URLエンコードフォームデータ投稿テスト（成功ケース2）
- [ ] URLエンコードフォームデータ投稿テスト（失敗ケース）
- [ ] マルチパートフォームデータ投稿テスト（成功ケース）
- [ ] マルチパートフォームデータ投稿テスト（成功ケース2）
- [ ] マルチパートフォームデータ投稿テスト（失敗ケース）
- [ ] 画像アップロードテスト（PNGファイル）
- [ ] マルチパートフォームデータによる画像アップロードテスト
- [ ] 権限なしディレクトリへの投稿エラーテスト

## DELETE Test
- [ ] 通常ファイルの削除テスト
- [ ] 存在しないファイルの削除テスト
- [ ] 権限なしファイルの削除テスト
- [ ] ディレクトリの削除テスト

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


