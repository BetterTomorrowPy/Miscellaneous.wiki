# Docker下pyspider环境搭建

1. docker run --rm -it -p $LOCAL_IP 8080:5000 image_id bash
    * 运行python镜像
2. apt-get update & apt-get install vim -y 
    * 更新软件源，安装vim方便编辑查看代码
3. pip install redis motor pymysql sqlalchemy pyspider
    * 安装数据库相关库（redis作为消息队列）
4. wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
    * 下载安装phantomjs
   tar -xvf phantomjs-2.1.1-linux-x86_64.tar.bz2
    * 解压
   mv phantomjs-2.1.1-linux-x86_64 /usr/local/src/phantomjs
   ln -sf /usr/local/src/phantomjs/bin/phantomjs /usr/local/bin/phantomjs
    * 链接到系统找得到的地方
   phantomjs –version
    * 检查phantomjs是否安装好
5. pyspider [-c spider_config.json]

