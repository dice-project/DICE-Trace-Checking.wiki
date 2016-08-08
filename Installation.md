- Install Apache Spark (http://spark.apache.org/downloads.html) on your local machine

- Download Soloits trace-checker from https://bitbucket.org/krle/mtlmapreduce/. Two options are available:
    - download MTLMapReduce.zip which provides a precompiled version ```MTLMapReduce.jar``` in folder ```/MTLMapReduce/scripts/```
    - build the jar package following instructions therein

Copy the jar package into the DICE-TraCT folder or make it available with a symbolic link, if it is stored elsewhere.
The jar file must be called ```MTLMapReduce.jar```

- Components **merger.py** and **formula.py** within DICE-TraCT package must be placed in the same directory where **dicetract.py** is run (or available through symbolic link, if stored elsewhere).

- Set environment variables ```JAVA_HOME``` and ```SPARK_HOME```
```
export JAVA_HOME=/.../<your_Java_folder>
export SPARK_HOME=/.../<your_Spark_folder>
```

- Start Spark master
```
cd spark_folder
./sbin/start-all.sh
```

- Before running DICE-TraCT check that http://localhost:8080/ shows available active workers
