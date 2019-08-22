## 查看gitlog

### 1） [-n]查看指定数目的commit log数,8条log
```
$ git log -8
```

### 2) [--oneline] 一行显示commit log,共显示9行
```
git log --oneline -9
```

### 3) [--stat] 带上简单的修改`文件列表`及`内容增减`的统计
```
git log --stat
```

### 4) [-p] 输出该次提交具体的代码修改内容，输出的格式类似`git diff f94d8c2ab`
```
git log -p -3
```

### 5) [--after 和 --before] 限定log时间输出
```
git log --after '12-01-05'
```

