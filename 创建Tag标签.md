## tag标签操作

```
git tag　　//查看tag
git tag -a v1.4 -m 'my version 1.4' // 当前版本中,创建一个有注解的标签
```

```
git tag tagName c347a3b3ad　　　　//在某个commit 上打tagName,一般tagName为版本号

git push origin test_tag　　　　 //本地tag推送到线上

git tag -d tagName　　　　　　　　//本地删除tagName
git push origin :refs/tags/tagName　　　　//本地tag删除了，再执行该句，删除线上tag
```