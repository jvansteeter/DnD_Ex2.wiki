# Setting Up RabbitMQ
* From https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-rabbitmq
* `apt-get    update `
* `apt-get -y upgrade`
* `echo "deb http://www.rabbitmq.com/debian/ testing main" >> /etc/apt/sources.list`
* `curl http://www.rabbitmq.com/rabbitmq-signing-key-public.asc | sudo apt-key add -`
* `apt-get update`
* `sudo apt-get install rabbitmq-server`
* uncomment the limit line from `sudo nano /etc/default/rabbitmq-server`
* enable management plugin `sudo rabbitmq-plugins enable rabbitmq_management`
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