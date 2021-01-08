# This page is under development

This wiki details the development of a custom detector for the aminer. In particular, we will create a detector that learns sequences of values occurring in particular positions (token) of log events during the training phase. Then, the detector recognizes all new value sequences in a subsequent detection phase. This technique is based on the STIDE (sequence time-delay embedding) as proposed by Forrest et al [1]. 

Let's start with an example that we can also use for testing our detector. Create and open a new file with the commands

`root@user-1:/home/ubuntu/git# touch access.log`
`root@user-1:/home/ubuntu/git# vim access.log`

And copy the following Apache Access log lines into the file:

`192.168.10.190 - - [29/Feb/2020:13:58:32 +0000] "GET /services/portal/ HTTP/1.1" 200 7499`
`192.168.10.190 - - [29/Feb/2020:13:58:47 +0000] "GET /nag/ HTTP/1.1" 200 8891`
`192.168.10.190 - - [29/Feb/2020:13:58:55 +0000] "POST /nag/task/save.php HTTP/1.1" 200 5220`
`192.168.10.190 - - [29/Feb/2020:14:00:12 +0000] "GET /services/portal/ HTTP/1.1" 200 1211`
`192.168.10.190 - - [29/Feb/2020:14:02:08 +0000] "GET /kronolith/ HTTP/1.1" 200 24703`
`192.168.10.190 - - [29/Feb/2020:14:05:11 +0000] "GET /services/portal/ HTTP/1.1" 200 3456`
`192.168.10.190 - - [29/Feb/2020:14:05:25 +0000] "GET /nag/ HTTP/1.1" 200 1131`
`192.168.10.190 - - [29/Feb/2020:14:05:57 +0000] "POST /nag/task/save.php HTTP/1.1" 200 8754`

Apache Access logs document which pages were requested from a web server. In this case, the lines resemble the logs of a server that hosts a mail platform that comprises a calendar (kronolith) as well as a task list (nag). Usually, users move from one page to another in particular paths, rather than at random. This is visible in the logs, for example, 

[1] S. Forrest, S. Hofmeyr, A. SoMayaji, and T. Longstaff, “A sense of self for Unix processes,” in Security and Privacy, 1996. Proceedings., 1996 IEEE Symposium on, May. 1996, pp. 120–128.