# Experiment 7 — Install Hadoop single node cluster and run wordcount

## AIM
To find the procedure to set up the one node Hadoop cluster and run simple applications like wordcount.

## OBJECTIVE
Install and configure a single-node Hadoop cluster, understand the MapReduce programming model, and execute a sample WordCount program to verify the cluster functionality.

## REQUIREMENTS
- **OS:** Ubuntu Linux
- **Software:** Java 7 (OpenJDK), OpenSSH Server, Apache Hadoop 2.7.0
- **Programming Language:** Java

## THEORY
Apache Hadoop is an open-source software framework for storage and large-scale processing of data-sets on clusters of commodity hardware. 
It comprises:
- **Hadoop Common:** Libraries and utilities.
- **Hadoop Distributed File System (HDFS):** Distributed file-system storing data on commodity machines.
- **Hadoop YARN:** Resource-management platform.
- **Hadoop MapReduce:** A programming model for large scale data processing.

**MapReduce:**
- **"Map" step:** Worker node applies the `map()` function to the local data and writes to temporary storage.
- **"Shuffle" step:** Redistributes data based on the output keys.
- **"Reduce" step:** Processes each group of output data, per key, in parallel.

## ALGORITHM
1. Start.
2. Install Java and OpenSSH server.
3. Configure password-less SSH for the localhost.
4. Create a dedicated `hadoop` user and group.
5. Download and extract the Hadoop tarball (`hadoop-2.7.0.tar.gz`).
6. Create HDFS directories (namenode, datanode).
7. Configure Hadoop environment variables in `~/.bashrc` and `hadoop-env.sh`.
8. Configure Hadoop XML files (`core-site.xml`, `hdfs-site.xml`, `mapred-site.xml`, `yarn-site.xml`).
9. Format the NameNode.
10. Start the Hadoop Distributed File System (HDFS) and YARN.
11. Compile the WordCount Java program and create a `.jar` file.
12. Run the application using the `hadoop jar` command.
13. Verify the output using the HDFS `cat` command.
14. Stop.

## PROCEDURE

**Step 1: Install Java**
```bash
$ sudo apt-get update
$ sudo apt-get install openjdk-7-jdk openjdk-7-jre
$ java -version
```

**Step 2: Install SSH Server**
```bash
$ sudo apt-get install openssh-server
```

**Step 3 & 4: Generate SSH Key & Configure**
```bash
$ ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
$ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
```

**Step 5: Create Hadoop group and user**
```bash
$ sudo addgroup hadoop
$ sudo adduser --ingroup hadoop hadoop
```

**Step 6, 7 & 8: Extract Hadoop and Change Ownership**
```bash
$ sudo tar -xzvf hadoop-2.7.0.tar.gz -C /usr/local/lib/
$ sudo chown -R hadoop:hadoop /usr/local/lib/hadoop-2.7.0
```

**Step 9: Create HDFS directories**
```bash
$ sudo mkdir -p /var/lib/hadoop/hdfs/namenode
$ sudo mkdir -p /var/lib/hadoop/hdfs/datanode
$ sudo chown -R hadoop /var/lib/hadoop
```

**Step 10 & 11: Configure environment variables**
Add to `~/.bashrc` (and `source ~/.bashrc`):
```bash
export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64
export HADOOP_INSTALL=/usr/local/lib/hadoop-2.7.0
export PATH=$PATH:$HADOOP_INSTALL/bin:$HADOOP_INSTALL/sbin
export HADOOP_MAPRED_HOME=$HADOOP_INSTALL
export HADOOP_COMMON_HOME=$HADOOP_INSTALL
export HADOOP_HDFS_HOME=$HADOOP_INSTALL
export YARN_HOME=$HADOOP_INSTALL
```

Modify `hadoop-env.sh` in `/usr/local/lib/hadoop-2.7.0/etc/hadoop`:
```bash
export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64
```

**Step 12-18: Edit Hadoop XML Configurations**
Edit the files in `/usr/local/lib/hadoop-2.7.0/etc/hadoop/`:
- `core-site.xml`
- `yarn-site.xml`
- `mapred-site.xml` (copy from template first)
- `hdfs-site.xml`
*(Refer to the files in the `config/` directory of this experiment for exact contents).*

**Step 20: Format NameNode**
```bash
$ hdfs namenode -format
```

**Step 21: Start Services**
Switch to the hadoop user and run:
```bash
$ start-dfs.sh
$ start-yarn.sh
$ jps
```

**Step 22: Verify Web Interface**
Browse to `http://localhost:50070` to verify the NameNode.

### Running WordCount

1. **Set Environmental Variables for Compilation:**
```bash
$ export JAVA_HOME=/usr/java/default
$ export PATH=${JAVA_HOME}/bin:${PATH}
$ export HADOOP_CLASSPATH=${JAVA_HOME}/lib/tools.jar
```

2. **Compile the source file to jar file:**
```bash
$ bin/hadoop com.sun.tools.javac.Main WordCount.java
$ jar cf wc.jar WordCount*.class
```

3. **Run the Application:**
```bash
$ bin/hadoop jar wc.jar WordCount /user/joe/wordcount/input /user/joe/wordcount/output
```

## SAMPLE OUTPUT
```bash
$ bin/hadoop fs -cat /user/joe/wordcount/output/part-r-00000
Bye 1
Goodbye 1
Hadoop 2
Hello 2
World 2
```

## RESULT
Thus the one node Hadoop cluster is installed and word count program to demonstrate the Map and Reduce task is done successfully.
