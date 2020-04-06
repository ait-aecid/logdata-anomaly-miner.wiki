# Contributing: git development workflow

The master-branch always represents the latest release. All development actions happen in the "development"-branch. The workflow for contributions is following:
1. Fork the logdata-anomaly-miner repository
2. Clone the forked repository to your development machine
3. Create a feature branch
4. Develop your feature and improvements in the feature-branch
5. Fetch and merge from the upstream
6. Push the changes to your github-repository
7. Submit your pull-request
8. Update your local development branch
9. Update your development branch in your github-repository

![git-workflow](images/git-workflow.png)

## 1. Fork the logdata-anomaly-miner repository

Go to [https://github.com/ait-aecid/logdata-anomaly-miner/](https://github.com/ait-aecid/logdata-anomaly-miner/) and click on fork.

## 2. Clone the forked repository to your development machine

After forking the repository into your own workspace, clone the development branch of that repository.

```
git clone -b development git@github.com:YOURUSERNAME/logdata-anomaly-miner.git
```

## 3. Create a feature branch

Every single workpackage should be developed in it's own feature-branch. Use a name that describes the feature:

```
git checkout -b feature-jsonimporter
```

## 4. Develop your feature and improvements in the feature-branch

