The aminer (logdata-anomaly-miner) allows to create log analysis pipelines to analyze log data streams and detect violations or anomalies in it. It can be run from console, as daemon with e-mail alerting or embedded as library into own programs. It was designed to run analysis with limited resources and lowest possible permissions to make it suitable for production server use. 

Since analysis of log lines depends on the parser, the configuration of the aminer can be a bit overwhelming. This tutorial introduces the aminer by using a very simple configuration for apache access logs.

## Requirements

We will setup the aminer  on a fresh installation of Ubuntu Bionic:

```bash
alice@ubuntu1804:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 18.04.5 LTS
Release:	18.04
Codename:	bionic
```

In this tutorial we want to find anomalies in Apache access.logs. So let's install apache2:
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

We can try to send HTTP-requests to our Apache:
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
alice@ubuntu1804:~$ sudo cat /var/log/apache2/access.log 
::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
alice@ubuntu1804:~$ 
```

## Installation

Even though Debian packages exist for the aminer, this tutorial works with a simple installation script that utilizes Ansible and installs the aminer from sources.

```bash
alice@ubuntu1804:~$ wget https://raw.githubusercontent.com/ait-aecid/logdata-anomaly-miner/main/scripts/aminer_install.sh
--2020-11-05 12:46:10--  https://raw.githubusercontent.com/ait-aecid/logdata-anomaly-miner/main/scripts/aminer_install.sh
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 151.101.112.133
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|151.101.112.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1532 (1.5K) [text/plain]
Saving to: ‘aminer_install.sh’

aminer_install.sh                               100%[=====================================================================================================>]   1.50K  --.-KB/s    in 0s      

2020-11-05 12:46:11 (4.35 MB/s) - ‘aminer_install.sh’ saved [1532/1532]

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

PLAY RECAP *****************************************************************************************************************
localhost                  : ok=15   changed=12   unreachable=0    failed=0  

alice@ubuntu1804:~$
```
## First very simple configuration

Now let us add an Apache parsermodel to the aminer-config:

```bash
alice@ubuntu1804:/etc/aminer/conf-enabled# sudo ln -s /etc/aminer/conf-available/generic/ApacheAccessModel.py /etc/aminer/conf-enabled/
alice@ubuntu1804:/etc/aminer/conf-enabled#
```

In previous versions of the aminer we had to write the config-files in python. In current versions we can use configurations written in yaml. Now create and edit the file /etc/aminer/config.yml:

```yaml
LearnMode: True # optional

LogResourceList:
        - 'file:///var/log/apache2/access.log'

Parser:
        - id: 'START'
          start: True
          type: ApacheAccessModel
          name: 'apache'

Input:
        timestamp_paths: "/accesslog/time"

Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/accesslog/status"]

EventHandlers:
        - id: "stpe"
          type: "StreamPrinterEventHandler"
```

If we start the aminer now, it will read the access.log and learn all the parser-paths. 
(Please note that you can terminate the aminer with CTRL+c)

```
alice@ubuntu1804:/etc/aminer/conf-enabled# sudo cat /var/log/apache2/access.log 
::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
alice@ubuntu1804:/etc/aminer/conf-enabled# sudo rm -rf /var/lib/aminer/*
alice@ubuntu1804:/etc/aminer/conf-enabled# sudo aminer --config /etc/aminer/config.yml
WARNING: SECURITY: Open should use O_PATH, but not yet available in python
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: No checking for backdoor access via POSIX ACLs, use "getfacl" from "acl" package to check manually.
2020-11-05 12:47:34 New path(es) detected
NewMatchPathDetector: "NewMatchPathDetector0" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:36:28 +0000]'
    /accesslog/time_model/time: 1604579788
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
['/accesslog', '/accesslog/host', '/accesslog/sp0', '/accesslog/ident', '/accesslog/sp1', '/accesslog/user', '/accesslog/sp2', '/accesslog/time_model', '/accesslog/sp3', '/accesslog/method', '/accesslog/sp4', '/accesslog/request', '/accesslog/sp5', '/accesslog/version', '/accesslog/sp6', '/accesslog/status', '/accesslog/sp7', '/accesslog/size', '/accesslog/sp8', '/accesslog/useragent', '/accesslog/sp9', '/accesslog/time_model/time', '/accesslog/time_model/sign', '/accesslog/time_model/tz', '/accesslog/time_model/bracket']
b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'

2020-11-05 12:47:34 New value(s) detected
NewMatchPathValueDetector: "NewMatchPathValueDetector1" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:36:28 +0000]'
    /accesslog/time_model/time: 1604579788
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
{'/accesslog/status': 200}
b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
```
After we trained the aminer (with just one single log line) we can now switch off the "LearnMode":

```yaml
LearnMode: False

