## axes-levelでの図示

<img src="https://seaborn.pydata.org/_images/function_overview_8_0.png">

上記の３種類の可視化が可能  
|プロット名|特徴|図|
|---|---|---|
|relplot|散布図や線などを引くプロット|<img src="https://seaborn.pydata.org/_images/function_overview_19_0.png">|  
|displot|分布を描画するプロット|<img src="https://seaborn.pydata.org/_images/function_overview_10_0.png">|
|caplot|ラベルと特徴量の軸で関係性を示すプロット|<img src="https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.ap-northeast-1.amazonaws.com%2F0%2F395230%2F1ef04af7-2099-bee5-d6f9-80a21fc5c8c4.png?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&w=1400&fit=max&s=3005439055efd0f1209e761629469eaa">|

## メソッド
```
sns.displot(data=penguins, x="flipper_length_mm", hue="species", multiple="stack", kind="kde")
```
|引数名|説明|
|---|---|
|data| seaborn,pandas等で読み込んだデータセットを定義|  
|x| x軸に組み込む特徴量を定義  |
|y| y軸に組み込む特徴量を定義  |
|kind| 使用するプロットの種類を定義(ex. displotなら,hist,kde,ecdf,rugのいずれか)  |

**kdeを直接呼び出すことも可能**
```
sns.kdeplot(data=penguins, x="flipper_length_mm", hue="species", multiple="stack")
```

## matplotlibとの連携
```
f, axs = plt.subplots(1, 2, figsize=(8, 4), gridspec_kw=dict(width_ratios=[4, 3]))
sns.scatterplot(data=penguins, x="flipper_length_mm", y="bill_length_mm", hue="species", ax=axs[0])
```
pyplotで作成したプロットの中にseabornで生成したサブプロットの挿入も可能

## 参考文献
* [Overview of seaborn plotting functions](https://seaborn.pydata.org/tutorial/function_overview.html)
* [seabornのcatplotを使いこなして可視化力を高める【Kagglerになる#2】](https://qiita.com/g-k/items/2c5891a27d399645b9aa)

