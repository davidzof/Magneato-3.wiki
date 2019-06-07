# Backup and Restore

ElasticSearch is used as the source of record for Magneato CMS. You can backup and restore an ElasticSearch index using [ElasticDump](https://www.npmjs.com/package/elasticdump). This produces JSON output which can be useful if you need to make changes to values.

The index name is defined in config.yml, e.g. main-index

To see if there is any data in the index

`$ curl -s -XGET http://127.0.0.1:9200/main-index/_search?pretty`

To delete the index (be careful!)

`$ curl -XDELETE http://127.0.0.1:9200/main-index`

If you do this the mappings will be lost. You can also export and import these with elastic dump. However if you start Magneato on an empty index it will import the mappings from the mappings.json file

To import data previously backed up with ElasticDump

`$ elasticdump --input=/opt/backup/elasticsearch/es_test-index.json --output=http://127.0.0.1:9200/main-index --type=data`

