Welcome to the mssh-copy-id wiki!

# Build RPM on Centos 7

```
$ cat /etc/centos-release
CentOS Linux release 7.1.1503 (Core)
```

## Setup development environment

```
$ curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
$ git clone https://github.com/luc-phan/mssh-copy-id
$ cd mssh-copy-id
$ source pyenv.sh
$ pyenv update
$ sudo yum install -y zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel patch
$ sudo yum install -y gcc
$ pyenv install 2.7.5
$ pyenv virtualenv 2.7.5 rpm
```

## Build RPM :

```
$ pyenv activate rpm
$ sudo yum install -y rpm-build
$ python setup.py bdist_rpm
$ ls dist/mssh-copy-id-0.0.1-1.noarch.rpm
dist/mssh-copy-id-0.0.1-1.noarch.rpm
```