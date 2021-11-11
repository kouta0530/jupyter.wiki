## numpyでエラーが起きる

```
np.ones(1) / 0 
```
0で割ったり、その他操作でエラーやワーニングが起きる

## 対策
* 1 errstatを使う
```
defaults = np.seterr(all='ignore')
Z = np.ones(1) / 0
```
すべてのエラーを無視する場合はallで指定することでエラーを無視することができる

* 2 一部だけエラーを無視したい

```
with np.errstate(divide='ignore'):
    Z = np.ones(1) / 0
```
errstateとwithを使うことで、with内のエラーに対して無視することができる


** 参考文献
* [numpy.errstateで対数をとった時のwarningを無視する](https://www.wizard-notes.com/entry/python/numpy-errstate-log)
* [【numpy】0除算のwarningを回避する](https://qiita.com/isuya/items/8a7297cf6e034d1e8fec)
