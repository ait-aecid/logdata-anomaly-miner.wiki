In contrast to the detectors from the [Getting Started Tutorial](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)) which tell you if something unexpected happens, the MissingMatchPathValueDetector is a convenient way to get informed if something expected did *not* happen, such as a specific type of event with a specific value at a specific path or paths did not show up within a certain time period.

In this tutorial, we use again the same setup as in the [Getting Started Tutorial](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)). So, we are going to parse and process access logs from Apache2, to which we will issue some sorts of requests with wget.

### TL;DR -- What do I learn here?
* Set the AMiner and observed system to a defined state, i.e., clear AMiner’s persistency and clear Apache’s access logs.
* Configure the MissingMatchPathValueDetector, i.e., pick the path `/accesslog/useragent`, set the timing intervals in seconds (`check_interval=5`, `realert_interval=30`) and enable learn mode.
* Start the AMiner, issue some requests with `wget` with the user agent "alice" and let it learn.
* Shutdown AMiner, disable learn mode, start the AMiner again.
* Create a short script which issues GET requests with user agent "alice" in periodic time intervals (smaller than 5 seconds), and a second script which does the same for user agent "bob".
* Kill the "alice script", recognize the alerts (and reoccurring alerts) from the AMiner – telling you that user agent "bob" was spotted, but "alice" expected.
* Extended Version: Let the AMiner learn multiple values, e.g., "alice" and "bob", and alert you when any of these stop to show up.


## Preparation

If you followed the [Getting Started Tutorial](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)) – Great! We pick you up from there. We still use the same log data source (Apache access logs) and the same parser model (ApacheAccessModel). If you are unfamiliar with these, then we recommend you take a look into the [Getting Started Tutorial](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)).

We clean up a bit after our first experiments
* shutdown the AMiner first with `CTRL+C`
* we are making a fresh start to keep this example easy to follow, so clear the persistency: `debian@debian10:~$ sudo rm -rf /var/lib/aminer/*`
* delete the old Apache logs: `debian@debian10:~$ sudo rm -r /var/log/apache2/access.log`
* restart Apache, so that it creates a new empty logfile: `debian@debian10:~$ sudo service apache2 restart`

## Learn values

Next we configure the AMiner by modifying the `config.yml` file. In particular we enable the MissingMatchPathValueDetector and set the AMiner to learn mode. Notice that of course you can combine different detectors and configurations, however, in order to demonstrate the power of this detector, we will just enable this one.

```yaml
LearnMode: true # optional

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
        - type: "MissingMatchPathValueDetector"
          paths: 
            - "/accesslog/useragent"
          check_interval: 5
          realert_interval: 30
```

This detector requires three configuration parameters: the `paths` where to look for values, the interval in which pre-set or learned values need to appear (`check_interval`) and the interval in which the AMiner should alert us about missing token values (`realert_interval`). For example, you could use the AMiner to check for a specific value in `/accesslog/useragent` every 5 seconds and in case the access event with the learned value does not appear it drops an alert message. However, you would not want to be alerted every 5 seconds, but just once, and if the condition of the missing event is still met, you would probably want further alert messages, e.g. every 30 seconds. This is what the `realert_interval` is meant for, which you would usually set much higher than the `check_interval`.

Let’s try this out.

We request a webpage from the Apache webserver with a specific user agent "alice"

```
debian@debian10:~$ wget -qO- -U "alice" http://localhost

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
....
```
This request produces a log entry in the Apache access logs:

```
debian@debian10:~$ sudo cat /var/log/apache2/access.log
::1 - - [18/Jul/2020:19:43:18 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
```

Now, fire up the AMiner and let it learn the specific value of the path `/accesslog/useragent`.

