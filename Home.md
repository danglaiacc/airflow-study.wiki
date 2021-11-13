# Airflow study
1. [Install Airflow 2.1.0](./01.-Install-Airflow)
2. [Airflow CLI](./02.-Airflow-CLI)
3. [Example Data Pipeline](./03.-Example-Data-Pipeline)
4. [Parallel DAGs](./04.-Parallel-DAGs)
5. [Use Celery Executor](./05.-Use-Celery-Executor)
6. [Concurrency Params](./06.-Concurrency-Params)
7. [SubDags x TaskGroup](./07.-SubDags-x-TaskGroup)
8. [XCOM](./08.-XCOM)
9. [Choose Task and Trigger Rules](./09.-Choose-Task-and-Trigger-Rules)
10. [Install Spark with Airflow](./10.-Install-Spark-with-Airflow)

# Lỗi

## Không thể chạy airflow celery worker
- Kiểm tra lại file *.ova
- Kiểm tra lại phiên bản airflow từ [link](https://gist.github.com/marclamberti/742efaef5b2d94f44666b0aec020be7c)
## Failed to find data source: com.mongodb.spark.sql.DefaultSource
*Spark không thể tìm thấy thư viện kết nối mongodb*<br/>
Sử dụng config ở file **\*.py** `.config('spark.jars.packages','org.mongodb.spark:mongo-spark-connector_2.12:3.0.1')` là không được.    
Edit file **/spark/conf/spark-defaults.conf** > `spark.jars.packages org.mongodb.spark:mongo-spark-connector_2.12:3.0.1`
## SparkException: Cluster deploy mode is not compatible with master "local"
- Kiểm tra đã `echo "export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64" >> ~/.bashrc` chưa bằng lệnh `echo $JAVA_HOME`
- Chạy bằng lệnh: `spark-submit --master spark:8080 --name arrow-spark --queue default --deploy-mode cluster /home/airflow/airflow/spark/dep303_asm2.py`