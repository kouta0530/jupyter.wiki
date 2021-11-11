## SUMとの比較

## SUMの処理例

表　メソッドの比較
| methods | params |
|---|---|
| np.sum | 合計する配列,axis ​| 
| sum | 合計する配列,合計するまでの番地　|

```
np.sum(sum(range(5),-1))
sum(range(5),-1)

9
10 
```

npでの引数-1はaxisの指定が多い

## 処理時間について
npで行ったほうが基本速い(計測時間は後日まとめる)