# Installation instructions


## Prerequisites

* Java 11
* Spark 3.0.1 (with Hadoop 2.7) -- Download from https://spark.apache.org/downloads.html
* Docker
* npm
* graphviz

### Install pre-requisites

```
sudo apt-get install npm
sudo apt-get install graphviz
```

## Compile

Before compiling it is necessary to download external files and install external jars in the local Maven repository. So, execute:
```
bin/sync-resources.sh
bin/install-deps.sh
```

To compile:
```
mvn package

# Or do it without tests:
mvn -Dmaven.test.skip=true package
```

## Environment variables
The system assumes the existence of several environment variables.
It is recommended to put them in `~/.bashrc`.

Example:
```
export SPARK_BIN=/home/jesus/usr/spark-3.0.1/bin

export REPO_MAR=/home/jesus/projects/mar
# This is the folder where you put the crawled models
export REPO_ROOT=/home/jesus/projects/mde-ml/mde-datasets

# Location for the files generated in the indexing phase 
export INDEX_TARGET=/home/jesus/projects/mde-ml/mar/.output

# Location for the analysis files
export ANALYSIS_TARGET=/home/jesus/projects/mde-ml/mar/.output
```

## Configuration files

Several processes like the analysers, indexers and the web server are configured by a common
configuration file. The main file is available at `configuration/dist/config.json`. This file
refers to the artifacts indexed by web version of MAR. If you want to use MAR with your own
artifacts, create a custom configuration file.

## Analysis

Given a set of models which you want to index, the first step is to analyse them and create and
intermediate database with the analysis results. This database is stored in the `$ANALYSIS_TARGET`.

For instance, to analyse all ecore files using the default datasets use:
```
./scripts/indexing/analyse.sh configuration/dist/config.json ecore
```

## Installing and running docker

The indexing and query processes depends on HBase, which is configured and installed using Docker.

To install docker:

```
# Add docker to the managed repositories
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update

# Install docker-ce
sudo apt-get install docker-ce

# Check Docker is running
sudo systemctl status docker

# Docker compose -- https://docs.docker.com/compose/install/
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

```

To run the docker instance (and leave it running until killed explicitly with CTRL+C):
```
sudo docker-compose up
```

To enable the communication of the Java APIs with the HBase process running inside docker, we need to map the docker/hbase internal ports, so run (in a separate terminal):
```
sudo scripts/update-hosts.sh
```


## Indexing

The indexing scripts are located in `scripting/indexing`. To index a single repository do:
```
$REPO_MAR/scripts/indexing/index-spark.sh "$REPO_MAR/configuration/dist/config.json" repo-ecore-all
```

## Web service

To execute the backend of the web service, execute `Main` in `mar.restservice`. You can do this directly from your IDE for development purposes:

```
Main --port 8080 --debug --config  /home/jesus/projects/mde-ml/MAR/configuration/dist/config.json 
```

If you want to actually run deploy the server, run:
```
./bin/deploy/run-webserver.sh
```
This includes the user interface files, which you need you compile before (see below).


## User interface

The user interface is SPA applications built with Svelte. To run it in development mode:
```
cd mar-svelte
npm install # Only the first time or when the configuration changes
IS_TEST="'default'" npm run dev
```

Go to `http://localhost:5000/` to test.

### Production

```
npm run build
# As root (to use port 80)
java -Djava.awt.headless=true -jar ./mar-restservice/target/mar.restservice-1.0-SNAPSHOT-jar-with-dependencies.jar -c configuration/dist/config.json -p 80
```

