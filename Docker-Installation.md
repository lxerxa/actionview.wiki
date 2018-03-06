## Method 1 - docker-compose
### 1.1 安装docker 和 docker-compose
### 1.2 下载代码
>git clone https://github.com/lxerxa/actionview.git actionview
## 1.3 启动容器
>cd actionview/docker  
>chmod -R 777 ./data  
>docker-compose up  
## 1.4 访问
>http://xx.xx.xx.xx:8080  
>管理员登录：user: admin@action.view, password: actionview
## Method 2 - docker image
### 1.1 安装docker
### 1.2 下载镜像
>docker pull lxerxa/actionview:latest  
>docker pull lxerxa/actionviewdb:latest
### 1.3 启动容器
>mkdir data  
>docker run --name actionviewdb -v ./data/db:/data -d lxerxa/actionviewdb:latest  
>docker run --name actionview -p 8080:80 --link actionviewdb:db -v ./data/uploads:/var/www/actionview/storage/app -d lxerxa/actionview:latest
### 1.4 访问
> http://xx.xx.xx.xx:8080  
> 管理员登录：user: admin@action.view, password: actionview
## Method 3 - build image
### 1.1 安装docker
### 1.2 下载代码
>git clone https://github.com/lxerxa/actionview.git actionview
### 1.3 build镜像
>cd actionview/docker  
>docker build ./db -t lxerxa/actionviewdb:latest  
>docker build ./web -t lxerxa/actionview:latest
### 1.4 启动容器
>docker run --name actionviewdb -v ./data/db:/data -d lxerxa/actionviewdb:latest  
>docker run --name actionview -p 8080:80 --link actionviewdb:db -v ./data/uploads:/var/www/actionview/storage/app -d lxerxa/actionview:latest
### 1.5 访问
>http://xx.xx.xx.xx:8080  
>管理员登录：user: admin@action.view, password: actionview