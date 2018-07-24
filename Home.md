1. 克隆代码(下载) `$ git clone *.git`
2. 丢失当前修改，获取远程代码到本地，并合并
```
$ git fetch //获取远程库代码到本地（此时，本地hard指向 本地代码修改前的，且未与远程代码origin/master合并前；而本地的远程库"origin/master"的版本已同步到远程，随时可切换了）
$ git reset --hard //将hard 指向远程最新的代码库（如有代码修改，将被丢失，新增的文件会保留，此时本地代码还不是最新的）
$ git merge //合并代码
```
或则
```
$ git reset --hard
$ git pull
```
3. 进入某个分支 `$ git checkout tag_name` ，并把hard指向该分支(返回主分支`$ git checkout master`)
4. 查看分支 `$git branch` 查看所有分支 `git branch --all`
5. 良好的git 开发习惯:
* step.1 创建分支 `$ git branch branch_name`
* step.2 开始开发代码
* step.3 合并到主分支
```
$ git add file_name //增加到缓存区
$ git commit -m 'some msg'  //提交代码
$ git checkout master //切换分支
$ git merage //合并当前
$ git branch -d branch_name  //删除分支
$ git branch //再次查看一下分支
```