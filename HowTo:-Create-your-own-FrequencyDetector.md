The following tutorial assumes that you are familiar with the overall principles of aminer component development. If this is the first time you develop aminer code, you may want to start with the [HowTo: Create your own SequenceDetector](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/HowTo:-Create-your-own-SequenceDetector) wiki page that contains detailed explanations on the steps that are required to set up a new detector. 

Log events usually occur with in certain patterns. In many types of systems, especially those where mostly autonomous processes and few human actors are present, log events are expected to occur with more or less steady regularity. This means that we can count how often certain events appear in a specific time interval, and expect that in any interval of the same size a similar amount of log lines corresponding to that event type will occur. If at some point the number of these log lines increase or decrease drastically, we have to assume that something in the system has changed - an anomaly has occured. The FrequencyDetector outlined in this wiki is capable of performing this detection task automatically.

Consider the following Apache Access logs.

```
192.168.10.190 - - [29/Feb/2020:15:00:00 +0000] "GET /services/portal/ HTTP/1.1" 200 7499 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:00:25 +0000] "GET /nag/ HTTP/1.1" 200 8891 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:00:55 +0000] "POST /nag/task/save.php HTTP/1.1" 200 5220 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:01:12 +0000] "GET /services/portal/ HTTP/1.1" 200 1211 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:01:36 +0000] "GET /kronolith/ HTTP/1.1" 200 24703 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:01:43 +0000] "GET /services/portal/ HTTP/1.1" 200 3456 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:02:29 +0000] "GET /services/portal/ HTTP/1.1" 200 4526 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:01 +0000] "GET /nag/ HTTP/1.1" 200 1131 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:10 +0000] "POST /nag/task/save.php HTTP/1.1" 200 8754 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:48 +0000] "GET /services/portal/ HTTP/1.1" 200 1211 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:53 +0000] "GET /kronolith/ HTTP/1.1" 200 3452 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:04:17 +0000] "GET /nag/ HTTP/1.1" 200 25623 "-" "-"
```