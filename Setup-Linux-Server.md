# Setting Up RabbitMQ
* From https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-rabbitmq
* `apt-get    update `
* `apt-get -y upgrade`
* `echo "deb http://www.rabbitmq.com/debian/ testing main" >> /etc/apt/sources.list`
* `curl http://www.rabbitmq.com/rabbitmq-signing-key-public.asc | sudo apt-key add -`
* `apt-get update`
* `sudo apt-get install rabbitmq-server`
* uncomment the limit line from `sudo vim /etc/default/rabbitmq-server`
* enable management plugin `sudo rabbitmq-plugins enable rabbitmq_management`
* enable the STOMP plugin `rabbitmq-plugins enable rabbitmq_web_stomp`
* `# To start the service: service rabbitmq-server start`
* `# To stop the service: service rabbitmq-server stop`
* `# To restart the service: service rabbitmq-server restart`
* `# To check the status: service rabbitmq-server status`

# Setting up MongoDB
* Check if ubuntu's version of mongoDB is installed (ubuntu comes with a version of mongodb that's not kosher)
  * `sudo apt list --installed`
* Remove it if nessissary
  * `sudo apt-get purge --auto-remove mongodb`
* Install the mongodb package
  * From `https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/`
  * `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4`
  * `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list`
  * `sudo apt-get update`
  * `sudo apt-get install -y mongodb-org`
* Run MongoDB
  * `sudo service mongod start`
  * verify `[initandlisten] waiting for connections on port 27017` in var/log/mongodb/mongod.log
  * `sudo service mongod stop`, `sudo service mongod restart`
* Run MongoDB queries
  * `mongo --host 127.0.0.1:27017`

# Setting Up Environment Monitoring
* From `http://www.netinstructions.com/how-to-monitor-your-linux-machine/`
* **Install InfluxDB**
  * InfluxDB is used to store all the system data feed to it by `telegraf`, grafana then can process/display metrics from influxDB
  * `wget https://s3.amazonaws.com/influxdb/influxdb_0.10.0-1_amd64.deb`
  * `sudo dpkg -i influxdb_0.10.0-1_amd64.deb`
  * `sudo service influxdb start`
  * To run queries from the command-line `influx`
  * connect in browser on port `8083`
* **Install Grafana**
  * `wget https://grafanarel.s3.amazonaws.com/builds/grafana_2.6.0_amd64.deb`
  * `sudo apt-get update`
  * `sudo apt-get install -y adduser libfontconfig`
  * `sudo dpkg -i grafana_2.6.0_amd64.deb`
  * `sudo service grafana-server start`
  * connect in browser on port `3000`
* **Install Telegraf**
  * `wget http://get.influxdb.org/telegraf/telegraf_0.10.2-1_amd64.deb`
  * `sudo dpkg -i telegraf_0.10.2-1_amd64.deb`
  * generate a telegraf config file and start the telegraf service
    * `telegraf -sample-config -input-filter cpu:mem:swap:net:rabbitmq -output-filter influxdb > telegraf.conf`
    * `telegraf -config telegraf.conf`
* **Connect Grafana to InfluxDB**
  * `[ipaddress]:3000`
  * user/password = admin/admin
  * Data Sources > Add New
  * Name: InfluxDB
  * Check Default
  * Type: InfluxDB 0.9.x
  * Url: http://localhost:8086
  * Database: telegraf
  * user/pass: whatever ... doesn't really matter