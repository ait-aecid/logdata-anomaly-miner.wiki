# THIS PAGE IS UNDER CONSTRUCTION

This wiki describes how to use the aelastic component to read logs from an ElasticSearch database rather than a file. Note that this wiki does not cover sending anomalies to an ElasticSearch database, which can simply be achieved by utilizing the KafkaEventHandler as an output module.

## Setup

First, make sure that the aminer is installed. Instructions on how to install the aminer are provided in the [Getting Started](https://github.com/ait-aecid/logdata-anomaly-miner/wiki/Getting-started-(tutorial)). Next, follow the installation guidelines of [aminer-aelastic](https://github.com/ait-aecid/aminer-aelastic) to install the interface component that queries your ElasticSearch database and provides the logs to the aminer. Also make sure that you have an ElasticSearch database containing log data up and running. In our case, a simple filebeat is used to write Apache access logs as well as syslogs into an index called filebeat.

Open the configuration for the aelastic daemon and set the correct parameters for the IP address of your ElasticSearch database as well as the index name. In the following example, the IP is set to localhost and the name of the index is aminertest:

`[DEFAULT]`
`unixpath = /var/lib/aelastic/aminer.sock`
`host = http://localhost:9200`
`searchsize = 100`
`index = aminertest`
`savestate = False`
`output = False`
`timestamp = @timestamp`
