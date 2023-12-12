不会部署的，可选择客户端版本：https://github.com/lisongkun/hygge-imaotai

1、安装docker

docker安装教程： https://oddfar.github.io/notes/pages/fc0548/

docker-compost安装教程：https://oddfar.github.io/notes/pages/a38e01/#%E5%AE%89%E8%A3%85

2、解压文件

在 [release](https://github.com/oddfar/campus-imaotai/releases) 页面下载压缩包并解压。

文件：campus-imt-xxxx.tar.gz

解压压缩包：tar -zxvf 压缩文件名.tar.gz

3、启动docker

进入目录：cd 压缩文件名

构建docker服务：docker-compose build

启动docker容器：docker-compose up -d

打开浏览器，输入：[http://localhost:80](http://localhost/)，若能正确展示页面，则表明环境搭建成功。一共4个服务



使用端口，mysql：13306:3306，redis：16379:6379，nginx：80:80，campus-service：8160:8160

若端口被占用，修改 docker-compose.yml 里的端口配置，例如 MySql：3306:3306 改成 3307:3306

启动服务的容器：docker-compose up campus-mysql campus-server campus-nginx campus-redis

停止服务的容器：docker-compose stop campus-mysql campus-server campus-nginx campus-redis