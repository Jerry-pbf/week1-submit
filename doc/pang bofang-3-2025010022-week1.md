My GitHub adress is https://github.com/Jerry-pbf/week1-submit
# Week1 实验报告
## ①本周任务
本次实训包含3项必做任务：
1. 部署Ubuntu系统；本机为MacBook，采用UTM虚拟机安装Ubuntu22.04，替代Windows+Ubuntu双系统方案。
2. 安装并配置VSCode，安装C++扩展插件，在VSCode环境中编写、编译、运行C++ Hello World程序。
3. 学习Git与GitHub版本控制，将代码上传至远程仓库；学习Markdown基础语法，撰写本次实验报告。

> 掌握Markdown语法：标题、粗体、代码块、图片插入、有序/无序列表。
file:///home/jerry/week1_pang%20bofang_group3_2025010022.zip

## ②实现过程
### 2.1 Ubuntu系统部署（UTM虚拟机）
1. 在UTM中新建虚拟机，导入Ubuntu22.04镜像，分配内存、磁盘空间，引导系统安装。
2. 安装过程设置用户名、密码，等待系统安装完成。
3. 进入Ubuntu桌面，系统部署完成。

![Ubuntu安装完成](imgs/pic1_ubuntu_install.png)
![UTM启动界面](imgs/pic2_utm_start.png)
![Ubuntu桌面](imgs/pic3_ubuntu_desktop.png)

### 2.2 VSCode安装配置与C++ Hello World运行
1. 在Ubuntu系统中下载安装VSCode并打开。
2. 打开扩展面板，尝试安装 `C/C++ Extension Pack` 扩展包，安装出现网络报错。
![C++扩展安装报错](imgs/pic4_vscode_cpp_error.png)
3. 在VSCode中新建文件 `hello.cpp`，编写C++代码：
```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello World" << endl;
    return 0;
}