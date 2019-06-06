You can backup an ElasticSearch index using ElasticDump

Index name found in config.yml

curl -s -XGET http://127.0.0.1:9200/main-index/_search?pretty

Delete the index

$ curl -XDELETE http://127.0.0.1:9200/main-index

start magneato to import index mappings

elasticdump --input=/opt/backup/elasticsearch/es_test-index.json --output=http://10.79.2.193:9200/test-index --type=data

