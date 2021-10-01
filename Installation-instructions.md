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
Instead, you can follow the instructions of the [Docker main page](https://docs.docker.com/engine/install/ubuntu/) and of the [Docker compose](https://docs.docker.com/compose/install/).


## Environment variables
The system assumes the existence of several environment variables.
It is recommended to put them in `~/.bashrc`.

Example:
```
# Installation of Spark 3.x
export SPARK_BIN=/home/jesus/usr/spark-3.0.1/bin

# Location of the source code
export REPO_MAR=/home/jesus/projects/mar

# This is the folder where you put the crawled models
export REPO_ROOT=/home/jesus/projects/mde-ml/mde-datasets

# Location for the files generated in the indexing phase 
export INDEX_TARGET=/home/jesus/projects/mde-ml/mar/.output

# Location for the analysis files
export ANALYSIS_TARGET=/home/jesus/projects/mde-ml/mar/.output
```
**Note:** the folder `REPO_ROOT` should contain a folder called `download` with the datasets/repositories downloaded from [MAR](http://sanchezcuadrado.es/files/raw/) (for instance, `repo-ecore-all`, `repo-atlanmod-ecore`, etc).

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

## Infer meta-data with ML models

Execute `./bin/sync-resources.sh` to make sure that the trained ML models are downloaded in `external-resources`. 

To infer the meta-data you need to first launch a python web server that loads the ML models and performs the inference on requrest. This is `./mar-ml/src/main/resources/inference.py`. Then, there is a separate process in charge of processing each model and calling the server. It is executed with:
```
java -jar $REPO_MAR/mar-ml/target/mar-ml-1.0-SNAPSHOT-jar-with-dependencies.jar -t ecore configuration/dist/config.json 
```
You can skip this step.

## Running docker

The indexing and query processes depends on HBase, which is configured and installed using Docker.

To run the docker instance (and leave it running until killed explicitly with CTRL+C):
```
sudo docker-compose up
```

To enable the communication of the Java APIs with the HBase process running inside docker, we need to map the docker/hbase internal ports, so run (in a separate terminal):
```
sudo scripts/update-hosts.sh
```


## Indexing

The indexing scripts are located in `scripting/indexing`. There are two different indexes:

 * HBase index. This is for example-based queries.
 * Lucene index. This is for keyword-based queries.


To index models in HBase for e.g., the ecore model type:
```
$REPO_MAR/scripts/indexing/index-spark.sh "$REPO_MAR/configuration/dist/config.json" ecore
```

To index models in Lucene:
```
$REPO_MAR/scripts/indexing/index-lucene.sh "$REPO_MAR/configuration/dist/config.json" ecore
```

## Incremental indexing

This step is optional (i.e., it is possible to use the batch mode if you already have all the models) and should be used only if you retrieve models incrementally and don't want to delete the index and re-index everything.

To perform the incremental indexing, you have to do:
```
$REPO_MAR/scripts/indexing/index-spark-incremental.sh "$REPO_MAR/configuration/dist/config.json" ecore repo-ecore-all full
```
By doing this, a new inverted index for ecore will be created and the repo-ecore-all will be indexed. Now we can add more models to the inverted index doing this:
```
$REPO_MAR/scripts/indexing/index-spark-incremental.sh "$REPO_MAR/configuration/dist/config.json" ecore repo-genmymodel-ecore incremental
```
This command will add the repository repo-genmymodel-ecore to the ecore inverted index. Now we will add the models of AtlanMod:
```
$REPO_MAR/scripts/indexing/index-spark-incremental.sh "$REPO_MAR/configuration/dist/config.json" ecore repo-atlanmod-ecore incremental
```
You can repeat this process with two more repositories before a _merge_ process (this is so becuase the `max_version` of the index is set to 5):
```
$REPO_MAR/scripts/indexing/index-spark-merge.sh ecore
```


## Web service

To execute the backend of the web service, execute `Main` in `mar.restservice`. You can do this directly from your IDE for development purposes:

```
Main --port 8080 --debug --config  /home/jesus/projects/mde-ml/MAR/configuration/dist/config.json 
```
**Note:** if you use Eclipse or another IDE, before running it you have to declare the environment variables.


## User interface

The user interface is SPA applications built with Svelte. To run it in development mode:
```
cd mar-svelte
npm install # Only the first time or when the configuration changes
IS_TEST="'default'" npm run dev
```

Go to `http://localhost:5000/` to test.

### Production
If you want to actually run deploy the server, you have to run the following commands. 

```
# Generate all the HTML and JS stuff from svelte
cd mar-svelte
npm run build
cd ..

# As root (to use port 80)
./bin/deploy/run-webserver.sh
```

