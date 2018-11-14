### 进入已启动的Docker
```
$ sudo docker ps  
$ sudo docker exec -it 775c7c9ee1e1 /bin/bash  
```

### 基于docker部署jar项目
参考：https://www.jianshu.com/p/ec477d84fc7d
1. 将jar包放到任意目录，eg: /docker/project/,在同级目录下新建文件**Dockerfile**,内容如下：
```
FROM java:8
MAINTAINER bingo
ADD demo-0.0.1-SNAPSHOT.jar demo.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","demo.jar"]
```
Dockerfile是Docker镜像的描述文件，创建镜像的各步骤，文件说明：
```
from指令指明了当前镜像的基镜像，编译当前镜像时自动下载基镜像。
MAINTAINER指明作者
ADD 复制jar文件到镜像中去并重命名为demo.jar
EXPOSE暴露8080端口
ENTRYPOINT启动时执行java -jar demo.jar
```
2. 在当前目录下执行编译镜像
```
docker build -t bingo/demo** .**
```
命令行说明：
```
bingo/demo 镜像名字，必须均为小写
. Dockerfile文件在当前文件夹下
```
3. 等编译好后运行容器
```
docker run --name demo -p 8080:8080 -d bingo/demo
```
4. 查看运行状态
```
docker ps
```

···
docker run -i -t -p 8084:8084 -d kelly/service-customer
···

### Docker常用命令
* 下载一个ubuntu镜像 
```
sudo docker pull ubuntu
```
* 使用ubuntu运行一个交互性的shell
```
sudo docker run -i -t ubuntu /bin/bash
```
* docker ps命令
```
sudo docker ps #列出当前所有正在运行的container
sudo docker ps -l #列出最近一次启动的，且正在运行的container
sudo docker ps -a #列出所有的container
```
* port命令
```
docker run -p 80:8080 <image> <cmd> #映射容器的8080端口到宿主机的80端口
```
* 删除容器命令
```
sudo docker rm `sudo docker ps -a -q`#删除所有容器
sudo docker rm $CONTAINER_ID#删除容器id为CONTAINER_ID的容器
```
* 删除镜像
1. 删除images，通过image的id来指定删除谁
```
docker rmi <image id>
```
2. 删除untagged images，也就是那些id为<None>的image的话可以用
```
docker rmi $(docker images | grep "^<none>" | awk "{print $3}")
```
3. 删除全部image
```
docker rmi $(docker images -q)
```
* 其他命令快速参考：
```
sudo docker images #查看本地镜像
sudo docker attach $CONTAINER_ID #启动一个已存在的docker实例
sudo docker stop $CONTAINER_ID #停止docker实例
sudo docker logs $CONTAINER_ID #查看docker实例运行日志，确保正常运行
sudo docker inspect $CONTAINER_ID #查看container的实例属性，比如ip等等
```