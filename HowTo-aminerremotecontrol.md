# AMiner Remote Control

aminerremotecontrol - AMiner interface for remote command injection

# SYNOPSIS

**aminerremotecontrol** \[**\[--exec ** *command* **\] | \[--exec-file** *file* **\]**\] **\[OPTIONS\]...**

# DESCRIPTION

This manual page documents briefly the **aminerremotecontrol** command.
The command executes arbitrary remote control commands in a running
aminer child process. As child process is usually running with lowered
privileges or SELinux/AppArmor confinement, you may observe unexpected
results when accessing resources outside the child process, e.g. files.
For more details see also packaged documentation at
/usr/share/doc/logdata-anomaly-miner.

## Example usecases:

**Print a property of the running AminerConfig:**

> /usr/bin/aminerremotecontrol --data \["'LogResourceList'"\] --exec
> print\_config\_property(analysis\_context, "%s" %
> remote\_control\_data\[0\])

**Print the complete AminerConfig:**

> /usr/bin/aminerremotecontrol --exec
> print\_current\_config(analysis\_context)

**Print a property of the running AminerConfig, change it and confirm
the changed value by printing it again:**

> /usr/bin/aminerremotecontrol --data \["Resources.MaxMemoryUsage", -1\]
> --exec print\_config\_property(analysis\_context, "%s" %
> remote\_control\_data\[0\]) --exec
> change\_config\_property(analysis\_context, "%s" %
> remote\_control\_data\[0\], remote\_control\_data\[1\]) --exec
> print\_config\_property(analysis\_context, "%s" %
> remote\_control\_data\[0\])

# OPTIONS

with long options starting with two dashes (-). A summary of options is
included below. For a complete description, see the **info**(1) files.

**--control-socket, -c ** *socket*

> Specify the Unix domain remote control socket path, otherwise
> /var/run/aminer-remote.socket is used. The socket is opened by aminer
> when RemoteControlSocket feature is enabled in configuration. As the
> socket is of SOCK\_STREAM type, it may also be forwarded via any other
> stream forwarders, e.g. socat (see UNIX-CONNECT and UNIX-LISTEN) and
> SSH (see LocalForward, DynamicForward). Access control is only done by
> file system permissions (DAC) of the socket, so make sure not to widen
> the access on error.

**--exec, -e ** *command*

> For each --exec option, the next argument is sent in a separate remote
> execution request using additional execution data (see --data). The
> command is executed in a separate execution namespace with only some
> variables added to the local namespace, e.g. execution data is
> available as remote\_control\_data. When setting the local variable
> remoteControlResponse within the executed command, the object is
> serialized using json and sent back in the response.

**--exec-file, -f ** *file*

> For each --exec-file option, the named file is loaded and content
> submitted in the very same way as if --exec parameter with content as
> string would have been used.

**--data, -d ** *data*

> This parameter defines a json string defining Python objects, that
> will be sent with all subsequent --exec operations until changed again
> using another --data option. Take into account, that there are size
> limits for the request, very large data objects may exceed those
> limits. The execution context will expose the data as variable
> remote\_control\_data.

**--string-response, -s**

> When set, aminerremotecontrol will not pass the result to repr. The
> returned object is just converted to a plain string via str(object)
> and the result is printed to avoid escaping of quotation marks,
> newlines, .... WARNING: This might be insecure: without escaping the
> printed data may contain terminal control sequences to exploit
> vulnerabilities or misconfiguration of your terminal to execute code
> with privileges of terminal or the process calling aminerremotecontrol
> (usually root).

## Commands


**change\_config\_property(analysis\_context,'property\_name',value)**


> This method allows you to change properties from the AminerConfig at
> runtime. For every property to be changed this method must be used.
> The method prints "*property\_name* changed to *value* successfully."
> if the changes were successful and an individual message if the
> changes failed.
> 
> Read more about which properties can be changed in the **Valid
> Property Names **section.


