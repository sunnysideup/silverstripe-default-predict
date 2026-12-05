# Silverstripe default-predict module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-default-predict.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-default-predict)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-default-predict/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-default-predict/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-default-predict/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-default-predict?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/default-predict/version)](https://packagist.org/packages/sunnysideup/default-predict)
[![License](https://poser.pugx.org/sunnysideup/default-predict/license)](https://packagist.org/packages/sunnysideup/default-predict)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/default-predict/d/monthly)](https://packagist.org/packages/sunnysideup/default-predict)


## TL;DR

1. add the DefaultPredict extension.

2. you can exclude fields like this 

```php
private static $default_predict_exclude = [
    'Title',
];
```

3. you can include many rels like this: (YET TO BE IMPLEMENTED!)

```php
private static $default_predict_include_many_rels = [
    'OtherRel',
];
```

4. you can create your own prediction like this:

```php

protected function getSpecificDefaultPredictions() : array
{
    return [
        'MyField' => 'MyPrediction'
        'MyOtherField' => 'MyFooBarPrediction'
    ];
}

```
This data will be merge with the standard predictions.


5. also see: [default-predict.example](_config/default-predict.example). 


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/default-predict
```

### Configuration



In the `_config` folder you will find the `default-predict.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `default-predict.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
