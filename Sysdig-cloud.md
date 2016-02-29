Agent installation
- Linux host install
``` bash
curl -s https://s3.amazonaws.com/download.draios.com/stable/install-agent | sudo bash -s -- --access_key <hash_key>
```
- Run as Container
``` bash
apt-get -y install linux-headers-$(uname -r)
docker run --name sysdig-agent --privileged --net host --pid host -e ACCESS_KEY=<access_key> [-e TAGS=[TAGS]] -v /var/run/docker.sock:/host/var/run/docker.sock -v /dev:/host/dev -v /proc:/host/proc:ro -v /boot:/host/boot:ro -v /lib/modules:/host/lib/modules:ro -v /usr:/host/usr:ro sysdig/agent
```