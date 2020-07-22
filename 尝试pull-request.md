## 什么是pull request？
*它是自己修改源代码之后，请求对方仓库采纳该修改时采取的一种行为。
## pull request 流程
* 我修复了一个Bug,若是被开发仓库方采纳，那么今后我们就不会遇到这个bug了。所以我们要第一时间pull request
## 现在就让我们开始吧！
 1 fork  https://github.com/ituring/first-pr
 得到https://github.com/DOLO520/first-pr.git

 2 clone 到本地仓库git clone https://github.com/DOLO520/first-pr.git
  cd first-pr
在仓库中修改源码进行push

 3 branch

为什么要在特定分支进行作业呢？ 因为一般来说都是发送特性分支的，这样PR就会有更明确的特性啦！让对方能够了解我们的意图，有助于代码审查。

确认分支 git branch -a 位于gh-pages分支

创建特性分支

我们创建work分支，用来发送pr

git checkout -b work gh-pages

确认是否切换到了work分支下 git branch -a

查看文件列表ls，我们可以看到index.html文件:

$ ls
images/  index.html  javascripts/  params.json  README.md  stylesheets/

4 添加代码
用vim index.html进入编辑文件，以HTML形式添加感想

如下：

<section class="wrap">

<p class="impression"> 2020/07/22 这本书很有实践性，一边读一边实践，最开心的事，我发现了github功能的强大，是对我帮助很大的一本书。(@DOLO520)</p>

5 提交修改

git diff

git add index.html

git commit -m "Add my impressi"

6 创建远程分支

要从github发生PR，github端必须有一个包含了修改后代码的分支，所以要创建本地work分支的相应的远程分支。

创建分支

git push origin work

查看

git branch -a

## 发送pull request
登录github 并切换至work分支，比较差别，确认无误，点击create pull request .  然后send pull request .管理者就会接到通知啦！





