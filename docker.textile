拉取镜像 docker pull ubuntu

查看容器 docker ps -a[显示所有容器]

创建运行容器 dcoker create[创建不运行] run[创建且运行] -it[交互式运行] -d[后台运行] -p[主机端口:容器端口] -v[卷的绑定"主机路径:容器路径"]--name[指定名称] [容器名称] bash[交互式命令] ex: docker run -it -v "/media/ubuntu/E/GitHub/dsd100:/dsd100" ubuntu bash
启动，停止，重启容器 docker start[开始] stop[停止] restart[重启]
kill容器 docker kill
删除容器 docker rm -f[强制删除] -v[删除挂载卷]
删除所有已经停止的容器 docker rm $(docker ps -a -q)
暂停容器的进程以及恢复 docker pause[暂停] unpause[恢复]
在容器中执行命令 docker exec -d[分离模式:后台运行] -i[保持STDIN开启] -t[分配一个伪终端] ex:docker exec -it [镜像ID] bash[进入镜像STDIN]
查看镜像 docker image ls[列出所有镜像]
删除镜像 docker rmi -f[强制删除] --no-prune[不删除中间镜像]
镜像另存为 docker save -o[保存的文件] [需要保存镜像对象]
保存容器文件系统 docker export 	ex: docker export -o ubuntu_`date +%Y%m%d`.tar 964704cdeddf
导入镜像 docker load -i[指定文件] -q[精简信息输出]
系统信息 docker info
系统版本 docker version
修改容器名称 docker rename old new
容器生成新镜像 docker commit -a[提交人] -c[使用Dockerfile指令来创建镜像] -m[说明] -p[暂停运行的容器] [id] [file] ex：docker commit -a "runoob.com" -m "my apache" a404c6c174a2  mymysql:v1   ex：docker export ubuntu_openwrt >ubuntu_openwrt_20200309.tar
导入镜像 docker import ubuntu_openwrt_20200309.tar ubuntu_openwrt (推荐)
导入镜像 docker load --input  ubuntu_openwrt_20200309.tar (不推荐)
编译docker文件 docker build -f /path/to/a/Dockerfile .
端口映射 -p "主机端口:容器端口"

	docker pull ubuntu
	docker run -it -v "G:\:/work" -p "22:22" --name "ubuntu_openwrt" ubuntu bash 
	docker run -it -v "F:\ubuntu:/work" -p "22:22" --privileged=true --name "ubuntu" ubuntu bash #开启mount命令
	docker start xxxx
	docker exec -it xxxx bash
	ctrl+d 退出docker

ubuntu 安装成功后
	apt update && apt upgrade
	apt install openssh-server
	passwd
		root
	vi /etc/ssh/sshd_config   
		PermitRootLogin yes
	
	ssh root@192.168.x.x -p 22

提交源:
	docker login --username=colorhacker
	docker tag a229e864457f colorhacker/ubuntu_update:latest
	docker push colorhacker/ubuntu_update
	
修改源 /etc/apt/sources.list
	查看本版号 lsb_release -a 替换以下的名称
	deb http://mirrors.aliyun.com/ubuntu/ bionic main restricted universe multiverse
	deb http://mirrors.aliyun.com/ubuntu/ bionic-security main restricted universe multiverse
	deb http://mirrors.aliyun.com/ubuntu/ bionic-updates main restricted universe multiverse
	deb http://mirrors.aliyun.com/ubuntu/ bionic-proposed main restricted universe multiverse
	deb http://mirrors.aliyun.com/ubuntu/ bionic-backports main restricted universe multiverse
	deb-src http://mirrors.aliyun.com/ubuntu/ bionic main restricted universe multiverse
	deb-src http://mirrors.aliyun.com/ubuntu/ bionic-security main restricted universe multiverse
	deb-src http://mirrors.aliyun.com/ubuntu/ bionic-updates main restricted universe multiverse
	deb-src http://mirrors.aliyun.com/ubuntu/ bionic-proposed main restricted universe multiverse
	deb-src http://mirrors.aliyun.com/ubuntu/ bionic-backports main restricted universe multiverse

WSL 安装
	管理员模式下创建连接 使WSL安装目录至其它盘符
	mklink /j C:\Users\50452\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc F:\wsl_ubuntu18.04LTS
