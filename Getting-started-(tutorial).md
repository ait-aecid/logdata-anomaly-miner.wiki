**Please note that this tutorial uses a future release and might not work with the current release of the logdata-anomaly-miner.**

logdata-anomaly-miner(AMiner) allows to create log analysis pipelines to analyze log data streams and detect violations or anomalies in it. It can be run from console, as daemon with e-mail alerting or embedded as library into own programs. It was designed to run the analysis with limited resources and lowest possible permissions to make it suitable for production server use. Since the analyis of the log-lines depend on the parser, the configuration of the logdata-anomaly-miner(AMiner) can be a bit overhelming. \
\
This tutorial introduces the AMiner by using a very simple configuration for apache access logs.

## Requirements

This tutorial will setup the logdata-anomaly-miner on a fresh installation of ubuntu bionic:

```bash
alice@ubuntu1804:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 18.04.4 LTS
Release:	18.04
Codename:	bionic
```

## Installation

Even though Debian packages exist for the logdata-anomaly-miner, this tutorial works with a simple installation script that utilizes ansible and installs the AMiner from sources.

```

```