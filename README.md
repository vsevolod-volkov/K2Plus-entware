# Install entware on Creality K2 Plus

First of all you have to root your printer.

Entware installer uses ```wget``` to obtain some required files, however, initially ```wget``` is absent on K2 Plus. So we need to simulate it presence for entware installation purposes only. Later, when entware will be installed, we will install original ```wget``` and remove the dummy one.


## Create dummy wget with python

Create bin subdirectory inside home directory (```/root```):
```bash
mkdir ~/bin
```

Download dummy ```wget``` python application with simple shell script:
```sh
python -c "from six.moves import urllib; urllib.request.urlretrieve('https://github.com/vsevolod-volkov/K2Plus-entware/raw/refs/heads/main/wget', '~/bin/wget')"
```

Make ```wget``` script executable and searchable by shell:
```sh
chmod +x ~/bin/wget
export PATH=$PATH:~/bin
```

## Install entware

Run entware installer:
```sh
wget http://bin.entware.net/armv7sf-k2.6/installer/generic.sh -O - | sh
```

Make ```opkg``` even as other entware binares searchable by shell:
```sh
export PATH=/opt/bin:/opt/sbin:$PATH
```
Optionally may also add that line to you ```~/.profile``` with command:
```sh
test -f ~/.profile || echo '#!/bin/ash' > ~/.profile
chmod + x ~/.profile
echo >> ~/.profile
echo 'export PATH=/opt/bin:/opt/sbin:$PATH' >> ~/.profile
```

Update package database:
```sh
opkg update
```

Install original ```wget``` and remove the dummy one:
```sh
opkg install wget
rm ~/bin/wget
```

Congratulations! You have entware installed!

## Install useful packages

Install SFTP server:
```sh
opkg install openssh-sftp-server
ln -s /opt/libexec/sftp-server /usr/libexec/sftp-server
```

Install git:
```sh
opkg install git-http
opkg install git
ln -s /opt/bin/git /usr/bin/
```
