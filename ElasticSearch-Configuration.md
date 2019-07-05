# Configuring ElasticSearch in Magneato

Magneato uses JSON as it's native format. The same format used by ElasticSearch. In theory after custom templates are created there is nothing to do as Elastic will consume the data and auto discover field types and this does work. In practise search should be turned for optimum performance.

## Config YAML

There are a number of configurations parameters that can be changed in the Magneato Config YAML file found in the root of the web application. The "slop" parameter governs how far search terms can be separated in a search text. Small values give more precise searches (precision) at the risk of missing documents (recall). MinShouldMatch sets a threshold at which non matching documents are discarded from results. The clusterName, main search index name, hostname and port can all be configured here. There is no requirement to run Elastic on the same server as Magneato although performance may suffer as a consequence.

elasticSearch:
  slop: 2
  minShouldMatch: 75%
  clusterName: elastic-cluster
  indexName: magneato-index
  hostname: localhost
  port: 9300

## Mappings

You may want more control over the way Magneato files are parsed by Elastic. This is achieved in the esmapping.json file.

`{
  "_doc": {
    "properties": {
      "title": {
        "type": "text",
        "boost": 5,
        "index": true,
        "analyzer": "custom_stopwords_analyzer"
      },`

In this example we boost the Title field to give it more weight in search. It also uses a custom analyzer defined in the settings.json file.

## Settings

Here you can define ElasticSearch settings. For example the number of replicas and number of shards.

You can define custom analysis filters. In git a custom_stopwords_analyzer is created. This does the usual tokenizations and tranformation to lower case folding non ascii characters. It does some processing on apostrophes (word delimeter) and removes words less than 2 characters long. It then applies a custom stopwords filter.