## 1.1什么是Git？

**Git 是一个本地分布式版本控制系统，用来记录代码修改历史、支持多人协作和版本回退。**

## 1.2什么是GitHub？

**GitHub 是一个基于 Git 的代码托管与协作云平台。**

## 2.1什么是git init?

**在当前目录初始化一个新的 Git 仓库**

## 2.2什么是.gitignore？

**`.gitignore` 用来让 Git 忽略不该提交的文件**

## 2.3什么是commit？

**commit = 给当前代码状态打一个可追溯的版本存档。**

## 2.4什么是branch？

**让你在不影响主线（通常是 `main`）的情况下，并行开发新功能、修 Bug 或做实验。完成后可以再合并回去**

## 2.5什么是worktree？





**Git Bash（UCRT64）**，默认 `Ctrl+V` 不是粘贴		Shift + Insert是粘贴

### **1.初次配置**

```
git config --global user.name "你的名字"
git config --global user.email "你的GitHub邮箱"
```





### **查看是否配置成功**

```
git config --global --list
```





###  2.查看当前状态用来查看哪些文件被修改、哪些还没加入暂存区。

```
git status
```



### 3. 把文件加入暂存区

```
git add .
```

`.` 表示当前目录下所有文件；也可以只添加指定文件：

```
git add fruits.txt
```



### 4. 提交版本

```
git commit -m "第一次提交"
```

`-m` 后面是提交说明，建议写清楚这次改了什么。



### 5. 关联 GitHub 远程仓库

先在 GitHub 网页新建一个空仓库，不要勾选 README、`.gitignore`、License。然后复制仓库地址，执行：

```
git remote add origin https://github.com/你的用户名/仓库名.git
```

检查是否关联成功：

```
git remote -v
```



### 6. 推送到 GitHub

```
git push -u origin main
```

如果你的默认分支是 `master`，就改成：

```
git push -u origin master
```



### 7. 以后日常使用

修改文件后，依次执行：

```
git status
git add .
git commit -m "修改说明"
git push
```

因为第一次已经加了 `-u`，后面直接 `git push` 就可以。

## 从 GitHub 下载别人的项目

```
git clone https://github.com/用户名/仓库名.git
```

## 常用辅助命令

```
git log
```

查看提交历史。

```
git pull
```

拉取 GitHub 上的最新代码。

```
git branch
```

查看当前分支。

```
git checkout -b 新分支名
```

创建并切换到新分支。









![img](Git.assets/3de9338ad527f29f238eca3901772d1f1393064930.png)

