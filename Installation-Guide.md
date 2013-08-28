# How to setup Vascan from source

## Project dependency
Some dependencies of VASCAN still need to be solved manually.
* [canadensysdata-access](https://github.com/Canadensys/canadensys-data-access) library in your local maven repository
* Clone of [canadensys-view-includes](https://github.com/Canadensys/canadensys-view-includes) project

## Clone the VASCAN project
```
git clone git://github.com/Canadensys/vascan.git
```
## Configuration
You need to provide Vascan your configuration file named `vascan-config.properties` in the `config/local' folder.

## Run Vascan locally
```
gradle –daemon clean runLocal
```
