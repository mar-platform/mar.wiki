
## Indexer

* I get ` java.lang.NoSuchFieldError: EOF_TOKEN` exception (or other ANTLR related error) in the Spark indexer, but the analyser seems to work. 
  - The problem appears because Spark has its own ANTLR version in the class path. You may remove the ANTLR jar from `spark-folder/jars` and use your own version (this should be safe because we don't use Spark SQL).