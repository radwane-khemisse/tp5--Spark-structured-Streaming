# TP Spark Structured Streaming

Objectif: lancer un mini-cluster Hadoop/Spark, lire des CSV depuis HDFS en streaming, et faire l'aggregation par `order_id`.

## Prerequis
- Docker + Docker Compose
- Maven
- Fichiers `orders1.csv`, `orders2.csv`, `orders3.csv`

## Demarrage
```bash
docker-compose up -d
mvn -q -DskipTests package
```

![Jar build](./images/jar-built.png)

## Charger les CSV dans HDFS
```bash
docker cp orders1.csv untitled-namenode-1:/tmp/
docker exec -it untitled-namenode-1 hdfs dfs -put /tmp/orders1.csv /data/

docker cp orders2.csv untitled-namenode-1:/tmp/
docker exec -it untitled-namenode-1 hdfs dfs -put /tmp/orders2.csv /data/

docker cp orders3.csv untitled-namenode-1:/tmp/
docker exec -it untitled-namenode-1 hdfs dfs -put /tmp/orders3.csv /data/
```

![HDFS copy orders2](./images/hdfs-copy-orders2.png)
![HDFS copy orders3](./images/hdfs-copy-orders3.png)
![HDFS data files](./images/hdfs-ui-data-files.png)

## Lancer le job Spark
```bash
docker exec -it spark-master /opt/spark/bin/spark-submit \
  --class net.spark_structured_steraming.Main \
  --master spark://spark-master:7077 \
  /tmp/app.jar
```

![Spark submit](./images/spark-submit.png)

## Resultats
![Batch 0](./images/batch-0-orders1.png)
![Batch 1](./images/batch-1-orders2.png)
![Batch 2](./images/batch-2-orders3.png)
![Aggregation sum by order_id](./images/aggregation-sum-by-order-id.png)
