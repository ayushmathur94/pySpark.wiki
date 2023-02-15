1> download anaconda free. (go to anaconda.com  > pricing > select free > download will start) <br>
2> install anaconda by clicking on downloaded exe. <br>
3> now anaconda prompt and anaconda navigator will be there on our computer. Also python will be installed in anaconda itself. <br>
4> open anaconda prompt <br>
5> check python version using command <br>
<code>python</code>

exit using ctrl Z + enter

7> install pyspark using :
 <code> pip install pyspark or conda install pyspark  </code>

6> open pyspark shell using command 
<code>pyspark</code>
 
7> go to computer's environment variable , in path > add anaconda folder location   

[solution](https://stackoverflow.com/questions/49616399/windows-anaconda-python-is-not-recognized-as-an-internal-or-external-command)





8> go to computer's environment variable , add  new variable  > 
<code>
PYSPARK_PYTHON=python
</code>
[helperlink](https://github.com/polynote/polynote/issues/615)


9> go to anaconda prompt and install findspark , ( otherwise jupiter notebook will not find spark and throw error ) 

<code> conda install -c conda-forge findspark  </code>


