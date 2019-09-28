## tag标签操作

#### 查看/创建标签
```
git tag　　//所有tag 列表
git tag -l 'v1.*' //通配查看列表
git tag -a v1.4 -m 'my version 1.4' // 当前版本中,创建一个有注解的标签

git show v1.4 //查看指定tag
```

#### 提交tag（默认git push是不会提交tag的）
```
git tag tagName c347a3b3ad　　　　//在某个commit 上打tagName,一般tagName为版本号

git push origin tagName　　　　 //本地tag推送到线上
git push origin --tags          //本地所有tags推上去
```

#### 删除远程标签
```
git tag -d tagName　　　　　　　　//本地删除tagName
git push origin :refs/tags/tagName　　　　//本地tag删除了，再执行该句，删除线上tag
```