ubuntu 16.04，php7.0为例, 建议使用阿里云镜像源  
## step 1
安装Apache。  
sudo apt-get install apache2
## step 2
安装php以及相关组件。php建议安装7.0，大于等于5.5.9其他版本也可以  
sudo apt-get install php7.0 php-mbstring php-gd php-mcrypt php-mongodb  
  
安装apache的php解析组件  
sudo apt-get install libapache2-mod-php7.0
## step 3
安装mongodb。  
sudo apt-get install mongodb  
  
安装完成后，测试mongodb是否安装成功，创建数据库和用户，如下图  
![](https://github.com/lxerxa/actionview/blob/master/public/mongo-db-user.png)  
## step 4
安装php composer  
curl -sS https://getcomposer.org/installer | php  
mv composer.phar /usr/local/bin/composer  
  
下载程序代码  
cd /var/www/  
git clone https://github.com/lxerxa/actionview.git actionview  
下载完成后安装依赖：  
