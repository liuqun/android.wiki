1. Ubuntu安装配置git
```
sudo apt-get git-core

git config --global user.name "Your name"
git config --global user.name "your_qq_number@qq.com"

# 导出一个SSH公钥
ssh-keygen
# 成功后, 打开文本文件 .ssh/id_rsa.pub 复制字符串, 稍后需要上传这个字符串到 GitHub
```
2. 注册GitHub账号, 设置邮箱地址, 上传SSH公钥
3. 使用repo命令检出安卓4.4固件源码
```
# 下载并拷贝 repo 脚本
mkdir -p ~/bin/
cp repo ~/bin/

# repo 初始化, 选项 -b 手动选定安卓 4.4 分支, 选项 --depth=1 忽略历史版本可以只检出最少代码
repo init -u git@github.com:liuqun/android.git --depth=1 -b exynos4412_android4.4.4_master

# repo 同步检出所有子项目的代码
repo sync --current-branch
```
