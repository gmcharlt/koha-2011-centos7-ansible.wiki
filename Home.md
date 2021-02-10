TODO

* set up rabbitmq to start
  * needs `rabbitmq-plugins enable rabbitmq_stomp`
  * needs SELinux rule to allow it to listen on port 61613
* sort out logging permissions
* sort out desired Apache user to run as
* enable innodb_file_per_table for the database
* Plackify it
* do more work to identify modules that can be installed from packages
