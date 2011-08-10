While reading the book “Nagios: system and Network Monitoring” by Wolfgang Barth, I thought it will be a good idea to write a Ruby based Object Oriented System and Network Monitoring tool similar to Nagios.

So I started writing such a tool. Since it was inspired by Nagios, I will call it Ragios (Ruby Agios) aka Saint Ruby since Agios is Saint in Greek.

This is all just for fun and educational purposes.

Ragios could be used to monitor any type of system including servers, workstations, switches, routers, system services and applications, locally or over a network. The system admin can define the tests he wants to run on the system or re-use tests written by other developers. The tests run periodically on the system. When a test fails the admin receives an email or SMS alert from Ragios. Everything is written in ruby, the configuration settings are all in ruby syntax. The Ragios system itself is written in ruby.


Requirements
Ragios v0.5.0 requires Ruby 1.9.2 or higher.

[[Installation]]

Ragios:
  Usage 

  Notifications

  Status Reports

  Adding Failure Recovery Code to Monitors

  Ragios Plugin System

[Ragios Users Guide](https://github.com/obi-a/Ragios/blob/master/README.rdoc)


 
[Ragios Hackers Guide](http://obi-akubue.org/?page_id=894)

