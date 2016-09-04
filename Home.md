Welcome to the lang-x wiki!

### Build requirements

* gcc
* valgrind

### How to build

<pre>
$ make clean all
</pre>

### How to run

<pre>
make run-&lt;filename&gt;
</pre>

<pre>
make run-tests
</pre>

### KDevelop Gotchas

Right click on the project and navigate to Open Configuration->Includes/Imports and add src/ as an include directory. This way the includes in the tests work properly.