**change\_attribute\_of\_registered\_analysis\_component(analysis\_context,'component\_name','attribute',value)**


> This method allows you to change attributes from components of the
> AminerConfig at runtime. For every attribute to be changed this method
> must be used. The method prints "*component\_name.attribute * changed
> to *value* successfully. " if the changes were successful and an
> individual message if the changes failed. The type of the new *value*
> must be the same like the old value of the *component\_name.attribute*
> 
> *example*: aminerremotecontrol --exec
> "change\_attribute\_of\_registered\_analysis\_component(analysis\_context,
> 'NewMatchPath','auto\_include\_flag', False)"


**rename\_registered\_analysis\_component(analysis\_context,'old\_component\_name','new\_component\_name')**


> Renames the component from the *old\_component\_name* to
> *new\_component\_name*. Therefore the component with the
> *old\_component\_name* is deleted from the registered components and
> registered with the *new\_component\_name*.
> 
> *example*: aminerremotecontrol --exec
> "rename\_registered\_analysis\_component(analysis\_context,'NewMatchPath','NewMatchPathDetector')"


**add\_handler\_to\_atom\_filter\_and\_register\_analysis\_component(analysis\_context,'atom\_handler',component,'component\_name')**


> Adds the *component* to the *atom\_filter* and registers it with the
> *component\_name*.
> 
> *example*: aminerremotecontrol --exec
> "add\_handler\_to\_atom\_filter\_and\_register\_analysis\_component(analysis\_context,,'AtomFilter',
> 'NewMatchPathDetector'(analysis\_context.aminer\_config,
> analysis\_context.atomizer\_factory.atom\_handler\_list,
> auto\_include\_flag=True),'NewMatchPathDet')"

**print\_config\_property(analysis\_context,'property\_name')**

> Prints the property with the *property\_name* from the current
> AminerConfig.
> 
> *example*: aminerremotecontrol --exec
> "print\_config\_property(analysis\_context,'LogResourceList')"


**print\_attribute\_of\_registered\_analysis\_component(analysis\_context,'component\_name','attribute')**


> Prints the *attribute* of the component with the *component\_name*.
> 
> *example*: aminerremotecontrol --exec
> "print\_attribute\_of\_registered\_analysis\_component(analysis\_context,'NewMatchPath','auto\_include\_flag')"

**print\_current\_config(analysis\_context)**

> Prints the current AminerConfig. It is strongly recommended to use the
> **--string-response** parameter for better readability.
> 
> *example*: aminerremotecontrol --exec
> "print\_current\_config(analysis\_context)" --string-response

**save\_current\_config(analysis\_context,'destination\_file')**

> Saves the current AminerConfig into *destination\_file*.
> *destination\_file* must have write permissions by the
> aminerremotecontrol process or it returns an **PermissionError**.
> 
> *example*: aminerremotecontrol --exec
> "save\_current\_config(analysis\_context,'/tmp/config.py')"

**persist\_all()**

> Saves all persistence data by calling PersistenceUtil.persist\_all().
> 
> *example*: aminerremotecontrol --exec "persist\_all()"

**create\_backup()**

> Creates a backup of the current persistence directory and saves it in
> {persistence\_dir}/backup/{timestamp}. Use this preferably after
> persist\_all().
> 
> *example*: aminerremotecontrol --exec "create\_backup()"

**list\_backups()**

> Returns a list of all existing persistence backups.
> 
> *example*: aminerremotecontrol --exec "list\_backups()"


**allowlist\_event\_in\_component(analysis\_context,'component\_name',event\_data,allowlisting\_data=None)**


