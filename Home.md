Welcome to the testres wiki!

## Setting up CGI application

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
exec src/testres -s samples/
```

### OpenBSD httpd

- ```httpd.conf```

```
```

## Setting up Swish-e

ELK (ElasticSearch, LogStash, Kibana) is a popular stack of application for log analyzing. But for personal use it is huge. As an alternative it is more convenient to use more lightweight like [```elsa```](https://github.com/mcholste/elsa) based on Sphinx or [Swish-e](https://www.esa.org/tiee/search/html/install.html). Both applications parse documents and store index in database. But by default only text formats are supported. We can extent support for binary test report formats (like ```SubUnit v2```) with using ```testres```.

```
$ cd $HOME/logs/
$ cp /usr/share/doc/swish-e/examples/swish.cgi .
$ swish-e -w install -m 1
$ swish-e -c swish.conf
```

- ```thttpd.conf```
```
$ cat << EOF > thttpd.conf
host=127.0.0.1
port=8080
user=sergeyb
dir=/home/sergeyb/logs/
cgipat=*
EOF
$
```

- ```swish.conf```
```
$ cat << EOF > swish.conf
IndexDir "/home/sergeyb/logs/"
IndexOnly .log .tap .xml .subunit
DefaultContents HTML*
StoreDescription HTML*  200000
MetaNames swishdocpath swishtitle
MetaNames automatic
ReplaceRules remove "/home/sergeyb/logs"
Filefilter  ".subunit"  "testres -s %p"
Filefilter  ".xml"     "testres -s %p"
EOF
$
```

- running thttpd:
```
$ thttpd -D -C thttpd.conf
$ curl -I http://127.0.0.1:8080/swish.cgi
```