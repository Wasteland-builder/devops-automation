# ps.sh

## 脚本描述

打印服务器上所有java应用的进程及路径

## 使用说明

在 /etc/profile 文件末尾添加：

```sh
alias jpt='source /home/ps.sh'(使用单引号)
```

然后执行

```shell
chmod u+r /home/ps.sh
source /etc/profile
```



