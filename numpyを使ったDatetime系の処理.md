## numpyを使ってDetetimeを作成する

例
```
today = np.datetime64("2021-11-11")
today = np.datetime64(1,"Y")
```

表 datetime64について
| 引数 | 型 | 内容 |
|---|---|---|
| 年またはインデックス(1,2...) | string(int)| datetimeを作成する or unixtimeに対応する日付型を取り出す |
| DUnit|'Y' or 'M' or 'W' or 'D'| DUnitに対応するDatetime型を出力する |
| dtype | type | dtype64[ns] nsに対応した型で定義ができる(おそらくDとかY) |



## 複数の日付を取得したい
例

```
np.arange('2020-01','2020-02',dtype="dtype64[D]")
```
np.arangeを使うことで、日付の配列も順々に取得することができる

## 参考文献
* [日付と時間](https://runebook.dev/ja/docs/numpy/reference/arrays.datetime)
* [Datetimes and Timedeltas¶](https://numpy.org/doc/stable/reference/arrays.datetime.html)
* [pandas.DataFrame, Seriesを時系列データとして処理](https://note.nkmk.me/python-pandas-time-series-datetimeindex/)
