**dicestract.py** needs a running Apache Spark environment. The trace checking instance that **dicestract.py** builds is run through *spark-submit* script. The launching script *spark-submit* (commonly located in ```SPARK_HOME/sbin```) is assumed to be available system-wide.
Spark can be executed on the local machine without an active HDFS system (or similar).


Folder ```examples/templates``` of the repository contains an example of template formula in file [idleTime.tmp](https://github.com/dice-project/DICE-Trace-Checking/blob/master/examples/templates/idleTime.tmp). **dicestract.py** reads templates files in a local subfolder called ```templates/``` (the current release does not rely on a configuration file). To run **dicetract.py** just copy files in ```example/templates/``` into the **dicetract.py** folder within folder ```templates\```.

To run **dicetract.py**, execute the following command:

```
python dicetract.py 
	-f <list of .log files> 
    -t <json trace checking descriptor> 
    -r <json regular expression descriptor>
```
**dicetract.py** runs a trace checking instance by means of a Spark job submitted to the Spark cluster through *spark-submit*. The java class specified in the *spark-submit* command line is ```MTLMapReduce.jar``` and can be obtained following the directives at https://bitbucket.org/krle/mtlmapreduce/.

The following command is an example of DICE-TraCT invocation; logs files are stored in a local subfolder called ```logs/```.
```
python dicetract.py -f ./logs/w1.log ./logs/w2.log ./logs/w3.log -t tc.json -r re.json
```
Example of log files, of the trace checking and log lines descriptors can be found at the following links:
* [w1.log](https://github.com/dice-project/DICE-Trace-Checking/blob/master/utils/log_generator/w1.log)
* [w2.log](https://github.com/dice-project/DICE-Trace-Checking/blob/master/utils/log_generator/w2.log)
* [w3.log](https://github.com/dice-project/DICE-Trace-Checking/blob/master/utils/log_generator/w3.log)
* [tc.json](https://github.com/dice-project/DICE-Trace-Checking/blob/master/examples/tc.json)
* [re.json](https://github.com/dice-project/DICE-Trace-Checking/blob/master/examples/re.json)

