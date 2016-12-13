
## Git 常用总结

- git bisect
- git blame
- git reflog
- git format-patch

### branch

- 查看远程分支 `git branch -a`
- 查看本地分支 `git branch`
- 创建分支 `git branch new_branch_name`
- 切换分支 `git ckeckout new_branch_name`
- 删除本地分支 `git branch -d new_branch_name`
- 删除远程分支 `git push origin :branch_to_delete_name`
- remote上的一个分支被其他人删除后，需要更新本地的分支列表 `git remote prune`


### tag
- 创建标签 `git tag v1.0`
- 含附注的标签 `git tag -a v1.4 -m 'my version 1.4'`
- 推送远程 `git push origin v1.0`
- 本地删除 `git tag -d v1.0`
- 远程删除 `git push origin --delete tag v1.0`

### commit

- 修改最近的一次提交注释：`git commit --amend`

### ignore 文件

- config.ini文件在版本库里，此时修改ignore文件，试图不继续跟踪，无效。必须同时使用`git rm config.ini`从版本库移除，这样下次修改就会被忽略


### 上游仓库

- 添加上游仓库 `git remote add upstream https://github.com/humingx/club-doc.git`
- 同步fork仓库 `git fetch upstream`

##　推荐文章

- [全面的资料整理](https://github.com/xirong/my-git)
- [Git工作流教程](https://github.com/xirong/my-git/blob/master/git-workflow-tutorial.md)