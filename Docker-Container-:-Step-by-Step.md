## Intro : i created a docker containers using podman in WSL .

### Steps 
- launch WSL
- podman run -d --name node2 -p 8081:80 nginx
- podman ps -a
![image](https://github.com/user-attachments/assets/d86bfc5a-dea3-441f-b353-7fc21ea9422d)
- Navigate to http://localhost:8081/
![image](https://github.com/user-attachments/assets/1ead4097-3fd9-4112-8e24-750fd70366bc)

### Start ssh server in the node : 

[user@SLB-5CG4361G2H ~]$ podman exec -it node1 /bin/bash
root@deaa216a6409:/# apt update && apt install -y openssh-server
root@deaa216a6409:/# ps aux | grep sshd
root         940  0.0  0.0   3328  1620 pts/0    S+   04:05   0:00 grep sshd

root@deaa216a6409:/# service ssh start
![image](https://github.com/user-attachments/assets/e881bd5e-3aa2-46b7-b0e4-231932ec32a0)
