# WORK IN PROGRESS!

**Please note that this tutorial uses a future release and might not work with the current release of the logdata-anomaly-miner.**

logdata-anomaly-miner(AMiner) allows to create log analysis pipelines to analyze log data streams and detect violations or anomalies in it. It can be run from console, as daemon with e-mail alerting or embedded as library into own programs. It was designed to run the analysis with limited resources and lowest possible permissions to make it suitable for production server use. 

Since the analyis of the log-lines depends on the parser, the configuration of the logdata-anomaly-miner(AMiner) can be a bit overwhelming. This tutorial introduces the AMiner by using a very simple configuration for apache access logs.

## Requirements

We will setup the logdata-anomaly-miner on a fresh installation of ubuntu bionic:

```bash
alice@ubuntu1804:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 18.04.4 LTS
Release:	18.04
Codename:	bionic
```

In this tutorial we want to find anomalies in apache access.logs. So let's install apache2:
```bash
alice@ubuntu1804:~$ sudo apt-get install apache2
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  apache2-bin apache2-data apache2-utils libapr1 libaprutil1 libaprutil1-dbd-sqlite3 libaprutil1-ldap liblua5.2-0 ssl-cert
Suggested packages:
  www-browser apache2-doc apache2-suexec-pristine | apache2-suexec-custom openssl-blacklist
The following NEW packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils libapr1 libaprutil1 libaprutil1-dbd-sqlite3 libaprutil1-ldap liblua5.2-0 ssl-cert
0 upgraded, 10 newly installed, 0 to remove and 3 not upgraded.
Need to get 1,729 kB of archives.
After this operation, 6,986 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
...
...
...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Processing triggers for systemd (237-3ubuntu10.39) ...
Processing triggers for man-db (2.8.3-2ubuntu0.1) ...
Processing triggers for ufw (0.36-0ubuntu0.18.04.1) ...
Processing triggers for ureadahead (0.100.0-21) ...
alice@ubuntu1804:~$
```

We can try to send HTTP-requests to our apache:
```bash
alice@ubuntu1804:~$ wget -qO- http://localhost

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <!--
    Modified from the Debian original for Ubuntu
    Last updated: 2016-11-16
    See: https://launchpad.net/bugs/1288690
  -->
...
...
```

Now we should have at least one line in /var/log/apache2/access.log:

```
alice@ubuntu1804:~$ cat /var/log/apache2/access.log 
::1 - - [08/Apr/2020:17:08:39 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
alice@ubuntu1804:~$ 
```

## Installation

Even though Debian packages exist for the logdata-anomaly-miner, this tutorial works with a simple installation script that utilizes ansible and installs the AMiner from sources.

```bash
alice@ubuntu1804:~$ wget https://raw.githubusercontent.com/ait-aecid/logdata-anomaly-miner/development/scripts/aminer_install.sh
--2020-04-08 16:24:10--  https://raw.githubusercontent.com/ait-aecid/logdata-anomaly-miner/development/scripts/aminer_install.sh
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 151.101.112.133
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|151.101.112.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1532 (1.5K) [text/plain]
Saving to: ‘aminer_install.sh’

aminer_install.sh                               100%[=====================================================================================================>]   1.50K  --.-KB/s    in 0s      

2020-04-08 16:24:11 (4.35 MB/s) - ‘aminer_install.sh’ saved [1532/1532]

alice@ubuntu1804:~$ chmod +x aminer_install.sh
alice@ubuntu1804:~$ ./aminer_install.sh 
[sudo] password for alice: 
Hit:1 http://archive.ubuntu.com/ubuntu bionic InRelease
Get:2 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:5 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [913 kB]
Get:6 http://archive.ubuntu.com/ubuntu bionic-updates/main Translation-en [314 kB]
Fetched 1,479 kB in 1s (1,532 kB/s)                            
Reading package lists... Done
Reading package lists...
Building dependency tree...
Reading state information...
git is already the newest version (1:2.17.1-1ubuntu0.5).
The following additional packages will be installed:
  ieee-data libpython-stdlib libpython2.7-minimal libpython2.7-stdlib python python-asn1crypto python-certifi python-cffi-backend python-chardet python-crypto python-cryptography
  python-enum34 python-httplib2 python-idna python-ipaddress python-jinja2 python-jmespath python-kerberos python-libcloud python-lockfile python-markupsafe python-minimal python-netaddr
  python-openssl python-paramiko python-pkg-resources python-pyasn1 python-requests python-selinux python-simplejson python-six python-urllib3 python-xmltodict python-yaml python2.7
  python2.7-minimal
Suggested packages:
  cowsay sshpass python-doc python-tk python-crypto-doc python-cryptography-doc python-cryptography-vectors python-enum34-doc python-jinja2-doc python-lockfile-doc ipython
  python-netaddr-docs python-openssl-doc python-openssl-dbg python-gssapi python-setuptools python-socks python-ntlm python2.7-doc binutils binfmt-support
Recommended packages:
  python-winrm
The following NEW packages will be installed:
  ansible ieee-data libpython-stdlib libpython2.7-minimal libpython2.7-stdlib python python-asn1crypto python-certifi python-cffi-backend python-chardet python-crypto python-cryptography
  python-enum34 python-httplib2 python-idna python-ipaddress python-jinja2 python-jmespath python-kerberos python-libcloud python-lockfile python-markupsafe python-minimal python-netaddr
  python-openssl python-paramiko python-pkg-resources python-pyasn1 python-requests python-selinux python-simplejson python-six python-urllib3 python-xmltodict python-yaml python2.7
  python2.7-minimal
0 upgraded, 37 newly installed, 0 to remove and 3 not upgraded.
Need to get 12.1 MB of archives.
...
...
...
Unpacking objects: 100% (42/42), done.
 [WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'


PLAY [localhost] *****************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************
ok: [localhost]

TASK [aminer : Include OS specific variables] *****************************************************************************************************************
ok: [localhost] => (item=/tmp/tmp.Y5VvDByLIC/roles/aminer/vars/Debian.yml)

TASK [aminer : Install Packages] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Install Tools] *****************************************************************************************************************
ok: [localhost]

TASK [aminer : Git clone OpenSource-Aminer] *****************************************************************************************************************
skipping: [localhost]

TASK [aminer : Synchronize Aminer-etc] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Synchronize Aminer-etcinit] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Synchronize Aminer-systemd-service] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Synchronize Aminer-libdir] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Synchronize Aminer-docs] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Create aminer-user] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Create var-dir] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Create Aminer-Link] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : Set aminer permissions] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : link python3-yaml] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : link python3-tz] *****************************************************************************************************************
changed: [localhost]

TASK [aminer : link python3] *****************************************************************************************************************
skipping: [localhost]

PLAY RECAP *****************************************************************************************************************
localhost                  : ok=15   changed=12   unreachable=0    failed=0  

alice@ubuntu1804:~$
```
## First very simple configuration

