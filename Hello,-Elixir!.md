[公式document](https://hexdocs.pm/elixir/Kernel.html)を開いておき、いつでも見る。

REPLを起動する。

```console
$ iex
Erlang/OTP 21 [erts-10.1.1] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe] [dtrace]

Interactive Elixir (1.7.4) - press Ctrl+C to exit (type h() ENTER for help)
iex> "Hello, World!"
"Hello, World!"
iex> 42 + 3 * 5
57
iex> Enum.map([1, 2, 3], &(&1 + 1))
[2, 3, 4]
iex> %{x: 42}.x  
42
iex> [x: 42][:x]  
42
```

[Introduction](https://elixir-lang.org/getting-started/introduction.html)でしばらく遊んでみてください。

Phoenixのsampleアプリを作って見るのもよいでしょう。

* [Installation](https://hexdocs.pm/phoenix/installation.html)
* [Up and Running](https://hexdocs.pm/phoenix/up_and_running.html)