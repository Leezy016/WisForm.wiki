# 准备工作
操作系统：Ubuntu  
项目文件夹：wisform  
技术栈：Vue.js+Vuex（前端），Spring Boot+Maven（后端），Neo4j（数据库）  
使用Docker Compose进行部署  

# 项目打包
前端通过`npm run serve`命令打包，生成的dist静态文件拷贝到`frontend`文件夹下  
后端通过`mvn clean package`命令打包，生成的`jar`包拷贝到`backend`文件夹下  
# Docker Compose配置  
编写各个服务的`Dockerfile`和整个项目的`docker-compose.yml`文件  
# 后端服务部署  
使用 `openjdk:8-jdk-slim` 作为基础镜像  
将 `Spring Boot` 后端的 `JAR`包复制到容器中  
暴露端口 `8080`  
使用 `java -jar` 命令启动后端服务  
# 前端服务部署  
使用 `nginx` 作为基础镜像  
将前端项目的静态文件复制到 `Nginx` 的 `HTML` 目录下  
使用自定义的 `Nginx` 配置文件  
暴露端口 `80`  
# 数据库服务部署  
使用官方的 `Neo4j` 镜像  
将 `init.cql` 文件复制到容器内的初始化脚本目录  
设置环境变量 `NEO4J_AUTH` 用于身份验证  
映射端口 `7474` 和 `7687`  
将数据和日志目录映射到主机上  
# 运行容器  
进入`wisform`文件夹，使用命令`docker-compose up --build`启动 `Docker` 容器  
`Docker Compose` 将会构建和启动三个服务：`backend、frontend 和 neo4j`，并把它们添加到一个默认的 `Docker` 网络中  
# 测试  
访问 `http://localhost:8080` 可以查看后端服务是否正常运行  
访问 `http://localhost:8081` 可以查看前端页面  
访问 `http://localhost:7474` 可以查看数据库可视化界面  