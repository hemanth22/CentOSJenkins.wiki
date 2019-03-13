### Welcome to the CentOSJenkins Version 2.0.1 wiki!

First download the jenkins docker images using below command.  
 
`docker pull bitroid/centosjenkins:release-2.0.1`

and run below command to run jenkins docker in detached mode.  

`docker run -d --privileged -p 8080:8080 -p 50000:50000 bitroid/centosjenkins:release-2.0.1`

after executing above command jenkins will running in `localhost:8080` or `127.0.0.1:8080`.  
If you are using server with private then `private_ip_address:8080`.  

__*How to use the customized docker.*__  

`docker run -d --privileged -p 8080:8080 --name jenkins bitroid/centosjenkins:release-2.0.1`

*Username:* __admin__  
*Password:* __admin__

__New feature:__  
1. Added bulter to new version of centos jenkins docker.  
2. [Bulter Tutorial link.](https://github.com/hemanth22/ansible-role-butler/wiki)  
