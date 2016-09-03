Welcome to the lang-x wiki!

## Build requirements

* gcc
* valgrind (If developing, the make goals run the tests and binary through valgrind for leak checks.)

## How to build

<pre>
$ make clean all
</pre>

## How to run

<pre>
make run-<filename> 
</pre>

This goal expands to valgrind --leak-check=full bin/x-lang res/file.x

    * make run-tests

This goal expands to valgrind --leak-check=full bin/x-lang-tests