Now let's add a apache parsermodel to the aminer-config:

```bash
alice@ubuntu1804:/etc/aminer/conf-enabled# sudo ln -s /etc/aminer/conf-available/generic/ApacheAccessModel.py /etc/aminer/conf-enabled/
alice@ubuntu1804:/etc/aminer/conf-enabled#
```

In previous versions of logdata-anomaly-miner we had to write the config-files in python. In current versions we can use configurations written in yaml. Now create and edit the file /etc/aminer/config.yml:

```yaml
LearnMode: true # optional

LogResourceList:
        - 'file:///var/log/apache2/access.log'

Parser:
        - id: 'START'
          type: ApacheAccessModel
          name: 'apache'
          args: 'apache'
Input:
        TimestampPath: "/model/accesslog/time"

Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/model/accesslog/status"]
          persistence_id: 'accesslog_status' # optional default: Default

EventHandlers:
        - id: "stpe"
          type: "StreamPrinterEventHandler"
```

If we start AMiner now, it will read the access.log and learn all the parser-paths:

```
root@ubuntu1804:/etc/aminer/conf-enabled# cat /var/log/apache2/access.log 
::1 - - [09/Apr/2020:17:09:06 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
::1 - - [09/Apr/2020:17:09:12 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
root@ubuntu1804:/etc/aminer/conf-enabled# rm -rf /var/lib/aminer/*
root@ubuntu1804:/etc/aminer/conf-enabled# vim /var/log/apache2/access.log 
root@ubuntu1804:/etc/aminer/conf-enabled# AMiner --Foreground --Config /etc/aminer/config.yml
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: Open should use O_PATH, but not yet available in python
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: No checking for backdoor access via POSIX ACLs, use "getfacl" from "acl" package to check manually.
2020-04-09 17:37:43 New path(es) detected
NewMatchPathDetector: "None" (1 lines)
  /accesslog: b'::1 - - [09/Apr/2020:17:09:06 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: (datetime.datetime(2020, 4, 9, 17, 9, 6), 1586452146)
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11229
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'Wget/1.19.4 (linux-gnu)'
  /accesslog/sp9: b'"'
b'::1 - - [09/Apr/2020:17:09:06 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'

^CAMiner: caught signal, shutting down
AMiner: caught signal, shutting down
WARNING: SECURITY: unsafe unlink (unavailable unlinkat/linkat should be used, but       not available in python)
sys:1: ResourceWarning: unclosed <socket.socket fd=5, family=AddressFamily.AF_UNIX, type=SocketKind.SOCK_DGRAM, proto=0>
AMiner: Analysis child process 4591 terminated unexpectedly with signal 0x0
sys:1: ResourceWarning: unclosed <socket.socket fd=4, family=AddressFamily.AF_UNIX, type=2050, proto=0>
```
After we trained the AMiner(with just one single logline) we can now switch off the LearnMode:

```yaml
LearnMode: false # optional

LogResourceList:
        - 'file:///var/log/apache2/access.log'

Parser:
        - id: 'START'
          type: ApacheAccessModel
          name: 'apache'
          args: 'apache'
Input:
        TimestampPath: "/model/accesslog/time"

Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/model/accesslog/status"]
          persistence_id: 'accesslog_status' # optional default: Default

EventHandlers:
        - id: "stpe"
          type: "StreamPrinterEventHandler"
```

