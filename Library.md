## ArchiveSpark as a library in your project

First of all, a SparkContext needs to be available. If a SparkContext has not been created yet, e.g., in a `sc` variable when using Jupter (see above) or `spark-shell`, you will need to create your own:

```scala
val appName = "ArchiveSpark"
val master = "yarn-client"

val conf = new SparkConf().setAppName(appName).setMaster(master)
val sc = new SparkContext(conf)
```

Now you can load your Archive RDD using one of the convenience methods provided by the `ArchiveSpark` object, for instance from CDX and (W)ARC files stored on HDFS:

```scala
val rdd = ArchiveSpark.load(sc, WarcHdfsSpec("/cdx/path/*.cdx", "/path/to/warc/and/arc"))
```

Before you apply any enrichments we recommend to apply as much filters as possible based on the meta data, like URL, time or mime type:

```scala
val filteredRdd = rdd.filter(r => r.surtUrl.startsWith("com,example")) // only websites from exapmle.com
```

Up to this point ArchiveSpark has not touched your (W)ARC files. In order to extract actual contents from your archive, you can apply so-called enrich functions. These may depend one on another and allow for further filters based on content features.

```scala
val enriched = filteredRdd.enrich(WarcPayload) // extracts the response information from (W)ARC, i.e., headers and payload
```

Finally, you can save your data in a pretty JSON format:

```scala
enriched.saveAsJson("out.json")
```

#### Prerequisites

1. ArchiveSpark requires some implicit functions to be imported: `import de.l3s.archivespark.implicits._`
2. ArchiveSpark requires the `KryoSerializer` to serialize its objects.<br/>Please set it using the Spark parameter `--conf spark.serializer=org.apache.spark.serializer.KryoSerializer`