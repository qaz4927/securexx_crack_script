# 使用方法

1. 在[Vandyke官网](https://www.vandyke.com/download/prevreleases.html)下载你所需要的版本，链接为旧版本列表
2. 以`scrt-sfx-9.1.1-2638.ubuntu20-64.x86_64.deb`为例：
   ```bash
   sudo dpkg -i scrt-sfx-9.1.1-2638.ubuntu20-64.x86_64.deb
   ```
3. 安装完成后，在此项目拉取目录执行以下命令破解
   ```bash
   sudo perl securecrt_linux_crack.pl /usr/bin/SecureCRT # SecureCRT
   sudo perl securefx_linux_crack.pl /usr/bin/SecureFX   # SecureFX
   ```

# 脚本说明

* 对于不同版本SecureCRT，破解脚本做的工作是一样的，不同的只是license文件内容，对于其他版本，在执行完此脚本后可以使用windows版本的破解工具上的license