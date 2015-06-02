# How to setup Vascan from source

## Project dependencies
Some dependencies of Vascan still need to be solved manually.
* A [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) library in your local maven repository
 * `git clone git@github.com:Canadensys/canadensys-data-access.git`
 * `mvn install`
 * NOTE: be cautious of which git branch in canadensys-data-access you are working in. You can also have a look at the [Travis CI](https://github.com/Canadensys/vascan/blob/master/.travis.yml) file.
* A Vascan database, see scripts [here](https://github.com/Canadensys/canadensys-data-access/tree/master/script/vascan)
* A Vascan ElasticSearch index, see scripts [here](https://github.com/Canadensys/canadensys-data-access/tree/master/script/vascan)

## Clone the VASCAN project
```
git clone git://github.com/Canadensys/vascan.git
```
## Configuration
You need to provide Vascan your configuration file named `vascan-config.properties` in the `config/local` folder.

## Run Vascan locally
```
./gradlew –daemon clean runLocal
```
