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

## Start and Stopping the RabbitMQ Service
* `rabbitmq-service stop`
* `rabbitmq-service start`

## Access the Management Web UI
* http://localhost:15672
