This document describes the api powering the live-ticker-webpage. The following paragraph provides basic information about the api and rules to follow when implementing it. Suggestions on how to further improve the api are always welcome (further details [below](#14-not-complying-with-the-api)). More example of how to use the api are given in a separate Document.

- [1. General](#1-general)
  - [1.1. SSE, GET(/POST) and JSON](#11-sse-getpost-and-json)
  - [1.2. Feature Sets](#12-feature-sets)
  - [1.3. Terms and definitions](#13-terms-and-definitions)
    - [1.3.1. General](#131-general)
    - [1.3.2. Json](#132-json)
    - [1.3.3. HTML Parameters](#133-html-parameters)
  - [1.4. Not complying with the api](#14-not-complying-with-the-api)
- [2. REST Api](#2-rest-api)
  - [2.1. The `competition` keyword](#21-the-competition-keyword)
    - [2.1.1. with `id` parameter](#211-with-id-parameter)
    - [2.1.2. without `id`-parameter](#212-without-id-parameter)
  - [2.2. The `results` keyword](#22-the-results-keyword)
- [3. SSE Api](#3-sse-api)
- [4. Api queries in context](#4-api-queries-in-context)
  - [4.1. Lifeline diagram](#41-lifeline-diagram)


# 1. General

## 1.1. SSE, GET(/POST) and JSON
***TODO***

## 1.2. Feature Sets
To cover a wide range of different data sources and simultaneously enabling a wide range of features, so called feature sets are used. Those enable the webpage to provide certain features, if the required data is available. The data provider musst select a feature set for each competition (by using the `featureSet` element) and comply with the api in regard of required data for the selected set (see column *required*). Elements not required by the feature set are optional, but are often used by the webpage (see column *used*). Feature Sets are build on top of each other, meaning, elements required by set 1 are also required by set 2 or above, the same applies to used elements, if the webpage uses an element with set 0 it does so with set 1 or above.

| feature Set | description                                                  |
| :---------: | ------------------------------------------------------------ |
|      0      | basic set with close to no features **strongly discouraged** |
|      1      | same as basic but areas are available                        |
|      2      | all functionality (available to date) **recommended**        |

## 1.3. Terms and definitions
To better understand the different headings in the tables below or other words, here are their definitions:

### 1.3.1. General
| word          | meaning                                       |
| ------------- | --------------------------------------------- |
| data provider | a backed server providing data to the webpage |

### 1.3.2. Json
| column      | meaning                                                                         |
| ----------- | ------------------------------------------------------------------------------- |
| element     | name of the element in the described JSON                                       |
| value       | the data type that **must** be used with the corresponding element              |
| description | describing the content of the element                                           |
| used        | the minimum feature set, the webpage makes use of the corresponding element. \* |
| required    | the minimum feature set, requiring the corresponding element                    |

\* this column only exits to help avoid unused data, it wont prevent you from providing unused elements.

### 1.3.3. HTML Parameters
| column      | meaning                               |
| ----------- | ------------------------------------- |
| parameter   | the name of the parameter             |
| value       | the expected datatype                 |
| description | description of the parameters meaning |

## 1.4. Not complying with the api
Data Providers not complying with the api (e. g. not providing the required data for the selected feature set) might be removed from the config file, if you have good reason not to comply, please create an issue describing why the way you treat the api should become part of the standard.


# 2. REST Api
***TODO***

The following chapter lays down the Rest Api, every subheading will describe another keyword listed below. Those keywords will be inserted in place of `%s` in the rest Api Url as described in the Config documentation. Every subheading starts with a list of parameters being used in the described query and what behavior to expect for different scenarios (the desired responses are given using sample json). The following keywords are used:

| keyword       | usage                                                           |
| ------------- | --------------------------------------------------------------- |
| `competition` | for general information about the competition                   |
| `results`     | for showing the performed results and a list of all competitors |

All requests will be performed as `get`-requests, and must be answered with a response containing a json declared as `application/json`.

## 2.1. The `competition` keyword

| parameter | value | meaning                 |
| --------- | :---: | ----------------------- |
| id        | `int` | the id of a competition |

### 2.1.1. with `id` parameter
``` json
{
  "name": "name",
  "location": "location",
  "date": "2021-11-30",
  "isLive": true,
  "areas": 3,
  "id": 12,
  "featureSet": 1
}
```
| element    | value     | description                                                                                                         | used  | required |
| ---------- | --------- | ------------------------------------------------------------------------------------------------------------------- | :---: | :------: |
| name       | `string`  | Name of the Competition                                                                                             |   0   |    0     |
| location   | `string`  | Name of the place the competition is taking place                                                                   |   0   |    2     |
| date       | `string`  | date in ISO 8601                                                                                                    |   0   |    2     |
| isLive     | `boolean` | decides wether the 'Live'-Labe is displayed or not                                                                  |   0   |    2     |
| areas      | `integer` | The number of areas on location (`0` is allowed)                                                                    |   1   |    1     |
| id         | `integer` | the id to identify the competition on server side, each id mustn't be used twice simultaneously by a data provider. |   0   |    0     |
| featureSet | `int`     | describing the used api level                                                                                       |   0   |    0     |

### 2.1.2. without `id`-parameter
the response is now an array with all available competitions (all competitions to wich data can be provided). The competition object is structured as described in the above paragraph. The below example shows the response from a data provider being able to provide data for two competitions and only implementing the competition object with minimal requirements (for api Level 1). If no competitions are available the array is empty.
```json
[
  {
    "name": "Competition 1",
    "id": 0,
    "featureSet": 1
  },
  {
    "name": "Competition 2",
    "id": 1,
    "featureSet": 1
  }
]
```

## 2.2. The `results` keyword



# 3. SSE Api
***TODO***

# 4. Api queries in context
this chapter is intended to give some context to the different queries, for example when they are called and how they are processed.

## 4.1. Lifeline diagram
***TODO***