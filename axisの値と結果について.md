## axisって？
numpy行列やベクトルでいう座標のようなもの

## 2次元だと  
axis = 0は行、axis=1は列で指定する 
<img src="https://deepage.net/img/numpy/axis/numpy-shape-2d.jpg">

* axisの指定と結果の比較
```
import numpy as np

x = np.array([[1, 2, 3], [4 ,5 ,6]])
print(x.shape)
print('x:')
print(x)
print('axis = 0:')
print(np.max(x, axis=0))
print('axis = 1:')
print(np.max(x, axis=1))
print('axis = -1:')
print(np.max(x, axis=-1))

//結果
(2, 3)
x:
[[1 2 3]
 [4 5 6]]
axis = 0:
[4 5 6]
axis = 1:
[3 6]
axis = -1:
[3 6]
```

## 3次元だと?
axis=0 が奥行きとなり、1，2がそれぞれ行、列の指定になる  
次元が追加されると追加された軸がstackされる感じ

<img src="https://rightcode.co.jp/wp-content/uploads/2020/01/numpy-axis_02.jpg">

### 存在しないaxisを入れると
ベクトルだと、axis=0が列になり、行は存在しない.  
この状態でaxis=1を指定してもエラーになる。


## axis = -1
最後の軸を示す。  
例えば、２次元ならaxis = -1 は 1の時と同義である。　

## 参考文献
[NumPyの軸(axis)と次元数(ndim)とは何を意味するのか](https://deepage.net/features/numpy-axis.html)  
[Numpyにおける軸の概念](https://rightcode.co.jp/blog/information-technology/numpy-axis-concept-2d-array-3d-array-transpose#3)  
[NumPy♪axis指定を易しく図解（axis = -1とは）](https://snowtree-injune.com/2020/04/29/axis-z005/)  
[NumpyとPandasとaxisと](https://ts0818.hatenablog.com/entry/2021/01/24/122657)