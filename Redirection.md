- `echo abc >def ghi` で `abc ghi` が出力される
- ~~`<abc` でabcの内容が出力される~~ -> zshだけだった
- ~~もちろん、`<abc > def` でabcの内容がdefに出力される~~ -> 同上
- `echo abc > a > b > c`で、aとbは空、cは`abcdef`
- ちなみに、`echo abc > a > b > c`でいずれか一つでも開けなかったら、その時点でエラーとして子プロセスexit
- `echo abc > a| cat`では、aに`abc`が記録され、catには何も書き込まれない。
- `echo abc|cat<<EOF`ではheredoc側が出力される

```
$ ABC="ABC DEG"; ./a.out $ABC "$ABC"
[0]: ./a.out
[1]: ABC DEG
[2]: ABC DEG
```