## 환경 
  - Ubuntu 14.04

## Docker 설치
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates

sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
vi /etc/apt/sources.list.d/docker.list
--
deb https://apt.dockerproject.org/repo ubuntu-trusty main
--
sudo apt-get update
apt-cache policy docker-engine
sudo apt-get install docker-engine
sudo service docker start
sudo docker run hello-world
```
## ngrinder controller 설치


## 참고문서
- https://docs.docker.com/engine/installation/linux/ubuntulinux/