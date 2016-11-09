Welcome to the lang-x wiki!

### Build requirements

* LLVM-C
* GCC/G++
* Valgrind
* Doxygen

### How to build

<pre>
$ make clean all
</pre>

### How to run

Where &lt;filename&gt; is the name of a file without the .x extension in directory res...

<pre>
make run-&lt;filename&gt;
</pre>

<pre>
make run-tests
</pre>

### KDevelop Gotchas

Right click on the project and navigate to Open Configuration->Includes/Imports and add src/ as an include directory. This way the includes in the tests work properly.

For run configurations, you need to update the source file every time you are running a different test-source through it. Run->Configure Launches. Set the binary to "make", the working directory to the root of the project and finally the arguments to run-x where x is the filename without extension in res/.
