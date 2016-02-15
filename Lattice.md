

1. Spin up a virtual environment
``` bash
wget https://github.com/cloudfoundry-incubator/lattice-release/releases/download/v0.7.0/lattice-bundle-v0.7.0.zip
unzip lattice-bundle-v0.7.0.zip
cd lattice-bundle-v0.7.0/vagrant
vagrant up --provider virtualbox
```

2. Download compatible ltc
``` bash
curl -O http://receptor.local.lattice.cf/v1/sync/linux/ltc
chmod +x ltc
(Windows 의 경우 http://receptor.local.lattice.cf/v1/sync/windows/ltc.exe 에서 다운로드)
```

3. Use the Lattice CLI to target Lattice
``` bash
./ltc target local.lattice.cf
```

4. Lauching and Routing to a Container
``` bash
ltc create lattice-app cloudfoundry/lattice-app
ltc logs lattice-app # Tailing logs
ltc list  #Listing Apps
ltc scale lattice-app 3 # Scaling apps
ltc status lattice-app # Getting app details
ltc visualize # Visualizing containers
ltc remove lattice-app # Delte apps
```

5. Launching Docker image 
  - Redis
``` bash
ltc create redis redis --timeout=5m --memory-mb=256 --tcp-route=6379 --monitor-command="redis-cli --scan"
redis-cli -h 192.168.11.11
```
  - MySQL
``` bash
ltc create mysql mysql --memory-mb 512 --env MYSQL_ROOT_PASSWORD=somesecret --tcp-route 3306:3306
mysql -h"192.168.11.11" -p"somesecret" -u"root"
ltc ssh mysql
```

  - Mongo
``` bash
ltc create mongo mongo --user=root --memory-mb 256 --env LC_ALL=C --ports 27017 --tcp-route 27017:27017 -- /entrypoint.sh --smallfiles
mongo 192.168.11.11:27017
```
