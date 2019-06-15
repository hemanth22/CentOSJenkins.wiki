### Welcome to the CentOSJenkins Version 3.1.0 wiki!  

First download the jenkins docker images using below command.  
 
`docker pull bitroid/centosjenkins:release-3.1.0`  

and run below command to run jenkins docker in detached mode.  

`docker run -d --privileged -p 8080:8080 bitroid/centosjenkins:release-3.1.0`  

after executing above command jenkins will running in `localhost:8080` or `127.0.0.1:8080`.  
If you are using server with private then `private_ip_address:8080`.  

__Credentials__  

*Username:* __admin__  
*Password:* __admin__  

__New feature:__  

- Added docker-compose. 
- configured docker access.   
- Bcrypt.  

__How to test this image in play with docker.__  

Use below command to download jenkins and follow the instructions.  

`wget -O- https://git.io/JenkinsDInD | sh`  
