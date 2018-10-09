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
  * `sudo apt list -installed`
* Remove it if nessissary
  * `sudo apt-get purge --auto-remove mongodb`