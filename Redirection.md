- `echo abc >def ghi` で `abc ghi` が出力される
- `<abc` でabcの内容が出力される
- もちろん、`<abc > def` でabcの内容がdefに出力される

```
$ ABC="ABC DEG"; ./a.out $ABC "$ABC"
[0]: ./a.out
[1]: ABC DEG
[2]: ABC DEG
```