```
debian@debian10:~$ sudo AMiner --Foreground --Config /etc/aminer/config.yml
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: Open should use O_PATH, but not yet available in python
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: No checking for backdoor access via POSIX ACLs, use "getfacl" from "acl" package to check manually.
2020-07-18 19:44:29 New path(es) detected
NewMatchPathDetector: "NewMatchPathDetector0" (1 lines)
  /accesslog: b'::1 - - [18/Jul/2020:19:43:18 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595101398
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'alice'
  /accesslog/sp9: b'"'
['/accesslog', '/accesslog/host', '/accesslog/sp0', '/accesslog/ident', '/accesslog/sp1', '/accesslog/user', '/accesslog/sp2', '/accesslog/time', '/accesslog/sp3', '/accesslog/method', '/accesslog/sp4', '/accesslog/request', '/accesslog/sp5', '/accesslog/version', '/accesslog/sp6', '/accesslog/status', '/accesslog/sp7', '/accesslog/size', '/accesslog/sp8', '/accesslog/useragent', '/accesslog/sp9']
b'::1 - - [18/Jul/2020:19:43:18 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"'
```

After a couple of seconds exit the AMiner with `CTRL+C`. Notice, the NewMatchPathDetector is always enabled by default. As in the [Getting Started Tutorial](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)) we learned now which paths appeared in this single log line. However additionally we also learned unique values of `/accesslog/useragent`.

Let’s check this out:

```
debian@debian10:~$ sudo cat /var/lib/aminer/MissingMatchPathValueDetector/Default
{"string:alice": [1595101469.5656524, 5, 0]}
```

If you are curious, feel free to also check which paths the AMiner has seen in the single access log line:

```
debian@debian10:~$sudo cat /var/lib/aminer/NewMatchPathDetector/Default
["string:/accesslog/size", "string:/accesslog/sp8", "string:/accesslog/version", "string:/accesslog/method", "string:/accesslog/sp2", "string:/accesslog/sp6", "string:/accesslog/host", "string:/accesslog/sp9", "string:/accesslog/sp1", "string:/accesslog/status", "string:/accesslog/ident", "string:/accesslog/sp5", "string:/accesslog/sp0", "string:/accesslog/useragent", "string:/accesslog/sp4", "string:/accesslog", "string:/accesslog/time", "string:/accesslog/user", "string:/accesslog/sp7", "string:/accesslog/request", "string:/accesslog/sp3"]root@debian10:/home/debian/TryItOut#
```

Now disable the learn mode again:

```yaml
LearnMode: false # optional
```

We are now ready for some experiments.

## Detect missing values

To make our lives easier, we create two scripts that periodically send GET requests to the Apache server and thus create some log lines as we experiment. First create a bash script that requests the index page every second with the user agent string "alice":

```bash
#!/bin/bash
while true; do
sleep 1
wget -qO- -U "alice" http://localhost
done
```

Use any text editor, such as vi, to create a file named `getAlice.sh` with the content above. After saving don’t forget to set the execute flag.
```bash
debian@debian10:~$ chmod +x getAlice.sh
```

Then start the script – one request every second is logged to the Apache access logs. Keep it running:
```bash
debian@debian10:~$ ./getAlice.sh
```

Now let’s see what our AMiner does with the new log lines. Start the AMiner in a separate terminal window while the `getAlice.sh` script is running:

```
debian@debian10:~$ sudo AMiner --Foreground --Config /etc/aminer/config.yml
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: Open should use O_PATH, but not yet available in python
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: No checking for backdoor access via POSIX ACLs, use "getfacl" from "acl" package to check manually.
```

NO anomalies. Good! The MissingMatchPathValue detector expects the value "alice" at least every 5 seconds in Apache access log events at the path `accesslog/useragent` – and we give it exactly that.

Keep the AMiner running!

Create another bash script, now with the user agent "bob"... 

```bash
#!/bin/bash
while true; do
sleep 1
wget -qO- -U "bob" http://localhost
done
```

and start it in a separate terminal window:

```bash
debian@debian10:~$ chmod +x getBob.sh
debian@debian10:~$ ./getBob.sh
```

Still no anomalies! Notice, the NewMatchPathValue detector would have notified us by now about a new value "bob", because just "alice" has been learned as user agent. However, we did not enable the NewMatchPathValueDetector. So everything is good.

Let’s check what happens if we stop the `getAlice.sh` script. Press `CTRL+C` in the respective terminal window and switch to the AMiner output terminal:

```
debian@debian10:~$ sudo AMiner --Foreground --Config /etc/aminer/config.yml
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: Open should use O_PATH, but not yet available in python
WARNING: SECURITY: No secure open yet due to missing openat in python!
WARNING: SECURITY: No checking for backdoor access via POSIX ACLs, use "getfacl" from "acl" package to check manually.
2020-07-18 19:58:59 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 0.01177215576171875s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:19:58:59 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595102339
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'bob'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:19:58:59 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
```

