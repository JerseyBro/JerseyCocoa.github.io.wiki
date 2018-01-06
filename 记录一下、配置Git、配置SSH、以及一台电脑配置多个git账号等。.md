   ## 
   首先简单介绍一下SSH、其是一个提供用户对服务器同时拥有读写权限的协议。 还有比较广泛应用的有Git,Http,等。  但是这两个协议都是只提供读
不可写。  Git相对Http来说速度会更快、 
   首先我们使用gitHub 的话。肯定是得先用终端 安装Git 这个工具、 不同的电脑系统有不同的方式进行、https://git-scm.com/book/zh/v1/%E8%B5%B7%E6%AD%A5-%E5%AE%89%E8%A3%85-Git 。 如果觉得不好用、也可以尝试安装可视化界面的Git版本管理。SourceTree还不错、
   由于公司中使用的是gitlab。然后我回到家之后可能会用到github、这样就有了个需求 就是想在笔记本上配置 2个 甚至多个账号、 让不同的项目对应我指定的账号、 由于每个项目都是受限制于SSH去进行管理的 、所以我们想要去得到不同项目的读写权限的话、就得在电脑上安装多个SSH、 我理解的原理 大概是这样的 、 一个git账号里有 专门管理 SSH Key的地方、 里面存放的是 其公钥、 电脑可以使用 指定的账号生成一对 公钥和私钥。 只要我们把公钥 保存到服务器上、 然后我们在使用电脑进行克隆的时候、 服务器那边会使用我们上传上去的公钥、跟电脑做一个验证。 使用服务器的公钥来生成一个私钥 在与电脑里保存的私钥 去做一个对比。 如果一致则通过。  
   所以我们首先得来到 终端、切换到 $ cd .ssh 来到 .ssh目录、  查看当前 目录是否 有文件、  一般如果没进行 .SSH 配置过的话 都是空的 、 由于我们是要进行多个账号的配置 、  所以需要 创建一个 config 文件、 来指定不同的账号。 如果不创建此文件的话、系统只会读取默认的 id_rsa。  
 #git 配置多个账号、
 #default  Jersey                                                                      
Host Jersey.github.com
HostName github.com
User git
IdentityFile ~/.ssh/id_rsa
 #two                                                                           
Host Ada.github.com
HostName github.com
User git
IdentityFile ~/.ssh/Ada_rsa    这是我在 config 里进行的配置。 
 介绍一下 Host 代表的是一个别名。可以任意起。
 HostName  则是端口的名字、 如果我们使用的是 github 就对应 github.com  gitlab 就对应 gitlab.cn 了 。 要指定其官网即可。 
 User   使用 git 
 IdentityFile 这里这是 其指向 私钥 的 目录、  
 先做好配置之后、  我们来到 .SSH   进行一个生成 SSH 的过程、  可以参考https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/ 进行 、 
 首先 我们使用 
 $ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"  "your_email@example.com" 这里切换成自己git账号所对应邮箱。否则无效。
 提示 Generating public/private rsa key pair.
Enter a file in which to save the key (/Users/you/.ssh/id_rsa):  这里表示的是 回车、之后一个 文件保存到 /Users/you/.ssh 然后默认的文件名id_rsa  我们可以按回车  也可以直接输入指定文件名、  这里只要跟我们config 里面的 IdentityFile 文件名保持一致即可。 因为后面使用到ssh 时 系统会去 confin里 进行查找。 但是第一个 SSH 建议不要进行命名修改。 我之前修改过、   验证都通过、 但是就是使用的时候 报错、 
  回车之后Enter passphrase (empty for no passphrase): 让我们输入密码、  这里建议不要输入 直接回车。 否则以后每次使用到的时候 都需要做一次验证。   Enter same passphrase again:  再次确认 。 
   回车之后提示 
Your identification has been saved in Ada_rsa.
Your public key has been saved in Ada_rsa.pub.
The key fingerprint is:
SHA256:LEYE4Ogq8vwwouJh1LzAXtBiZ6vKG6KySaWE2vI7wbM 707507378@qq.com
The key's randomart image is:
+---[RSA 4096]----+
|  .....          |
| o.  .           |
|.+.+  .          |
|= B .. .         |
|.B *  o S        |
|*.X .. .         |
|OO+=             |
|&BEo             |
|X=*+.            |
+----[SHA256]-----+
    OK、 到这里之后基本算是顺利完成了一半。  我们的SSH 已经生成完毕、   此时电脑已经拥有了 SSH。 但是想一下 、我们电脑有了这个SSH ，但是我们相应的 git账号 还没有呀。  当我们用这台电脑去对 项目进行 读写时、 其肯定会从这个项目的 SSH Key 管理里去遍历、公钥 。   所以呢、 我们要做的就是把 我们生成好的公钥 添加到 Git 里的 SSH 里面即可了 。     我们 $ la 查看 .ssh 里面 会看到 两个
