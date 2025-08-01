# Install entware on Creality K2 Plus

First of all you have to root your printer.

Entware installer uses ```wget``` to obtain some required files, however, initially ```wget``` is absent on K2 Plus. So we need to simulate it presence for entware installation purposes only. Later, when entware will be installed, we will install original ```wget``` and remove the dummy one.


## Create dummy wget with python

Create bin subdirectory inside home directory (```/root```):
```bash
mkdir ~/bin
```

Create ```wget``` python script with simple shell script:
```sh
cat > ~/bin/wget <<END
#!/usr/bin/python
from six.moves import urllib
import argparse
from urllib.parse import urlparse, parse_qs
parser = argparse. ArgumentParser(prog='wget', description='wget dummy')
parser.add_argument('url')
parser.add_argument('-O', nargs=1, help='Output file name. Default: STDOUT')
parser.add_argument('-q', '--quiet', action='store_true')
args = parser.parse_args()
if args.O == None:
    parsed_url = urlparse(args. url)
    segments = parsed_url.path.rsplit('/', 1)
    if len(segments) == 2:
        filename = segments[1]
    else:
        filename = parsed_url.path
elif args.O == ['-']:
    filename = None
else:
    filename = args.O[0]

result = urllib.request.urlretrieve(args.url, filename)

if filename == None:
    print(open(result[0], 'r').read())
END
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
