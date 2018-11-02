# ubuntu/windows 远程、多机开发配置  
## 一、ssh-server/sshfs  
参考:  	
	“https://help.ubuntu.com/lts/serverguide/openssh-server.html.en”  
	“https://www.jianshu.com/p/b3db78fdd745”
###  1、服务器  	
**install**： 
	
	sudo apt-get install openssh-server
	   
**config**:  
	
	sudo vim /etc/ssh/sshd_config
	
打开这个配置文件后，找到配置项**PermitRootLogin**，当前的设置是**prohibit-password。
PermitRootLogin prohibit-password**  
修改一下，设置为允许root身份以密码登录。
	
	PermitRootLogin yes
	#PermitRootLogin prohibit-password （这行保留，仅仅只是注释掉）
	
修改完成后，重启ssh服务生效。
	
	sudo /etc/init.d/ssh restart  
	>ps -e | grep ssh  
	
查看ssh-server是否启动
###  2、客户端  
**install**  
	
	sudo apt-get install sshfs fuse
	

