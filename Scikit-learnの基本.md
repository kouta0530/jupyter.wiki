## Scikit-learnの基本的な使い方
1. モデルを選択  

#線形回帰  
`from sklearn.linear_model import LinearRegression`  
#k近傍法  
`from sklearn.neighbors import KNeighborsClassifier`  
#ガウシアンナイーブベイズ  
`from sklearn.naive_bayes import GaussianNB`  

2. ハイパーパラメータを選択  
→モデルによって違う（切片を近似するか？基底関数のパラメータは何か？など）  

3. 目的関数と説明関数に分ける 
→基本的にScikit-learnでは(<データの個数>,<次元数>)のデータにする  
`x[:, np.newaxis]`  

4. 前処理  
→正規化、標準化など

5. モデルをデータに適合する  
`model.fit(x, y)`

6. 未知のデータを予測  
`model.pradict(<未知のデータ>)`  

## 学習データ、テストデータの分割手法  
過学習を避けるために行う  
・ホールドアウト法  
→→テストデータ、学習データを完全に分離して学習を行う  
`from sklearn.model_selection import train_test_split`  
`X1, X2, y1, y2 = train_test_split(X, y, random_state=0, train_size=0.5)`

・交差検証  
→データセットを分割してテストデータを変えて検証を行う  
`from sklearn.model_selection import cross_val_score`  
`cross_val_score(model, X, y, cv=5)`  

・leave-one-out法  
→データセットから1データだけ取ってきて残りを学習データとして学習する  
データセットのデータの個数だけ試して誤差が一番小さいものを選択する  
`from sklearn.model_selection import LeaveOneOut`  
`cross_val_score(model, X, y, cv=LeaveOneOut())`  
