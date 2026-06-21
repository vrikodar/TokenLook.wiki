# Introduction

This directory inside the main repository contains source code files and configuration files, which will use the JWT tokens to perform mail related actions.

## The `main.py` file
* This is the main source file which calls multiple methods and functions which are implemented in the `tokenlook.py` file
* The file is intended for the command line interface of the tool, and currently takes no command line arguments

## The `tokenlook.py` file

## The `app.py` file

## The `tokenlook_config.json` configuration file

* The example structure of the JSON configuration is below
```js
{
  "current_jwt": ["JWT-VALUE1", "JWT-VALUE2"],
  "data_dir": "local_data",
  "proxy": ["http://127.0.0.1:8080", "PROXY2", "PROX3"],
  "mail_numb": 10,
  "keyword_search": ["pass", "username", "credentials", "key"]
}
```

## Example execution

# The Send-Email menu


 