## For Windows
* Install Erlang version 20.3 for Windows
  * http://www.erlang.org/downloads/20.3
  * **NOTE:** Erlang installer must be run as an administrator for certain registry keys to be created
* Install RabbitMQ for Windows
  * https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.7.6/rabbitmq-server-3.7.6.exe
* Create Environment Variable
  * RABBITMQ_SERVER = C:\Program Files\RabbitMQ Server\rabbitmq_server-3.7.5
* Add RabbitMQ \sbin folder to your path
  * %RABBITMQ_SERVER%\sbin
* Install the Management and Web Stomp plugins
  * `rabbitmq-plugins enable rabbitmq_management`
  * `rabbitmq-plugins enable rabbitmq_web_stomp`

## Running RabbitMQ
RabbitMQ can run as a service or a server (though I don't know the difference).  Sometimes on Windows one doesn't work and you need to try to the other.
* `rabbitmq-service stop`
* `rabbitmq-service start`
* `rabbitmq-server`

## Access the Management Web UI
* http://localhost:15672

# For Server Setup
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
