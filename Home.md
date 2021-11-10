# 変数の初期化
## 配列型
```
array a = {};
```
## 辞書型
```
dict d = ${};
```
# 変数の初期化(初期値あり)
## 配列型
```
array a = {"hoge", "fuga", "piyo"};
```
## 辞書型
```
dict d = ${
  $("hoge", "piyo"),
  $("foo", "bar")
};
```
# 要素の追加
## 配列型
```
array a = {"hoge", "fuga"};
a += "piyo";
```
## 辞書型
```
dict d = ${
  $("hoge", "piyo")
};
d += $("foo", "bar");
```
# 要素の削除
## 配列型
```
array a = {"hoge", "fuga", "piyo"};
a[1] = nil;
```
## 辞書型
```
dict d = ${
  $("hoge", "piyo"),
  $("foo", "bar")
};
d["hoge"] = nil;
```
