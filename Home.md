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

Log search with [Swish-e](https://www.esa.org/tiee/search/html/install.html) with parsing binary test report formats.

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
dir=/home/sergeyb/source/snippets/testres/swish/
cgipat=*
EOF
$
```

- ```swish.conf```
```
$ cat << EOF > swish.conf
IndexDir "/home/sergeyb/avocado/job-results/"
IndexOnly .log .tap .xml .subunit
DefaultContents HTML*
StoreDescription HTML*  200000
MetaNames swishdocpath swishtitle
MetaNames automatic
ReplaceRules remove "/home/sergeyb/avocado"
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