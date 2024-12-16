## 使用 Aria2 下载 (推荐)
可以参考该博客进行配置 [Windows系统下快速安装、配置Aria2，及图形界面配置、度盘、B站视频下载](https://blog.csdn.net/hjg719/article/details/110259359)

## 配置Browser下载(不推荐)
会提示需要开放浏览器的API下载权限.
以Tampermonkey为例, 管理面板->设置, 在通用->配置模式中切换到高级模式
![image](https://github.com/user-attachments/assets/0172cd4d-8a77-4800-a507-d049559406db)

然后在 下载Beta->下载模式 中切换到 浏览器API (建议在使用完后改回去, 可能被恶意脚本利用)
![image](https://github.com/user-attachments/assets/84d7d6ab-72e8-429a-a412-d0bd456acd82)


## 一些问题的解决方案
1. 安装了脚本但是进入Iwara站后没有反应

在Iwara网站打开的情况下在Tampermonkey / ScriptCat中删除脚本重新安装, 然后刷新Iwara网页, 如果在网页右边出现

![image](https://github.com/user-attachments/assets/ef59103a-b5f2-40b1-81fe-fe4ee4f3233c)

或者弹出设置以及需知则脚本已经正确安装和启用

2. 下载视频但是解析失败/没有权限

更换浏览器/更换账号/更换梯子都有可能解决, 推荐使用Aria2 方式进行下载

