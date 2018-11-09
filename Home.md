# Setup
#### Mac
- `Homebrew`のインストール
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
- `Elixir`、`MySQL`、`Node.js`のインストール
```
brew update
brew install elixir mysql node
```

#### Windows
- https://repo.hex.pm/elixir-websetup.exe
- https://nodejs.org/ja/download/
- https://www.apachefriends.org/jp/download.html
  - xamppはmysqlだけしか使いません

# Hello, World!
```
$ iex
Erlang/OTP 21 [erts-10.1.1] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe] [dtrace]

Interactive Elixir (1.7.4) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> IO.inspect "Hello, World!"
"Hello, World!"
"Hello, World!"
iex(2)>
```

```
$ mix new sample
* creating README.md
* creating .formatter.exs
* creating .gitignore
* creating mix.exs
* creating config
* creating config/config.exs
* creating lib
* creating lib/sample.ex
* creating test
* creating test/test_helper.exs
* creating test/sample_test.exs

Your Mix project was created successfully.
You can use "mix" to compile it, test it, and more:

    cd sample
    mix test

Run "mix help" for more commands.
$ cd sample
$ mix test
Compiling 1 file (.ex)
Generated sample app
..

Finished in 0.05 seconds
1 doctest, 1 test, 0 failures

Randomized with seed 565834
$ iex -S mix
Erlang/OTP 21 [erts-10.1.1] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe] [dtrace]

Compiling 1 file (.ex)
Generated sample app
Interactive Elixir (1.7.4) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Sample.hello
:world
iex(2)>
```