Good! Here is our anomaly: `2020-07-18 19:58:59 Interval too large between values`. It further tells us what’s wrong:

```
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 0.01177215576171875s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:19:58:59 +0000] "GET /doesntexist HTTP/1.1" 200 11012 "-" "bob"'
```
It misses the value "alice" in `/accesslog/useragent`. It even tells us how long this is overdue (since the first anomaly is thrown right after the `check_interval` has passed, this is virtually zero) and the detector also tells us what it got instead of "alice", namely "bob".

After the `realert_interval` has passed (remember, we configured 30 seconds in the beginning), we get a further alert (with an overdue time 30 seconds larger as before).

```
2020-07-18 19:59:29 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 30.149030208587646s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:19:59:29 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595102369
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'bob'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:19:59:29 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
```

If we keep it this way, we will receive a new alert every 30 seconds.

```
2020-07-18 19:59:59 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 60.260602712631226s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:19:59:59 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595102399
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'bob'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:19:59:59 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"'
```

In order to satisfy the MissingMatchPathValueDetector we can simply restart the `getAlice.sh` script. No new alerts are generated anymore.

```
debian@debian10:~$ ./getAlice.sh
```

## Total silence

You might ask, what happens if we kill both scripts and no requests are recorded in Apache’s access log at all. Should not the AMiner alert us about the missing requests from useragent "alice"? The short answer is, yes it should, but it doesn't! The detector is designed to investigate each new log line that matches the configured model and check whether the path values therein comply to the path in the AMiner config (`config.yml`) and the learned values in the persistency respectively. However, if there are no new events at all, there is nothing to investigate and therefore no alerting takes place. Keep this in mind!

Kill both scripts by simply pressing `CTRL+C` in the two terminal windows of the `getAlice.sh` and `getBob.sh` scripts and wait for one or two minutes. Check the AMiner output – there is no new output, becaue the detector was not triggered anymore.

Finally, what if we send one further request to Apache and trigger the Aminer’s MissingMatchPathValueDetector?

Try it out:

```bash
debian@debian10:~$ wget -qO- -U "claire" http://localhost
```

We receive an alert notifying us that "alice" is overdue, just as expected. But look closely, we waited for 5 minutes after we stopped both scripts to send the request above, and now the overdue time is 302 seconds. So, the AMiner tells us exactly how long it was missing "alice", it just did not notify us until now because no new events matching the configured model were processed.

```
2020-07-18 20:07:02 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 302.7849085330963s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:20:07:02 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595102822
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'claire'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:20:07:02 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
```

## Learn more than one value

Until now we expected just one particular value "alice". But can we do the same with multiple values? Yes we can.

