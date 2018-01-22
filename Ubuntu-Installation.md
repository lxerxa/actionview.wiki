ubuntu 16.04为例, 建议使用阿里云镜像源。  
## step 1
安装Apache。  
sudo apt-get install apache2
## step 2
安装php以及相关组件。php建议安装7.0，大于等于5.5.9其他版本也可以。  
sudo apt-get install php7.0 php-mbstring php-gd php-mcrypt php-mongodb
## step 3
安装mongodb