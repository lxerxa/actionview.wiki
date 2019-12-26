### 1 安装docker 和 docker-compose
### 2 下载代码
>git clone https://github.com/lxerxa/actionview.git actionview
### 3 启动容器
>cd actionview/docker  
>mkdir data && mkdir data/db && mkdir data/uploads  
>chmod -R 777 ./data  
>docker-compose up
### 4 访问
>http://xx.xx.xx.xx:8000  
>管理员登录：user: admin@action.view, password: actionview
### 5 Web容器个数
>可通过如下命令控制web容器个数：docker-compose scale web=3