Let’s tidy up:
* Stop the AMiner (`CTRL+C` in the respective terminal window)
* Clear the persistency of the MissingMatchPathValueDetector: `debian@debian10:~$ sudo rm -rf /var/lib/aminer/MissingMatchPathValueDetector/*` You may keep the learned values of other detectors, such as the NewMatchPathDetector in /var/lib/aminer/NewMatchPathDetector/*
* Clear apache logs: `debian@debian10:~$ sudo rm -r /var/log/apache2/access.log`
* restart Apache, so that it creates a new empty logfile: debian@debian10:~$ sudo service apache2 restart
* set `LearnMode: true` in the config.yml
* start our `getAlice.sh` and `getBob.sh` scripts

Check the Apache logs. We can see requests in one second intervals from both user agents "alice" and "bob":

```
debian@debian10:~$ sudo cat /var/log/apache2/access.log

::1 - - [18/Jul/2020:20:28:37 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:28:38 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
::1 - - [18/Jul/2020:20:28:38 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:28:39 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
::1 - - [18/Jul/2020:20:28:39 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:28:40 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
::1 - - [18/Jul/2020:20:28:40 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:28:41 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
```

Let’s learn these values. So start the AMiner as before and let it run for some seconds. It will recognize the new values "alice" and "bob". If you deleted just the MissingMatchPathValueDetector persistency, but kept the NewMatchPathDetector persistency, you won’t get any alerts about new paths.

Not let’s stop the AMiner (`CTRL+C`) and let’s check what it learned. It recognized the strings "bob" and "alice", and additionally the timestamps when it has last seen these values at the configured path `/accesslog/useragent`:

```
debian@debian10:~$ sudo cat /var/lib/aminer/MissingMatchPathValueDetector/Default
{"string:bob": [1595104503.9216058, 5, 0], "string:alice": [1595104503.9217758, 5, 0]}root@debian10:/home/debian/TryItOut#
```

Disable learn mode in the `config.yml` file and start up the AMiner again. You won’t receive any alerts. The detector expects "alice" **and** "bob" to reappear at least every 5 seconds at the path `/accesslog/useragent`. But kill one of these scripts, and it will alert you about a missing value – either "alice" or "bob".

Finally, create a third script `getClaire.sh` with the user agent "claire" and let it run (Don’t forget to set the execute flag).

```bash
#!/bin/bash
while true; do
sleep 1
wget -qO- -U "claire" http://localhost
done
```

Check the Apache logs. We can see requests in one second intervals from all three user agents "alice", "bob" and "claire":

```
debian@debian10:~$ sudo cat /var/log/apache2/access.log

::1 - - [18/Jul/2020:20:43:09 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:43:09 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"
::1 - - [18/Jul/2020:20:43:10 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
::1 - - [18/Jul/2020:20:43:10 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:43:10 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"
::1 - - [18/Jul/2020:20:43:11 +0000] "GET / HTTP/1.1" 200 11012 "-" "bob"
::1 - - [18/Jul/2020:20:43:11 +0000] "GET / HTTP/1.1" 200 11012 "-" "alice"
::1 - - [18/Jul/2020:20:43:11 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"
```

Stop `getAlice.sh` and `getBob.sh` -– what would you expect? (Notice, we need `getClaire.sh` to trigger the execution of the detector).

```
2020-07-18 20:45:23 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 30.17121195793152s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:20:45:23 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595105123
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'claire'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:20:45:23 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'

2020-07-18 20:45:26 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'bob' overdue 30.188604593276978s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:20:45:26 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595105126
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'claire'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:20:45:26 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
```

We receive two alerts, one for the missing request from "alice", another one for the missing request from "bob". What was the time difference between stopping the alice script and the bob script? 3 seconds – check the time stamps of the alert.

We expect to be realerted every 30 seconds, so here are the next events:

```
2020-07-18 20:45:53 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'alice' overdue 60.27736163139343s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:20:45:53 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595105153
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'claire'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:20:45:53 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'

2020-07-18 20:45:56 Interval too large between values
MissingMatchPathValueDetector: "MissingMatchPathValueDetector1" (1 lines)
    /accesslog/useragent: 'bob' overdue 60.27294206619263s (interval 5)/accesslog: b'::1 - - [18/Jul/2020:20:45:56 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
  /accesslog/host: b'::1'
  /accesslog/sp0: b' '
  /accesslog/ident: b'-'
  /accesslog/sp1: b' '
  /accesslog/user: b'-'
  /accesslog/sp2: b' '
  /accesslog/time: 1595105156
  /accesslog/sp3: b' "'
  /accesslog/method: 0
  /accesslog/sp4: b' '
  /accesslog/request: b'/'
  /accesslog/sp5: b' HTTP/'
  /accesslog/version: b'1.1'
  /accesslog/sp6: b'" '
  /accesslog/status: 200
  /accesslog/sp7: b' '
  /accesslog/size: 11012
  /accesslog/sp8: b' "-" "'
  /accesslog/useragent: b'claire'
  /accesslog/sp9: b'"'
b'::1 - - [18/Jul/2020:20:45:56 +0000] "GET / HTTP/1.1" 200 11012 "-" "claire"'
```

Finally, we showed how to trigger two types of alerts, one for "alice" and one for "bob" being overdue – with the same detector.


## Conclusion
The MissingMatchPathValueDetector is a convenient way to trigger alerts if expected events, in more detail specific values at specific paths, do not occur. Since you might not know what values are "normal" (or rather "typical") for your observed system, you could let the AMiner learn these values. This way you get notified if an expected process did not run, such as a scanning process, a backup process, or a certificate renewal process and the like.

