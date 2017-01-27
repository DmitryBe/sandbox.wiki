### start spark on mesos using docker container
``` bash
SPARK_IMAGE="docker-dev.hli.io/image:tag"
SPARK_MASTER="mesos://10.2.95.5:5050"
ROOT_DIR="$(cd "$(dirname "$0")"; pwd)"
HIVE_CONF_FILE=$ROOT_DIR/conf/hive-site.xml

docker run -it --rm \
  -e SPARK_MASTER=${SPARK_MASTER} \
  -e SPARK_IMAGE=${SPARK_IMAGE} \
  -v $HIVE_CONF_FILE:/usr/local/spark/conf/hive-site.xml \
  --net=host \
  ${SPARK_IMAGE} sh -c "/usr/local/spark/bin/spark-shell \
  --driver-memory=1g \
  --conf spark.executor.memory=50g \
  --conf spark.driver.maxResultSize=512g \
  --conf spark.mesos.coarse=true \
  --conf spark.task.maxFailures=10 \
  --conf spark.serializer=org.apache.spark.serializer.KryoSerializer \
  --conf spark.sql.parquet.output.committer.class=org.apache.spark.sql.parquet.DirectParquetOutputCommitter \
  --conf spark.shuffle.spill=true \
  --conf spark.mesos.executor.docker.image=${SPARK_IMAGE} \
  --conf spark.cores.max=16"
```

### start zeppelin 
```bash
ZEPPELIN_PORT=8182
ZEPPELIN_IMAGE="docker-dev.hli.io/ccm/hli-spark-zeppelin:0.1.0"
SPARK_IMAGE="docker-dev.hli.io/ccm/hli-spark-1.6.0:v1.0.1"
SPARK_MASTER="mesos://10.2.95.5:5050"
ROOT_DIR="$(cd "$(dirname "$0")"; pwd)"
NOTEBOOKS_DIR=$ROOT_DIR/zepplin_notebooks
INTERPRETER_DIR=$ROOT_DIR/conf/interpreter.json
HIVE_CONF_FILE=$ROOT_DIR/conf/hive-site.xml

docker run -it --rm \
  -e SPARK_MASTER=${SPARK_MASTER} \
  -e SPARK_IMAGE=${SPARK_IMAGE} \
  -e ZEPPELIN_PORT=$ZEPPELIN_PORT \
  -e ZEPPELIN_JAVA_OPTS="-Dspark.executor.memory=60g -Dspark.cores.max=16" \
  -e SPARK_SUBMIT_OPTIONS="--conf spark.mesos.executor.docker.image=${SPARK_IMAGE} \
  --conf spark.driver.extraClassPath=/usr/local/zeppelin/interpreter/spark/zeppelin-spark-0.5.6-incubating.jar:/usr/local/spark/extra_jars/*" \
  -v $HIVE_CONF_FILE:/usr/local/spark/conf/hive-site.xml \
  -v $NOTEBOOKS_DIR:/notebook \
  -v $INTERPRETER_DIR:/usr/local/zeppelin/conf/interpreter.json \
  --net=host \
  $ZEPPELIN_IMAGE /usr/local/zeppelin/bin/zeppelin.sh
```