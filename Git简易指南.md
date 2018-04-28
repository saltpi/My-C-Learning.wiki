> 为了更好地使用` GitHub `,我们需要掌握一些常用的命令。
- 首次使用
```bash
mkdir "directory_name"     #e.g:make My-C-Learning
cd "directory_name"        #e.g:cd My-C-Learning
git init                   #初始化，使得这个文件夹可以被git管理
```

- 添加远程仓库
```bash
git remote add origin <url>
```
e.g:` git remote add origin https://github.com/ourfor/My-C-Learning.git `

- 添加` ssh `公钥
```bash
ssh-keygen -t rsa -C "email_address"                #它会要求你输入两次密钥口令。如果你不想在使用密钥时输入口令，将其留空即可
cat ~/.ssh/id_rsa.pub     #查看公钥
```
- 查看` git `状态
```bash
git status
```
- 添加文件到缓冲区
```bash
git add .     #添加此目录下所有文件,接下来两个效果相同
git add *     
git add -A   
```

- 推送到远程仓库
```bash
git push -u origin master      #推送到分支master
git push -f origin master      #强制推送，忽略相关信息
```
- 获取远程仓库更新
```bash
git pull --rebase origin master     #获取远程同步并更新
git pull origin master              #获取所选分支的更新
```

- 提交注释
```bash
git commit -m "注释信息"             #告诉git提交，并备注说明
```
安装完` Git `的第一件事就是设置用户名和邮件地址：
```bash
git config --global user.name "John Doe"           #添加用户名
git config --global user.email johndoe@example.com             #添加电子邮件
ssh-keygen -t rsa -C "email_address"                #生成公钥
cat ~/.ssh/id_rsa.pub                           #查看公钥，同时将它添加到第三方代码托管网站。
```

那么一般情况下怎样执行这些命令呢？
```bash
1. cd <working directory>          #<working directory>是工作文件夹，不可为空
2. git init                        #初始化，使其可被Git管理
3. git remote add origin <repo url>     #添加远程仓库，需要在代码托管网站新建一个Repository
4. git add .
5. git pull --rebase origin master      #首次使用，需要加--rebase
6. git pull -u origin master            #将本地代码推送到远程仓库
7. git pull -f origin master            #第6条执行失败可使用强制推送
```

***相关链接***
- [git官方文档](https://git-scm.com/book/en/v2)
- [git guide](http://rogerdudler.github.io/git-guide/)