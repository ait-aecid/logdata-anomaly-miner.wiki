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
192.168.10.4 - - [29/Feb/2020:15:02:45 +0000] "GET /services/portal/ HTTP/1.1" 200 5326"-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:01 +0000] "GET /nag/ HTTP/1.1" 200 1131 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:10 +0000] "POST /nag/task/save.php HTTP/1.1" 200 8754 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:48 +0000] "GET /services/portal/ HTTP/1.1" 200 1211 "-" "-"
192.168.10.4 - - [29/Feb/2020:15:03:50 +0000] "GET /nag/ HTTP/1.1" 200 6616"-" "-"
192.168.10.190 - - [29/Feb/2020:15:03:53 +0000] "GET /kronolith/ HTTP/1.1" 200 3452 "-" "-"
192.168.10.190 - - [29/Feb/2020:15:04:17 +0000] "GET /nag/ HTTP/1.1" 200 25623 "-" "-"
```

Most of the logs origin from host 192.168.10.190. Looking at the timestamps, it becomes apparent that in the first minute - 15:00:00 to 15:01:00 - three events occur. The same amount occurs in the time span 15:01:00 to 15:02:00. Then, only a single line from that host and one more line from host 192.168.10.4 occurs between 15:02:00 and 15:03:00. Next, 192.168.10.190 generates four lines between 15:03:00 and 15:04:00, followed by one more line afterwards. This is obviously a highly simplified example, but assuming that the steady behavior in the first two minutes with three lines per minute is considered normal behavior, we could expect this frequency to continue and be surprised to see only a single line or four lines per minute afterwards. We will use this data to test our detector.

Just as for the SequenceDetector, we start with an empty template which looks as follows.

```python
import time
import os
import logging

from aminer import AMinerConfig
from aminer.AMinerConfig import STAT_LEVEL, STAT_LOG_NAME
from aminer.AnalysisChild import AnalysisContext
from aminer.events import EventSourceInterface
from aminer.input import AtomHandlerInterface
from aminer.util import PersistenceUtil
from aminer.util import TimeTriggeredComponentInterface
from aminer.analysis import CONFIG_KEY_LOG_LINE_PREFIX


class FrequencyDetector(AtomHandlerInterface, TimeTriggeredComponentInterface, EventSourceInterface):
    """This class creates events when new value sequences were found."""

    def __init__(self, aminer_config, target_path_list, anomaly_event_handlers, window_size=600, alpha=0.5, persistence_id='Default',
                 auto_include_flag=False, output_log_line=True):
        """Initialize the detector."""
        self.target_path_list = target_path_list
        self.anomaly_event_handlers = anomaly_event_handlers
        self.auto_include_flag = auto_include_flag
        self.next_persist_time = None
        self.output_log_line = output_log_line
        self.aminer_config = aminer_config
        self.window_size = window_size
        self.alpha = alpha
        self.persistence_id = persistence_id

        PersistenceUtil.add_persistable_component(self)
        self.persistence_file_name = AMinerConfig.build_persistence_file_name(aminer_config, self.__class__.__name__, persistence_id)

    def receive_atom(self, log_atom):
        """Receive a log atom from a source."""
        print('The log atom timestamp is ' + str(log_atom.atom_time))

    def get_time_trigger_class(self):
        """
        Get the trigger class this component should be registered for.
        This trigger is used only for persistence, so real-time triggering is needed.
        """
        return AnalysisContext.TIME_TRIGGER_CLASS_REALTIME

    def do_timer(self, trigger_time):
        """Check current ruleset should be persisted."""
        if self.next_persist_time is None:
            return 600

        delta = self.next_persist_time - trigger_time
        if delta < 0:
            self.do_persist()
            delta = 600
        return delta

    def do_persist(self):
        """Immediately write persistence data to storage."""
        pass

    def allowlist_event(self):
        """Allowlist an event."""
        pass
```