> Allowlists a path from *event\_data* with the allowlist\_event-method
> from the corresponding class of the component with the
> *component\_name*. Only the following classes support allowlisting:
> *EnhancedNewMatchPathValueComboDetector*,
> *MissingMatchPathValueDetector*, *NewMatchPathDetector* and
> *NewMatchPathValueComboDetector*. For most of the components no
> *allowlisting\_data* is needed and the *event\_data* is a path. The
> *NewMatchPathDetector* supports a list of multiple pathes. The
> *MissingMatchPathValueComboDetector* needs an integer as
> *allowlisting\_data*. A positive value sets the interval in seconds to
> the value. -1 sets the interval to the default value of 3600. A
> negative value removes the missingMatchPath. Please read the examples
> of this method to use the correct parameters.
> 
> *example*: aminerremotecontrol --exec
> "allowlist\_event\_in\_component(analysis\_context,'EnhancedNewMatchPathValueComboDetector','new/path')"
> 
> *example*: aminerremotecontrol --exec
> "allowlist\_event\_in\_component(analysis\_context,'MissingMatchPathValueDetector','new/path',-11)"
> 
> *example*: aminerremotecontrol --exec
> "allowlist\_event\_in\_component(analysis\_context,'NewMatchPathDetector',\['new/path'\])"
> 
> *example*: aminerremotecontrol --exec
> "allowlist\_event\_in\_component(analysis\_context,'NewMatchPathValueComboDetector','new/path')"


**dump\_events\_from\_history(analysis\_context,'history\_component\_name',dump\_event\_id)**


> This method returns the string representation of a history event with
> the *dump\_event\_id*. If no event with the *dump\_event\_id* could be
> found, the message "FAILURE: the event with *dump\_event\_id* could
> not be found\!" is returned. *history\_component\_name* is the
> registered component of the class
> *VolatileLogarithmicBackoffEventHistory*.
> 
> *example*: aminerremotecontrol --exec
> "dump\_events\_from\_history(analysis\_context,'VolatileLogarithmicBackoffEventHistory',12)"


**ignore\_events\_from\_history(analysis\_context,'history\_component\_name',event\_ids)**


> This method deletes the events with the *event\_ids* from the history.
> *history\_component\_name* is the registered component of the class
> *VolatileLogarithmicBackoffEventHistory*. The number of deleted events
> is returned.
> 
> *example*: aminerremotecontrol --exec
> "ignore\_events\_from\_history(analysis\_context,'VolatileLogarithmicBackoffEventHistory',\[12,13,15\])"


**list\_events\_from\_history(analysis\_context,'history\_component\_name',max\_event\_count=None)**


> This method lists *max\_event\_count* events from the history.
> *history\_component\_name* is the registered component of the class
> *VolatileLogarithmicBackoffEventHistory*. If *max\_event\_count* is
> None, all events from the history are returned.
> 
> *example*: aminerremotecontrol --exec
> "list\_events\_from\_history(analysis\_context,'VolatileLogarithmicBackoffEventHistory',600)"


**allowlist\_events\_from\_history(analysis\_context,'history\_component\_name',id\_spec\_list,allowlisting\_data=None)**


> This method allowlists the events with the ids in the*id\_spec\_list*
> from the history. *history\_component\_name* is the registered
> component of the class *VolatileLogarithmicBackoffEventHistory*. The
> allowlisting response is returned.
> 
> *example*: aminerremotecontrol --exec
> "allowlist\_events\_from\_history(analysis\_context,'VolatileLogarithmicBackoffEventHistory',\[12,13,15\])"

**reopen\_event\_handler\_streams(analysis\_context)**

> Reopen all StreamPrinterEventHandler streams for log rotation.
> 
> *example*: aminerremotecontrol --exec
> "reopen\_event\_handler\_streams(analysis\_context)"

## Valid Property Names

*MailAlerting.TargetAddress*

> *Value*: E-Mail Address
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.TargetAddress',
> 'root@localhost')"
> 
> Define a target e-mail address to send alerts to. When undefined, no
> e-mail notification hooks are added.

*MailAlerting.FromAddress*

> *Value*: E-Mail Address
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.FromAddress',
> 'root@localhost')"
> 
> Sender address of e-mail alerts.

*MailAlerting.SubjectPrefix*

