ITS hosts our virtual server(s). If you're a member of kgrid-developers@umich.edu you should be able t
o access the service administrative dashboard at [My Services & Subscriptions](https://services.it.umich.edu/itservicesportal/myservices). The server is located at https://kgrid-test.miserver.it.umich.edu. It's a public url, so you should be able to get to it from anywhere.

Server Name: kgrid-test.miserver.it.umich.edu

Assigned IP Address: 141.211.217.205
### Apache Configuration
https://github.com/kgrid/kgrid-config/tree/master/kgrid-test/httpd

### How Do I

1. _Get to Docker instances_
`cd /usr/local/miserver/kgrid/kgrid-instances`

1. _Find out where disk space is being used_
`df`
`sudo du -h --max-depth=1`

1. _Clean http logs_
`sudo find /var/log/httpd -type f -mtime +10 -delete`