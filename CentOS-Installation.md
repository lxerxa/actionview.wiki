CentOS 7.5.1804，php7.0，root用户为例, 建议使用阿里云镜像源  
## step 1
使用EPEL源安装:
>rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm  
>rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
## step 2
安装Apache： 
>yum makecache
>yum install httpd
## step 3
安装php以及相关组件。php建议安装7.0
>yum -y install php70w php70w-mbstring php70w-gd php70w-mcrypt php70w-curl php70w-dom php70w-ldap php70w-pecl-mongodb php70w-mysql  

安装apache的php解析组件：  
>apt-get install libapache2-mod-php7.0
## step 3
安装mongodb：  
>apt-get install mongodb  
  
安装完成后，测试mongodb是否安装成功，创建数据库和用户，示例如下图：  
![](http://actionview.cn/mongo-db-user.png)  
## step 4
下载程序：  
>cd /var/www/  
>git clone https://github.com/lxerxa/actionview.git actionview  
  
安装依赖：  
>cd actionview  
>cp composer.phar /usr/bin/composer  
>composer install --no-dev  

执行配置脚本：  
>sh config.sh  
  
修改数据库连接参数，在拷贝后的.env文件中，示例如下：  
>cp .env.example .env  
  
>DB_HOST=127.0.0.1  
>DB_DATABASE=actionviewdb  
>DB_USERNAME=actionview  
>DB_PASSWORD=secret  
  
执行db数据初始化脚本：  
>mongorestore -h 127.0.0.1 -u actionview -p secret -d actionviewdb --drop ./dbdata  
  
配置Apache：  
> DocumentRoot /var/www/actionview/public  
> &lt;Directory /var/www/actionview/public&gt;  
> &emsp;Options FollowSymLinks  
> &emsp;Order deny,allow  
> &emsp;AllowOverride All  
> &lt;/Directory&gt;  
  
启用rewrite模块，重新启动Apache：  
>a2enmod rewrite  
>service apache2 stop  
>service apache2 start  
## step 5
安装完成，祝好运！  
访问系统：http://xxx.xxx.xxx.xxx，管理员登录：user: admin@action.view, password: actionview  
## step 6
先不要着急，再做最后一步配置，以便能发mail通知、为燃尽图展示提供数据、自动同步LDAP用户数据。  

crontab里添加：  
>\* \* \* \* \* php /var/www/actionview/artisan schedule:run >> /dev/null 2>&1  
  
重新启动cron服务：  
> service cron restart  