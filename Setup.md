## Mac
[Homebrew](https://brew.sh/index_ja)をインストールする。

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

* [Elixir](https://elixir-lang.org/)
* [MySQL](https://www.mysql.com/jp/)
* [Redis](https://redis.io/)
* [Node.js](https://nodejs.org/ja/)

をインストールする。

```sh
brew update
brew install elixir mysql@5.7 redis node libyaml
```

MySQLとRedisを起動する。

```sh
brew services start mysql
brew services start redis
```

リポジトリをcloneする。

```sh
git clone https://github.com/ne-sachirou/rtg.git
cd rtg
mix rtg.setup
```

Testを実行してみる。

```sh
mix cotton.lint
mix coveralls
```

サーバーを起動してみる。

```sh
iex -S mix phx.server
```

Webブラウザを2つ起動する。

```sh
'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' --profile-directory='/tmp/rtg/Chrome/1' &
'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' --profile-directory='/tmp/rtg/Chrome/2' &
```

両方のWebブラウザで http://localhost:4000/ にアクセスする。デモが表示される。

サーバーを終了する。Ctrl-Cで落し、

```sh
pkill -f parcel
```