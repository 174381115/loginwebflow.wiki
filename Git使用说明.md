
1. 本地仓库与远程仓库关联
git remote add origin git@github.com:michaelliao/learngit.git
远程仓库的名称为origin, 这是Git默认的叫法，也可以改成别的。
2. 把本地库的所有内容推送到远程库
git push -u origin master
由于远程库是空的，我们第一次推送master分支时，加上了-u参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。
3. 本地作业后提交
git push origin master
4. 从远程拉取分支
git pull origin master




参考文献：
【1】 http://www.cnblogs.com/syp172654682/p/7689328.html
【2】 https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000