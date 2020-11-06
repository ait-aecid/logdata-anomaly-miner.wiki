Work In Progress

# Building the docker-image

## Download the repository
```
$ git clone -b development https://github.com/ait-aecid/logdata-anomaly-miner.git
```

## Build the Image

**Please note that in this example the version of logdata-anomaly-miner was 2.1.0. Use the version-number that you downloaded!**

```
$ cd logdata-anomaly-miner
$ docker build -t aecid/logdata-anomaly-miner:latest -t aecid/logdata-anomaly-miner:2.1.0 .
```

# First run

Next we will simply start the aminer and give out the version string.

First let's copy and prepare the configuration directory:
```
cp -r source/root/etc/aminer/ aminercfg
cp aminercfg/template_config.yml aminercfg/config.yml
```
Run aminer:
```
docker run -v $PWD/aminercfg:/etc/aminer -it  --rm aecid/logdata-anomaly-miner aminer --version
```

![docker-usage](images/aminer-docker-screenshot.png)

**Please note that we did not configure the aminer properly. It won't parse any logs with this template configuration**

# Usage

In order to run the logdata-anomaly-miner in production, we need to configure some volumes:

Directory  | Description |
--- | --- |
/etc/aminer | The configuration directory |
/var/lib/aminer | The directory for the persistency |
/log | The directory where the logdata-anomaly-miner finds the logresources |
