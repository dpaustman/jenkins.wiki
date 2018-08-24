Welcome to the jenkins wiki!
第一步：clone DBaaS组织下的shardview仓库到本地

第二步：用git remote –v查看shardview仓库关联的远端库地址；并通过git remote set-url origin xxx命令，修改关联的远端库地址。再次用remote –v 查看，发现已经切换到新的远端仓库地址。

第三步：通过git pull origin master命令，把远端库的代码更新到本地，但是，发现有个错误，拒绝合并不相关的历史记录。

此时我们就需要用到参数，git pull origin master --allow-unrelated-histories 来下载远端库的历史记录到本地。

Pull远端库到本地如果遇到跟本地代码冲突，通过git status命令查看冲突的文件

解决冲突后，提交代码。

第四步：将本地代码push到远端库。git push origin master
第五步：在isource上DBaaS组织下dds_test仓库上，可以查看到shardview整个仓库包括历史记录已经成功搬迁