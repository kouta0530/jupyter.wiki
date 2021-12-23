##  Scikit-learnによる弱学習器学習(決定木)

### 弱学習器とは
単純な(弱い)学習器，分類にも回帰にも使う
* 決定木  
→質問によってデータを分類  
分類する要素のバラツキが最も小さくなるように質問を設定(特徴量を設定)  

    Scikit-learnでは  
　　`from sklearn.tree import DecisionTreeClassifier`  
　　`DecisionTreeClassifier().fit(X, y)`
 
    [https://qiita.com/3000manJPY/items/ef7495960f472ec14377](https://qiita.com/3000manJPY/items/ef7495960f472ec14377)
* 決定株  
→学習データのうち1次元だけを使って閾値以上か以下か分類  
[https://hades-netherworld-service.hatenablog.com/entry/archives/164](https://hades-netherworld-service.hatenablog.com/entry/archives/164)  

一般的には決定木を使う  

## 精度向上方法
→**アンサンブル学習**  
弱学習器を組み合わせて学習を行う

* バギング  
→並列的に弱学習器を使う  
 それぞれの結果を集約  
 分類であれば多数決，回帰であれば平均値をとる

    弱学習器に決定木を使う  
    →**ランダムフォレスト**

    Scikit-learnでは  
    1(分類).`from sklearn.tree import DecisionTreeClassifier`  
      `from sklearn.ensemble import BaggingClassifier`  
      `tree = DecisionTreeClassifier()`  
      `bag = BaggingClassifier(tree, n_estimators=<xx>, max_samples=<xx>)`  
    
    2(分類).`from sklearn.ensemble import RandomForestClassifier`  
      `model = RandomForestClassifier(n_estimators=<xx>)`  

    3(回帰).`from sklearn.ensemble import RandomForestRegressor`  
      `forest = RandomForestRegressor(<xx>)`  

* ブースティング  
→直列的に弱学習器を使う  
 前の弱学習器でうまく推定できなかった部分を推定するために重みを付ける

    弱学習器に決定木を使う  
    →**勾配ブースティング決定木**  
    勾配降下法+ブースティング+決定木
    
    勾配降下法   
    →目的関数を最小化するための手法  
    →別途調べる  

    Scikit-learnでは  
    ・XGBoost  
    `import xgboost as xgb`  
    #データをDMatrix型にしなければいけない  
    `dm_train = xgb.DMatrix(X_train, label=y_train)`  
    `model = xgb.train(param, dm_train)`  
    [https://qiita.com/predora005/items/19aebcf3aa05946c7cf4](https://qiita.com/predora005/items/19aebcf3aa05946c7cf4)  

    ・LightGBM  
    `import lightgbm as lgb`  
    #データをlbg.Datasetで変換  
    `train_set = lgb.Dataset(X_train, y_train)`
    `valid_set = lgb.Dataset(X_valid, y_valid)`
    `model = lgb.train(param, train_set, valid_sets=[train_set, valid_set], num_boost_round=<xx>)`  
    [https://watlab-blog.com/2020/04/12/light-gbm/](https://watlab-blog.com/2020/04/12/light-gbm/)  
    [https://htomblog.com/python-lightgbm](https://htomblog.com/python-lightgbm)  

    ・AdaBoost  
    `from sklearn.ensemble import AdaBoostClassifier`(分類)  
    `abc = AdaBoostClassifier(n_estimators=<xx>, learning_rate=1)`  
    `model = abc.fit(X_train, y_train)`  

    `from sklearn.ensemble import AdaBoostRegressor`(回帰)  
    `abc = AdaBoostRegressor(n_estimators=50, learning_rate=1)`  
    `model = abc.fit(X_train, y_train)`  
    [https://aizine.ai/adaboost-0402/](https://aizine.ai/adaboost-0402/)  


* スタッキング  
→いろんなモデルでクロスバリデーションを行う  
それぞれの予測値を新しい特徴量にする  
新しい特徴量を作るので結果の分析が困難     
    
    実装  
    [https://rightcode.co.jp/blog/information-technology/kaggler-stacking-prediction-accuracy](https://rightcode.co.jp/blog/information-technology/kaggler-stacking-prediction-accuracy)  
    [https://dse-souken.com/2021/03/21/lec/](https://dse-souken.com/2021/03/21/lec/)  

## 参考文献  
[https://spjai.com/regression-tree/](https://spjai.com/regression-tree/)  
[https://toukei-lab.com/ensemble](https://toukei-lab.com/ensemble)  