-rw-------  1 AiWy  staff   3.2K  1  6 12:46 id_rsa
-rw-r--r--  1 AiWy  staff   742B  1  6 12:46 id_rsa.pub   这两个文件。 
我们需要的是 id_rsa.pub 、    可以使用 $cat id_rsa.pub  
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDb4Z1yDx1+7b7I/pMc7jCtXQtAUFDzB+Mvyav2B6tCg68I2SZ1CCm8YFh+yPFUggjQjGIOvmHBfNSZgx8f1a1rM1rRe5ggs9Hy5IyFEvwnGvb00YwSGbpc1VLHDzH2dIVq6fkGKGqsq1F5niJ5hZnU8c77TWrMFE74/qSleqE/s5d2RpzueULmwLxOSGRW/8ABw4jtl0ZSjpXRx/Ge30QAurC7GcfpVqI+0aKTCGWZtuwQK9Injby3g9TM1TthnYZP0llcUh8V9FVfDejIgvdIB7RLEuTjj+0G5yzA/UD9CpAkZ4oLzc3sq+yJvDd62AxxNg51wnW8G3OqRQiByi1B8DleBB6UhfcSPKNNfA3Y4icoHtupNur280fuUlMaH/hBECv48Pd0C+5sxP2xv2bs+RhRrhceAxT4twhSi1/iPem4T2aMfA8uNmhKGPfewDbDfckB/9vnLefN5paGbLMI/TwlZ/tX3am3IIhEdwZHInvPEF+KQaUEbVk90jSFJlQ8mI7XuxX0B05DGJgteeaGzCjbajhC7nJiS5mMF7GYvWEQ5HhyrJv4egNvvQVlbyqfg3kJILTqqWgRL8r+ir4aa+efYD1fN32kSmUjCyfmP5TtG1ZxnBgunQuYE6DUPEWoq4zTeuCTaiAfyZh1Ij9WoUEWX3eUcujrnBC0/g0mcQ== zexi0625@163.com 
就可以看到公钥的信息 、   然后我们这边来到 github。 电脑 Setting 来到SSH and GPG Keys、  点击把 刚刚那一坨 复制进Key 里面。 Title 随意。不会有什么影响。    这部完成之后、就基本OK了。   我们可以使用 $ssh -T git@github.com  @github.com 这里对应的是我们之前在 Config 里面填写的 Host。 ➜  JerseyCocoa.github.io git:(master) ssh -T git@github.com
Hi ZexiFangkong! You've successfully authenticated, but GitHub does not provide shell access. 这样即可。 认证通过。 
  也可以eval "$(ssh-agent -s)" 验证 我们的 SSH 是否成功。  失败的话可以参考一下 这篇文章。。。 
  失败的原因 有可能是 我们修改了 id_rsa.pub 文件名  使 config 映射不到。 还有 可能就是 我们复制的公钥 遗漏了等。。 
  然后按照此方式 配置 另一个 SSH。 添加到另一个账号里面。 
  这样我们就可以直接使用电脑去 clone 项目 、 然后 我们还需要 对 git进行一下 config 。
  以前刚刚接触 git 的时候、  看很多教程 都是 让我们直接使用
  $ git config --global user.name ""
  $ git config --global user.email ""  
去进行一个全局的配置 。   这样我们每次 默认都是 对应这个邮箱和账号了 。 
   我们可以使用 $ git config --global --unset user.name
$ git config --global --unset user.email  去取消 这两项全局 配置 。 
然后在 $ git config user.name  去单独 进行配置 。  名字 可以随意 、但是邮箱必须要与我们创建的 SSH对应。否则 会报错、  这样的话 就是对单独的项目进行 指定的 姓名 和邮箱 配置了 。   完成了 我们想要的  同一太电脑 多个 账号的配置。        
   在配置的时候遇到很多坑 、 在配置前应该好好看着教程走一遍、并且想办法去理解 每条命令 的原理、  和此配置的真正用意等等、 不要盲目的去跟着教程执行、  还有有时候 时候 自己看教程的时候 总喜欢看一半  后面的不看、 导致踩坑 浪费更多的时间， 