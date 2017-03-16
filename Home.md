Welcome to the toy-git wiki!

# How to build a simple HelloWorld Makefile C project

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

-------------
bigben@seu.edu.cn
2017/03/16

