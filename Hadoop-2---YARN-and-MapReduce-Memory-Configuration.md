In this tutorial  , we are going to inform you about yarn and map-reduce configuration


Let's talk about some terms

![](http://s1.postimg.org/u7f9sulov/Copy_of_Yarn_mem_params.jpg)

### JVM Heap Size

JVM Heap Size is memory allocation for map and reduce processes . This configuration is set java virtual machine heap size . 

`mapreduce.reduce.java.opts`

`mapreduce.map.java.opts`



In general , reduce memory size is set two times of map memory size and JVM heap size is set %75,%80 of JVM Perm Gen memory size

### JVM Perm Gen

JVM Perm Gen is a total memory value of map and reduce processes. 

JVM Perm Gen = JVM Heap Size + stack + class definitions

`mapreduce.map.memory.mb`

`mapreduce.reduce.memory.mb`

### Container

It represents a collection of physical resources(CPU,RAM) that tasks(map and reduces) are processed . There can ben one or more containers in per nodes . 


If JVM Perm Gen is bigger than container the task is killed.


Container minimum memory allocation

`yarn.scheduler.minimum-allocation-mb`

Container maximum memory allocation

`yarn.scheduler.maximum-allocation-mb`
 

### Maximum Memory

Maximum memory limit for the cluster. For example your machine has 48 GB RAM and maximum memory can be set 40 gb . Because you should set some of memory(8 GB) for other processes (operating system processes)

yarn.nodemanager.resource.memory-mb


Suppose that you set 40 gb for maximum memory and 1 gb for minimum container memory , ResourceManager can request 40 containers for hadoop jobs . However if we set 1 GB for `mapreduce.map.memory.mb`  , 2 GB for `mapreduce.reduce.memory.mb`  , hadoop system can submit 40 maps or 20 reduces . 