## import 
```
>>> from sklearn import svm
>>> clf = svm.SVC(gamma=0.001, C=100.)
```

## オプション

```
minβ12∥β∥2+C∑i=1Nξi
```

* RBFカーネルパラメーター
```
K(x,x′)=exp(−γ∥x−x′∥2)
```

* gamma： RBFカーネルのパラメータ
* C: コストパラメータ（誤分類の許容をしめす。小さいほど誤分類を許容する）

## 多値分類

OneVsRestClassifierで行う

```
>>> classif = OneVsRestClassifier(estimator=SVC(random_state=0))
>>> classif.fit(X, y).predict(X)
```

* estimator： fitとpredictがあるオブジェクトを突っ込むらしい
他のアルゴリズムの多値分類もこれでやる感じ？


## 参考文献
* [sklearn.svm.SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html)
* [sklearn.multiclass.OneVsRestClassifier](https://scikitlearn.org/stable/modules/generated/sklearn.multiclass.OneVsRestClassifier.html#sklearn.multiclass.OneVsRestClassifier)
* [sklearnを使ったSVMではlinearとrbfという2つのカーネルを使える](https://cocolofun.co.jp/sklearn-svm-linear-rbf/)　　
* [scikit-learnによる多クラスSVM](https://qiita.com/sotetsuk/items/3a5718bb1f945a383ceb)