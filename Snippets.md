# code for loading 20-newsgroups dataset

```python
def read_content(fpath):
    with open(fpath, 'r', encoding='latin-1') as f:
        out = f.read()
    return out

data = []
for cls in classes:
    for file in (root/cls).glob('*'):
        data.append((cls, read_content(file)))

df = pd.DataFrame(data, columns=['class','content'])
trn_df, val_df = train_test_split(df)
```