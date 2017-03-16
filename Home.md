Welcome to the toy-git wiki!

## 1. How to build a simple HelloWorld Makefile C project

It's a quite-easy two-step task.

First, complete the main.c, as follow:
```
#include <stdio.h>

int main(int argc, char* argv[]) {
  printf("Hello World!\n");
  return 0;
}
```

Next, we write a makefile for build and test.
```
.PHONY: build test

build: main.c
    $(CC) -o main $^

test: build
    ./main && rm ./main

```

Now we have set up a simple HelloWorld makefile C project. 

run `make build` to build and `make test` to perform test. Enjoy!

## 2. How to add Travis CI service for your Github repository

First, visit https://travis-ci.org/ or https://travis-ci.com, sign in with your Github account, activate the services.

Then, add a .travis.yml file under your repository root. More details about .travis.yml, please refer to [Travis CI User Document](https://docs.travis-ci.com)

Here is a sample .travis.yml for the above HelloWorld C project.

```
language: c

compiler:
  - gcc
  - clang

script:
  - make test
```

Your first push will trigger the CI service.

-------------
bigben@seu.edu.cn  
2017/03/16

