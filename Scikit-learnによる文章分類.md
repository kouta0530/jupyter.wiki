## 文書分類の流れ
1. 単語ごとに出現数を見る  
`from sklearn.feature_extraction.text import CountVectorizer`  
`vec = CountVectorizer()`  
`X = vec.fit_transform(sample)`

2. tf-idfを計算
#### TF-IDFとは  
文章に出てくる単語とその頻度から、ある文章にとって重要な単語は何か数値化する  
  
tf-idf=tf*idf  
tf=単語数/単語の出現回数  
idf=log(全単語数/ある単語を含む文章数)  
  
使い方  
コサイン類似度(文章の類似度を表す)に使う  
A・B=|A||B|cosθ cosθがコサイン類似度  
A,B,|A|,|B|にTF-IDFを使うと類似度がより正確に求められる  

`from sklearn.feature_extraction.text import TfidfVectorizer`  
`vec = TfidfVectorizer()`  
`X = vec.fit_transform(sample)`  
`pd.DataFrame(X.toarray(), columns=vec.get_feature_names())`

3. 評価  
正解率を見るか、混同行列を計算してヒートマップを表示

## 参考文献
https://qiita.com/AwaJ/items/5937665d5a4152cc24cf  
https://qiita.com/nmbakfm/items/6bb91b89571dd68fcea6
