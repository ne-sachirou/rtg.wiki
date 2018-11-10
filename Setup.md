# Mac
`Homebrew`のインストール

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

`Elixir`、`MySQL`、`Node.js`のインストール

```sh
brew update
brew install elixir mysql redis node
brew services start mysql
brew services start redis
```