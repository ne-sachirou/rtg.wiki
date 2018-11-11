# Mac
Homebrewをインストールする。

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Elixir、MySQL、Node.jsをインストールする。

```sh
brew update
brew install elixir mysql redis node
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

アクセスする。真っ白なページが表示される。

```sh
open http://localhost:4000/
```