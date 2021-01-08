# This page is under development

This wiki details the development of a custom detector for the aminer. In particular, we will create a detector that learns sequences of values occurring in particular positions (token) of log events during the training phase. Then, the detector recognizes all new value sequences in a subsequent detection phase. This technique is based on the STIDE (sequence time-delay embedding) as proposed by Forrest et al [1]. 

Let's start with an example that we can also use for testing our detector. Create and open a new file with the commands

```bash
root@user-1:/home/ubuntu/git# touch access.log
root@user-1:/home/ubuntu/git# vim access.log
```

And copy the following Apache Access log lines into the file:

```
192.168.10.190 - - [29/Feb/2020:13:58:32 +0000] "GET /services/portal/ HTTP/1.1" 200 7499 "-" "-"
192.168.10.190 - - [29/Feb/2020:13:58:47 +0000] "GET /nag/ HTTP/1.1" 200 8891 "-" "-"
192.168.10.190 - - [29/Feb/2020:13:58:55 +0000] "POST /nag/task/save.php HTTP/1.1" 200 5220 "-" "-"
192.168.10.190 - - [29/Feb/2020:14:00:12 +0000] "GET /services/portal/ HTTP/1.1" 200 1211 "-" "-"
192.168.10.190 - - [29/Feb/2020:14:02:08 +0000] "GET /kronolith/ HTTP/1.1" 200 24703 "-" "-"
192.168.10.190 - - [29/Feb/2020:14:05:11 +0000] "GET /services/portal/ HTTP/1.1" 200 3456 "-" "-"
192.168.10.190 - - [29/Feb/2020:14:05:25 +0000] "GET /nag/ HTTP/1.1" 200 1131 "-" "-"
192.168.10.190 - - [29/Feb/2020:14:05:57 +0000] "POST /nag/task/save.php HTTP/1.1" 200 8754 "-" "-"
```

Apache Access logs document which pages were requested from a web server. In this case, the lines resemble the logs of a server that hosts a mail platform that comprises a calendar (kronolith) as well as a task list (nag). Usually, users move from one page to another in particular paths, rather than at random. This is visible in the logs, for example, the user is first at the main page (/services/portal/), then moves to the page for managing the tasks (/nag/), and finally creates a new task (/nag/task/save.php). It is unlikely that a new task is created right after the user is on any page other than the task overview, e.g., a user that is currently writing a mail is unlikely to create a new task from that view (assuming that this is not supported by the platform). 

Notice that in the example above, the user repeats the page sequence (1) /services/portal/, (2) /nag/, (3) /nag/task/save.php twice. It makes sense to split the overall sequence into smaller chunks to avoid overfitting during learning, i.e., to avoid creating overly specific sequences and instead learn more generally valid sequences, such as moving from the portal to the task list and create a new task. For a subsequence length of 3, the following subsequences are derived from the example above: (1) ["/services/portal/", "/nag/", "/nag/task/save.php"], (2) ["/nag/", "/nag/task/save.php", "/services/portal/"], (3) ["/nag/task/save.php", "/services/portal/", "/kronolith/"], (4) ["/services/portal/", "/kronolith/", "/services/portal/"], (5) ["/kronolith/", "/services/portal/", "/nag/"]. Note that subsequences that repeat are only stored a single time. Assuming that all these subsequences were observed during normal behavior, all newly occurring subsequences can be flagged as anomalous and potentially malicious. Obviously, the training data should be much bigger to actually reflect all possible movements between pages that users usually perform.

Let's realize this detection method as an aminer detector. First, make sure that you are familiar with the aminer installation as outlined in the [Getting Started](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)). For this tutorial, we assume that aminer V2.2.0 is used:

```bash
root@user-1:/home/ubuntu/git# aminer -v
   (Austrian Institute of Technology)
       (https://aecid.ait.ac.at)
            Version: 2.2.0
```

Get the aminer installation script and set the permissions using the commands

```bash
root@user-1:/home/ubuntu# wget https://raw.githubusercontent.com/ait-aecid/logdata-anomaly-miner/master/scripts/aminer_install.sh
root@user-1:/home/ubuntu# chmod +x aminer_install.sh
```

One possibility to extend the aminer is to install the aminer as outlined in the Getting started and work directly in the sources located at /usr/lib/logdata-anomaly-miner/. However, this is not recommended. Instead, execute the installation script but pass a parameter for the source directory path as follows:

```bash
root@user-1:/home/ubuntu# ./aminer_install.sh "https://github.com/ait-aecid/logdata-anomaly-miner.git" "/home/ubuntu/aminer"
```

You will now find the aminer sources in /home/ubuntu/aminer/source/root/usr/lib/logdata-anomaly-miner. Every time you change something in these sources, reinstall the aminer with the following commands:

```bash
root@user-1:/home/ubuntu# cd /home/ubuntu/aminer
root@user-1:/home/ubuntu/aminer# sudo ansible-playbook playbook.yml
```

This will install the aminer from the sources located in /home/ubuntu/aminer. Now make sure that the aminer runs as expected. We will use the same parsing model as in the Getting Started:

```bash
root@user-1:/home/ubuntu# sudo ln -s /etc/aminer/conf-available/generic/ApacheAccessModel.py /etc/aminer/conf-enabled/
```

And we also use the same configuration as in the Getting Started. Create and edit the file /etc/aminer/config.yml and insert the following code:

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

[1] S. Forrest, S. Hofmeyr, A. SoMayaji, and T. Longstaff, “A sense of self for Unix processes,” in Security and Privacy, 1996. Proceedings., 1996 IEEE Symposium on, May. 1996, pp. 120–128.