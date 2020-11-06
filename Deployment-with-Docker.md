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

# Basic Usage

Copy and prepare the configuration directory:
```
cp -r source/root/etc/aminer/ aminercfg
cp aminercfg/template_config.yml aminercfg/config.yml
```
Run aminer:
```
docker run -v $PWD/aminercfg:/etc/aminer -it  --rm aecid/logdata-anomaly-miner aminer --version
```

![docker-usage](images/aminer-docker-screenshot.png)
