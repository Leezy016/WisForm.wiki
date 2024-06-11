# GitHub
科学冲浪  创建账号  添加SSH  新建仓库  push_pull 加入协作  
## GitHub Wiki
[WisForm Wiki](https://github.com/Leezy016/WisForm/wiki)  
[关于 wikis - GitHub 文档](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/about-wikis)  
[GitHub Wiki 页面的添加和设置](https://juejin.cn/post/6844903529711140871)  

# Obsidian  
便于Markdown文档编辑  
[Markdown 官方教程](https://markdown.com.cn/)  
[Obsidian - Sharpen your thinking](https://obsidian.md/)  
[obsidian-community/obsidian-hub: Resource hub for Obsidian resources. (github.com)](https://github.com/obsidian-community/obsidian-hub)  
[obsidian-show-whitespace](https://github.com/ebullient/obsidian-show-whitespace-cm6)  

# Linux
[Shell 教程 | 菜鸟教程](https://www.runoob.com/linux/linux-shell.html)  
## WSL
[适用于 Linux 的 Windows 子系统文档 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/wsl/)  
## VMware Ubuntu 共享文件夹
[VMware - Delivering a Digital Foundation For Businesses](https://www.vmware.com/)  
[Ubuntu设置共享文件夹之后hgfs下是空的，不显示共享文件](https://blog.csdn.net/m0_72813904/article/details/128228191)  
```bash
sudo umount /mnt/hgfs
cat /etc/passwd    
# usrName:x:1000:1000:machineName,,,:/home/usrName:/bin/bash
# 下面步骤需要在mnt外完成
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o nonempty -o allow_other -o uid=1000 -o gid=1000 -o umask=024
cd /mnt/hgfs/shareFileName

```



# VSCode  
## 集成终端  
[Visual Studio Code 中的集成终端](https://code.visualstudio.com/docs/terminal/basics)  

## 代码比对  
```bash
code --diff file1 file2
```

## Markdown插件
[Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)  
keyboard shortcuts, table of contents, auto preview and more  
Version: 3.6.2  

## Linux Powershell VSCode Github  
[ssh - vscode 远程连接本地虚拟机 Linux 服务器](https://blog.csdn.net/qq_29856169/article/details/115489702)  

# IntelliJ IDEA
[IntelliJ IDEA – the Leading Java and Kotlin IDE (jetbrains.com)](https://www.jetbrains.com/idea/)  

# Git
[Git 基本操作 | 菜鸟教程](https://www.runoob.com/git/git-basic-operations.html)  
## 日志输出到文件
```bash
git log --after=2.weeks.ago | Out-File -FilePath ./gitlog000000.txt
```

## Git管理本地文件夹并推送
```bash
git init
git remote add remoteRepositoryName repositoryAddr
git remote show
git pull remoteRepositoryName remoteBranchName
git config --global --add safe.directory 'dirAddr'

git add editFileName
# 如果失败，查看子文件夹中是否存在.git文件夹
git commit
git push remoteRepositoryName remoteBranchName
# 强制推送：-f

git checkout branchName
git branch -d toDeleteBranchName

git log
# 使用'q'退出log显示

```

## unable to access
```text
fatal: unable to access ’repositoryAddr‘: Failure when receiving data from the peer

```
检查是否打开vpn。如果打开，检查使用端口是否与Windows网络设置中代理服务器端口一致。  

## git rebase error

```bash
git status
git add/rm fileName
git commit
git pull main main
git rebase --continue
git push main main
git status

```

## 分支合并冲突
[resolving-a-merge-conflict-using-the-command-line](https://docs.github.com/zh/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line)  


# Docker
[Docker: Accelerated Container Application Development](https://www.docker.com/)  

# Office
Support  
Win Mac Linux Android iOS  
*Microsoft office is really expensive*  
[Home | LibreOffice - Free Office Suite - Based on OpenOffice - Compatible with Microsoft](https://www.libreoffice.org/)  
[WPS Office-Free Office Download for PC & Mobile, Alternative to MS Office](https://www.wps.com/)  

