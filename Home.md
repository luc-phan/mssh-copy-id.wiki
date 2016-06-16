Welcome to the mssh-copy-id wiki!

# Build RPM on Centos 7

```
$ cat /etc/centos-release
CentOS Linux release 7.1.1503 (Core)
```

## Build RPM :

```
$ sudo yum install -y rpm-build
$ git clone https://github.com/luc-phan/mssh-copy-id
$ cd mssh-copy-id
$ python setup.py bdist_rpm
$ ls dist/mssh-copy-id-0.0.1-1.noarch.rpm
dist/mssh-copy-id-0.0.1-1.noarch.rpm
```

## Test RPM :

```
$ cat /etc/centos-release
CentOS Linux release 7.1.1503 (Core)
$ ls mssh-copy-id-0.0.1-1.noarch.rpm
mssh-copy-id-0.0.1-1.noarch.rpm
$ sudo yum install mssh-copy-id-0.0.1-1.noarch.rpm
$ mssh-copy-id
```