> *Value*: String
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.SubjectPrefix',
> 'aminer Alerts:')"
> 
> Define, which text should be prepended to the standard aminer subject.
> Defaults to "aminer Alerts:"

*MailAlerting.EventCollectTime*

> *Value*: Seconds (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.EventCollectTime',
> 10)"
> 
> Define how many seconds to wait after a first event triggered the
> alerting procedure before really sending out the e-mail. In that
> timespan, events are collected and will be sent all using a single
> e-mail. Defaults to 10 seconds.

*MailAlerting.MinAlertGap*

> *Value*: Seconds (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.MinAlertGap',
> 600)"
> 
> Define the minimum time between two alert e-mails in seconds to avoid
> spamming. All events during this timespan are collected and sent out
> with the next report. Defaults to 600 seconds.

*MailAlerting.MaxAlertGap*

> *Value*: Seconds (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.MaxAlertGap',
> 1000)"
> 
> Define the maximum time between two alert e-mails in seconds. When
> undefined this defaults to "MailAlerting.MinAlertGap". Otherwise this
> will activate an exponential backoff to reduce messages during
> permanent error states by increasing the alert gap by 50% when more
> alert-worthy events were recorded while the previous gap time was not
> yet elapsed.

*MailAlerting.MaxEventsPerMessage*

> *Value*: Number of messages (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'MailAlerting.MaxEventsPerMessage',1000)"
> 
> Define how many events should be included in one alert mail at most.
> This defaults to 1000.

*LogPrefix*

> *Value*: String
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'LogPrefix','Original log
> line: ')"
> 
> Most analysis components implement the output\_log\_line-property,
> which is True by default. Define a prefix to the original captured log
> lines. This defaults to ''.

*Resources.MaxMemoryUsage*

> *Value*: Allowed RAM usage in Megabytes (Integer: 32-maxSystemRAM)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'Resources.MaxMemoryUsage',
> -1)"
> 
> This property limits the maximal possible RAM in MB which the aminer
> process can use. Be careful at choosing the value, as a shortage of
> memory causes a MemoryError. This defaults to -1, which means that
> there is no limit.

*Core.PersistencePeriod*

> *Value*: Seconds (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'Core.PersistencePeriod',
> 300)"
> 
> Use this property to change the time between persisting data in
> analysis components. Defaults to 600 seconds.

*Log.StatisticsLevel*

> *Value*: Level \[0, 1, 2\]
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'Log.StatisticsLevel',2)"
> 
> Change the amount of data saved in statistics. Possible stat-levels
> are 0 for no statistics, 1 for normal statistic level and 2 for
> verbose statistics. Defaults to 1.

*Log.DebugLevel*

> *Value*: Level \[0, 1, 2\]
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'Log.DebugLevel',2)"
> 
> Change the debug logging level. Possible debug-levels are 0 for no
> logging, 1 for normal output (INFO and above), 2 for printing all
> debug information. Defaults to 1.

*Log.StatisticsPeriod*

> *Value*: Seconds (Integer)
> 
> *Example*: aminerremotecontrol --exec
> "change\_config\_property(analysis\_context,'Log.StatisticsPeriod',
> 360)"
> 
> Change how often statistics are logged and reset. This defaults to
> 3600 seconds.

# FILES

/var/run/aminer-remote.socket

> This is the default remote control socket used when not changed using
> the --control-socket option.

# BUGS

Report bugs via your distributions bug tracking system. For bugs in the
the software trunk, report via at
**https://bugs.launchpad.net/logdata-anomaly-miner/+filebug**.

# SEE ALSO

**aminer**(1)

# AUTHOR

**Markus Wurzenberger** \<markus.wurzenberger@ait.ac.at\>

> Wrote this manpage for the Debian system.

# COPYRIGHT

  
Copyright © 2016 Markus Wurzenberger  

This manual page was written for the Debian system (and may be used by
others).

Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU General Public License, Version 3.

On Debian systems, the complete text of the GNU General Public License
can be found in /usr/share/common-licenses/GPL.
