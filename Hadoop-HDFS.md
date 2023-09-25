Hadoop (and HDFS) is now primarily hidden behind SAAS portals but it is still useful to have the ability to test HDFS clients directly without the overhead of authentication and network connectivity.

There are two approaches to this.

The most obvious is to use a docker image built using standard Hadoop packages. This would ensure that the results accurately reflect what will be seen in practice. Unfortunately that's no longer an option since "standard Hadoop packages" is essentially synonymous with Cloudera and they removed their "community edition" several years ago.

The second is to use the embedded HDFS server in the Hadoop source code. It can be build using any docker image with a suitable JVM. This approach lets us test the most recent releases but comes at the cost of potentially different behavior than a Cloudera instance.