LogResourceList:
        - 'file:///var/log/apache2/access.log'

Parser:
        - id: 'START'
          start: True
          type: ApacheAccessModel
          name: 'apache'

Input:
        timestamp_paths: "/accesslog/time"

Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/accesslog/status"]

EventHandlers:
        - id: "stpe"
          type: "StreamPrinterEventHandler"
```

Next we will simply generate an anomaly. In order to do that, we have to understand the "Analysis"-section of the config file:
```yaml
Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/accesslog/status"]
```

We use the "NewMatchPathValueDetector" at the path /accesslog/status. This detector will take action as soon as we create a log
that holds a different value at the given path (/accesslog/status) as it was trained. 

So, how do we know which path to take? For this we inspect our parser-model. We can find out which parser-model we use by having a look into the configuration file:

```yaml
Parser:
        - id: 'START'
          start: True
          type: ApacheAccessModel
          name: 'apache'
```

It seems that we configured the "ApacheAccessModel". This is a custom model that we can find in /etc/aminer/conf-enabled/ApacheAccessModel.py:

```python
"""This module defines a parser for apache2 access.log."""

from aminer.parsing.DateTimeModelElement import DateTimeModelElement
from aminer.parsing.DecimalIntegerValueModelElement import DecimalIntegerValueModelElement
from aminer.parsing.FixedDataModelElement import FixedDataModelElement
from aminer.parsing.SequenceModelElement import SequenceModelElement
from aminer.parsing.VariableByteDataModelElement import VariableByteDataModelElement
from aminer.parsing.AnyByteDataModelElement import AnyByteDataModelElement
from aminer.parsing.FixedWordlistDataModelElement import FixedWordlistDataModelElement

def get_model():

  new_time_model = SequenceModelElement('time_model', [
        DateTimeModelElement('time', b'[%d/%b/%Y:%H:%M:%S '),
        FixedWordlistDataModelElement('sign', [b'+', b'-']),
        DecimalIntegerValueModelElement('tz'),
        FixedDataModelElement('bracket', b']')])
  host_name_model = VariableByteDataModelElement('host', b'-.01234567890abcdefghijklmnopqrstuvwxyz:')
  identity_model = VariableByteDataModelElement('ident', b'-.01234567890abcdefghijklmnopqrstuvwxyz:')
  user_name_model = VariableByteDataModelElement('user', b'0123456789abcdefghijklmnopqrstuvwxyz.-')
  request_method_model = FixedWordlistDataModelElement('method', [b'GET', b'POST', b'PUT', b'HEAD', b'DELETE', b'CONNECT', b'OPTIONS', b'TRACE', b'PATCH'])
  request_model = VariableByteDataModelElement('request', b'0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-/()[]{}!$%&=<?*+')
  version_model = VariableByteDataModelElement('version', b'0123456789.')
  status_code_model = DecimalIntegerValueModelElement('status')
  size_model = DecimalIntegerValueModelElement('size')
  user_agent_model = VariableByteDataModelElement('useragent', b'0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-/()[]{}!$%&=<?*+ ')

  whitespace_str = b' '
  model = SequenceModelElement('accesslog', [
      host_name_model,
      FixedDataModelElement('sp0', whitespace_str),
      identity_model,
      FixedDataModelElement('sp1', whitespace_str),
      user_name_model,
      FixedDataModelElement('sp2', whitespace_str),
      new_time_model,
      FixedDataModelElement('sp3', b' "'),
      request_method_model,
      FixedDataModelElement('sp4', whitespace_str),
      request_model,
      FixedDataModelElement('sp5', b' HTTP/'),
      version_model,
      FixedDataModelElement('sp6', b'" '),
      status_code_model,
      FixedDataModelElement('sp7', whitespace_str),
      size_model,
      FixedDataModelElement('sp8', b' "-" "'),
      user_agent_model,
      FixedDataModelElement('sp9', b'"')
      ])
  return model
