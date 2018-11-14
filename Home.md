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