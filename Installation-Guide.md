# How to setup Vascan from source

## Project dependencies
Some dependencies of Vascan still need to be solved manually.
* A [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) library in your local maven repository
* A Vascan database, see scripts [here](https://github.com/Canadensys/canadensys-data-access/tree/master/script/vascan)
* A Vascan ElasticSearch index, see scripts [here](https://github.com/Canadensys/canadensys-data-access/tree/master/script/vascan)
* A clone of [canadensys-view-includes](https://github.com/Canadensys/canadensys-view-includes) project

## Clone the VASCAN project
```
git clone git://github.com/Canadensys/vascan.git
```
## Configuration
You need to provide Vascan your configuration file named `vascan-config.properties` in the `config/local` folder.

## Run Vascan locally
```
gradlew –daemon clean runLocal
```
