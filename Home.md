![logo](http://share.bmeonline.cn/root/bioinfo-jupyter/raw/mytljh/jupyterhub-80.png)
# 简介
BioinfoJupyter基于[***The Littlest JupyterHub***](https://tljh.jupyter.org)二次开发而成，支持百并发以下单节点计算资源部署，适用于辅助国内本科生物信息学专业的各类学习实战任务。本次开发重点在于**加速国内部署**和**简化使用**。

Demo网址：http://www.bmeonline.cn/jupyter
（需东南大学校园网）
# 部署方式
基本部署要求和流程请参阅[README](http://share.bmeonline.cn/root/bioinfo-jupyter/blob/master/readme.md)。默认安装Python3.6，其余语言包须手动添加。一次部署需30min左右，消耗流量100M以下。
# 基本使用
## 普通用户
部署完毕后可用服务器IP地址访问。部署完成后，默认建立root账户。密码为**首次登录认证**。

![image](http://share.bmeonline.cn/root/bioinfo-jupyter/wikis/uploads/3f1bfed007c44118559b0832849ea93d/image.png)

登录成功后将进入JupyterLab界面，可便捷地上传数据或编写、运行脚本。JupyterLab的基本使用教程请参考相关[文档](https://jupyterlab.readthedocs.io/)。

![image](http://share.bmeonline.cn/root/bioinfo-jupyter/wikis/uploads/ff0c28f727564f01c1661d8ae2c87aa3/image.png)

*注：Bioinfojupyter每新增一个用户，都会在服务器上创建**对应用户**（用户名为"jupyter"+Web用户名，密码为空）及其空间。*
## 管理员
管理员通过IP+"/hub/admin"进入管理面板。在此可进行基本的用户管理。

![image](http://share.bmeonline.cn/root/bioinfo-jupyter/wikis/uploads/212cef055492a098be7168c18c8a1a78/image.png)

点击“Add Users”添加用户。只需将其用户名按列粘入即可。用户密码皆为其首次登录认证。

![image](http://share.bmeonline.cn/root/bioinfo-jupyter/wikis/uploads/eded367cab6a82a95f5930825f69ccdc/image.png)

*注：若有用户忘记密码，只需在后台将其删除并重建同名用户即可。用户可重置密码，且不会损失数据。*


更改配置须在终端使用`sudo tljh-config`命令，具体请参考[配置方法文档](http://tljh.jupyter.org/en/latest/topic/tljh-config.html)。主要次级命令如下：
```shell
set <property> <value> 
unset <property> # 撤销有关配置，恢复默认
show # 显示手动设定的配置
reload # 加载配置
```
# 附录
**开发：** 赵作翰 祝云篪

**文档作者：** 赵作翰 祝云篪

**项目经理：** 祝云篪
