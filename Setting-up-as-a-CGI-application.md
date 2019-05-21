## Setting up as a CGI application

### thttpd

- ```thttpd.conf```:
```
host=127.0.0.1
port=8080
user=sergeyb
dir=/home/sergeyb/backup_sdb/testres
cgipat=*.cgi
```
- ```testres.cgi```:
```shell
#!/bin/sh

PWD=$(pwd)
exec src/testres -s $PWD/samples/
```

### OpenBSD httpd

- ```httpd.conf```

```
```