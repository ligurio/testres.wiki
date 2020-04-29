## Setting up as a CGI application

### thttpd

- Config: ```thttpd.conf```:
```
host=127.0.0.1
port=8080
user=sergeyb
dir=/home/sergeyb/backup_sdb/testres
cgipat=*.cgi
```
- Config: ```testres.cgi```:
```shell
#!/bin/sh

PWD=$(pwd)
exec src/testres -s $PWD/samples/
```

- Run: `$ thttpd -C thttpd.conf -p 8080 -c *.cgi -d .`

### OpenBSD httpd

- Start the httpd(8) and slowcgi(8) servers after configuring the related server section in httpd.conf(5). For example:
```
ext_addr="0.0.0.0"

server "reports.bronevichok.ru" {
	listen on $ext_addr port 80
	location "/cgi-bin/*" {
		fastcgi
		root ""
	}
}
```