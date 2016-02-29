Installation
  - Redhat
``` bash
rpm --import https://s3.amazonaws.com/download.draios.com/DRAIOS-GPG-KEY.public
curl -s -o /etc/yum.repos.d/draios.repo http://download.draios.com/stable/rpm/draios.repo

sudo yum -y install kernel-devel-$(uname -r)
sudo yum -y install sysdig
```
  - CendOS
``` bash
curl -s https://s3.amazonaws.com/download.draios.com/DRAIOS-GPG-KEY.public | apt-key add -
curl -s -o /etc/apt/sources.list.d/draios.list http://download.draios.com/stable/deb/draios.list
sudo apt-get update
sudo apt-get -y install kernel-devel-$(uname -r)
sudo apt-get -y install sysdig
```

Run
``` bash
csysdig -k http://127.0.0.1:8080
```


Reference
- Sysdig install : http://www.sysdig.org/install/
- Sysdig wiki: https://github.com/draios/sysdig/wiki
- Sysdig architecture : http://www.lugod.org/presentations/sysdig.pdf
- Sysdig - strace & dtrace : https://sysdig.com/blog/sysdig-vs-dtrace-vs-strace-a-technical-discussion/
- Sysdig Kubernetes : https://sysdig.com/blog/digging-into-kubernetes-with-sysdig/