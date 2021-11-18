## iterable
range、リスト、タプル、集合、辞書、文字列など  
基本的にはforで取り出せるもの


### yieldを使ったiterable関数
* ジェネレーター関数と呼ぶ  
* ジェネレーター関数は呼び出しを行うとイテレーターオブジェクトとなる

### どんな時に使うの？
* 予め繰り返すたいを計算しておけない
* 入力値が大きすぎる
例
１Gのような巨大なテキストファイル読み込みデータを渡す関数  
yieldで一行づつ読み込むことで、メモリ消費を抑える

<img src="http://ailaby.com/wp-content/uploads/2016/06/yield_mem.png">  



## numpy.fromiter
* 引数

|name|list|description|
|---|---|---|
|iter|iterable object|Arrayに変換するオブジェクト|
|dtype|data-type|変換後の値の型|
|count|int|iterableから読み取る値の個数。通常は-1（すべて）|



## 参考文献
* [イテラブル, iterable ってなに？](https://python.ms/iterable/#_1-%E5%85%B7%E4%BD%93%E7%9A%84%E3%81%AB%E8%A8%80%E3%81%88%E3%81%AF%E3%82%99)  
* [python の yield。サクッと理解するには return と比較](http://ailaby.com/yield/)  
* [Pythonのイテレータとジェネレータ](https://qiita.com/tomotaka_ito/items/35f3eb108f587022fa09)  
* [numpy.fromiter](https://numpy.org/doc/stable/reference/generated/numpy.fromiter.html)


