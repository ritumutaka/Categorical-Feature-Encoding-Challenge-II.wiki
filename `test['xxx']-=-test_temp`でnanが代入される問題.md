```python
test['xxx'] = test_temp
```

# 原因
indexが以下のような場合  
* train : 1~599,999  
* test : 600,000~1,000,000  

一度他のcsvなどに書き出し、pd.read_csv()で読み込むとindexが0から振り直されるため起きる