```

Even though this is python code, it is quite simple to understand. The first element of the model is a SequenceModelElement with the name 'accesslog':
```
model = SequenceModelElement('accesslog', [
```
The SequenceModelElement is a container that holds other model elements. This sequence describes the log line of the access.log. Let us have a look at the access.log:
```
::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
```
Now we compare this log line with the output of the aminer:

```
  /accesslog: b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:36:28 +0000]'
    /accesslog/time_model/time: 1604579788
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
{'/accesslog/status': 200}
```

As we can see, the aminer parses the log line accordingly to the parser-model. Nothing is unparsed. Every value of the log line fits into the parser-model. We can also see that the path to the HTTP-status with the value "200" is *"/accesslog/status"*. The aminer learned that "/acesslog/status" has to be "200". We learned only on a single log line. So, any other value than 200 would be an anomaly. We can create a log line with a different HTTP-status by requesting a page that does not exist:

```
alice@ubuntu1804:~$ wget -qO- http://localhost/doesntexist
alice@ubuntu1804:~# sudo cat /var/log/apache2/access.log 
::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"
```

Make sure that the "LearnMode" is set to "False" in /etc/aminer/config.yml and fire up aminer again:

```
alice@ubuntu1804:~# sudo aminer --config /etc/aminer/config.yml
2020-11-05 12:56:35 New value(s) detected
NewMatchPathValueDetector: "NewMatchPathValueDetector1" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:55:21 +0000]'
    /accesslog/time_model/time: 1604580921
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/doesntexist'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 404
  /accesslog/sp7: b' '
  /accesslog/size: 488
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'Wget/1.19.4 (linux-gnu)'
  /accesslog/sp9: b'"'
{'/accesslog/status': 404}
b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
```

The aminer output shows that a new value was detected using the "NewMatchPathValueDetector" and that */accesslog/status* holds now the value "404". Since we restarted the aminer after we turned off the "LearnMode", the aminer iterated through all log lines and ignored everything that has already been learned. 

**Great! We detected our first anomaly.**

## Detecting anomalies in combinations of different log line fields

Before we start we will generate two more loglines with different user-agent strings:

```
alice@ubuntu1804:~$ wget --user-agent="Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0" -qO- http://localhost
alice@ubuntu1804:~$ wget --user-agent="Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5" -qO- http://localhost
```

In the previous section we simply detected anomalies when the HTTP-status of the log line changed. We used the "NewMatchPathValueDetector" for that. Another very powerful detector is the "NewMatchPathValueComboDetector". This analysis-module detects anomalies that occur in combinations of log line fields. In order to make that more clear, lets have a look at the following log lines:

```
::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"
::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"
::1 - - [05/Nov/2020:13:00:22 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0"
::1 - - [05/Nov/2020:13:00:45 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5"
```

For this example we are going to inspect the HTTP-method, the path and the user-agent. In all three lines we have the "GET" method. In 3 lines we have "/" as path and in one we have "doesntexist" in the path. For the user-agent we have two identical "wget" and two Firefox with different platforms (Linux and Mac). If we learn those lines, every other combination of those three fields will be an anomaly. Let us create a config first:

```yaml
LearnMode: True # optional

LogResourceList:
        - 'file:///var/log/apache2/access.log'

Parser:
        - id: 'START'
          start: True
          type: ApacheAccessModel
          name: 'apache'
Input:
        timestamp_paths: "/accesslog/time"
        verbose: False # use this to debug your parser-model

Analysis:
        - type: "NewMatchPathValueDetector"
          paths: ["/accesslog/status"]
        - type: "NewMatchPathValueComboDetector"
          paths: ["/accesslog/method","/accesslog/request","/accesslog/useragent"]

EventHandlers:
        - id: "stpe"
          type: "StreamPrinterEventHandler"

```

We kept the "NewMatchPathValueDetector" from the previous section to illustrate the use of many different detectors. The "NewMatchPathValueComboDetector" has to be configured with all the paths to monitor. In the previous section we already learned about the output of the aminer and how to find out the paths of a parser-model. Before we start the aminer, we will delete the persistence files (because we still have them from the previous example):

```
alice@ubuntu1804:/etc/aminer/conf-enabled$ sudo rm -rf /var/lib/aminer/*
```

After we cleaned up the persistence files of the aminer, we can start to learn:

```
alice@ubuntu1804:~$ sudo aminer --config /etc/aminer/config.yml
2020-11-05 13:08:26 New value combination(s) detected
NewMatchPathValueComboDetector: "NewMatchPathValueComboDetector2" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:36:28 +0000]'
    /accesslog/time_model/time: 1604579788
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
(0, b'/', b'Wget/1.19.4 (linux-gnu)')
b'::1 - - [05/Nov/2020:12:36:28 +0000] "GET / HTTP/1.1" 200 11229 "-" "Wget/1.19.4 (linux-gnu)"'

2020-11-05 13:08:26 New value(s) detected
NewMatchPathValueDetector: "NewMatchPathValueDetector1" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:55:21 +0000]'
    /accesslog/time_model/time: 1604580921
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/doesntexist'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 404
  /accesslog/sp7: b' '
  /accesslog/size: 488
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'Wget/1.19.4 (linux-gnu)'
  /accesslog/sp9: b'"'
{'/accesslog/status': 404}
b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'

2020-11-05 13:08:26 New value combination(s) detected
NewMatchPathValueComboDetector: "NewMatchPathValueComboDetector2" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:12:55:21 +0000]'
    /accesslog/time_model/time: 1604580921
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/doesntexist'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 404
  /accesslog/sp7: b' '
  /accesslog/size: 488
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'Wget/1.19.4 (linux-gnu)'
  /accesslog/sp9: b'"'
(0, b'/doesntexist', b'Wget/1.19.4 (linux-gnu)')
b'::1 - - [05/Nov/2020:12:55:21 +0000] "GET /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'

2020-11-05 13:08:26 New value combination(s) detected
NewMatchPathValueComboDetector: "NewMatchPathValueComboDetector2" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:13:00:22 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:13:00:22 +0000]'
    /accesslog/time_model/time: 1604581222
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
  /accesslog/useragent: b'Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0'
  /accesslog/sp9: b'"'
(0, b'/', b'Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0')
b'::1 - - [05/Nov/2020:13:00:22 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (X11; Linux x86_64; rv:74.0) Gecko/20100101 Firefox/74.0"'

2020-11-05 13:08:26 New value combination(s) detected
NewMatchPathValueComboDetector: "NewMatchPathValueComboDetector2" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:13:00:45 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:13:00:45 +0000]'
    /accesslog/time_model/time: 1604581245
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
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
  /accesslog/useragent: b'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5'
  /accesslog/sp9: b'"'
(0, b'/', b'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5')
b'::1 - - [05/Nov/2020:13:00:45 +0000] "GET / HTTP/1.1" 200 11229 "-" "Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5"'
```

Please note that this time we trained the aminer that "/doesntexist" has status-code "404". It will not detect this as an anomaly anymore.
So let us stop the training mode by entering "CTRL + c" to terminate the aminer and then edit /etc/aminer/config.yml to turn off the ``LearnMode'':

```
LearnMode: False # optional
```

Now let us fire up the aminer:

```
alice@ubuntu1804:~$ sudo aminer --config /etc/aminer/config.yml
```

Just to verify, we will try to access "/doesnotexist" like we did in the previous section in another terminal session:

```
alice@ubuntu1804:~$ wget -qO- http://localhost/doesntexist
```

In the aminer session, no anomalies were detected. **Perfect!**

Now let's try to change the HTTP-method to POST:

```
alice@ubuntu1804:~$ wget -qO- --method=POST http://localhost/doesntexist
```

This time the aminer reported an anomaly:

```
alice@ubuntu1804:~$ sudo aminer --config /etc/aminer/config.yml
2020-11-05 13:11:58 New value combination(s) detected
NewMatchPathValueComboDetector: "NewMatchPathValueComboDetector2" (1 lines)
  /accesslog: b'::1 - - [05/Nov/2020:13:11:57 +0000] "POST /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time_model: b'[05/Nov/2020:13:11:57 +0000]'
    /accesslog/time_model/time: 1604581917
    /accesslog/time_model/sign: 0
    /accesslog/time_model/tz: 0
    /accesslog/time_model/bracket: b']'
  /accesslog/sp3: b' "'
  /accesslog/method: 1
  /accesslog/sp4: b' '
  /accesslog/request: b'/doesntexist'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 404
  /accesslog/sp7: b' '
  /accesslog/size: 488
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'Wget/1.19.4 (linux-gnu)'
  /accesslog/sp9: b'"'
(1, b'/doesntexist', b'Wget/1.19.4 (linux-gnu)')
b'::1 - - [05/Nov/2020:13:11:57 +0000] "POST /doesntexist HTTP/1.1" 404 488 "-" "Wget/1.19.4 (linux-gnu)"'
```
The combination of "method/path/user-agent" is different this time, because we used the POST-method. For the showcase we just used a very simple example, but I am sure that this example could give some ideas of how to use this detector practically.

## What's next?

This tutorial showed how to install and configure the aminer in order to detect anomalies in logfiles. Even though the aminer ships with different parser-models, it might be necessary for some use-cases to write custom parser-models or use different analysis modules. Feel free to have a look at the following resources to dig deeper:

* (https://github.com/ait-aecid/logdata-anomaly-miner/tree/main/source/root/etc/aminer/conf-available/generic)
* (https://github.com/ait-aecid/logdata-anomaly-miner/tree/main/source/root/usr/share/doc/logdata-anomaly-miner/aminer)
