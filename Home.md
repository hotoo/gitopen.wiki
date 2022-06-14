https://github.com/paulirish/git-open


## Find base/parent branch name

- [Is there a way to find the parent branch(from which branch HEAD is detached) for detached Head ? - How to use Git and GitHub - GitHub Support Community](https://github.community/t/is-there-a-way-to-find-the-parent-branch-from-which-branch-head-is-detached-for-detached-head/825)
- [How to find the nearest parent of a Git branch? - Stack Overflow](https://stackoverflow.com/questions/3161204/how-to-find-the-nearest-parent-of-a-git-branch)
- [Find the nearest parent branch of the current git branch](https://gist.github.com/joechrysler/6073741)
- https://git-scm.com/docs/git-merge-base

## git show-branch

- [git show-branch (Git) - Git 中文开发手册 - 开发者手册 - 云+社区 - 腾讯云](https://cloud.tencent.com/developer/section/1138733)
- [git show-branch 详解_薛瑄的博客-CSDN博客](https://blog.csdn.net/xx326664162/article/details/49126557)
- [一种自动识别并创建 MR/PR 解决思路 · 语雀](https://yuque.antfin-inc.com/wealth-h5/billion/bz46n3)
  - https://github.com/nightink/gitflow-kit/blob/master/lib/index.js

## commands

```
git show-branch    | grep '*' | grep -v "$(git rev-parse --abbrev-ref HEAD)" | head -n1 | sed 's/.*\[\(.*\)\].*/\1/' | sed 's/[\^~].*//'

git reflog show <branch name>

git log --graph --all --decorate=short

git branch --contains={HASH} --all
```