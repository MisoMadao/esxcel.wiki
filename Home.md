# Esxcel
## Elasticsearch reporting in Excel

Simple tool to create an Excel with information stored in Elasticsearch.

You just need a query, the script will gather all info from Elasticsearch and create an Excel document with a sheet for all the hits (if any) and a sheet for every aggregation (if any), with charts.

Currently nested aggregations aren't supported.

### 1. Create your query

    GET logstash-songlyrics/_search
    {
      "size": 0,
      "aggs": {
        "Top 10 artists": {
          "terms": {
            "field": "artist.keyword",
            "size": 10
          }
        },
        "Top 10 genres": {
          "terms": {
            "field": "genre.keyword",
            "size": 10
          }
        }
      }
    }

### 2. Execute the script

`es2exc.py cli --user elastic --password changeme --index logstash-songlyrics --query "{'_source':['artist', 'genre','song','year'],'size': 50,'aggs': {'Top 10 artists': {'terms': {'field': 'artist.keyword','size': 10}},'Top 10 genres': {'terms': {'field': 'genre.keyword','size': 10}}}}" --piechart --barchart`

OR

`es2exc.py conf --conf myreport.yml`

#### 2.1 Configuration file

The configuration file has the same keys of the command line, the only difference is that here you can decide for every aggregation which charts to plot.

    # Elasticsearch
    host: "127.0.0.1:9200"
    user: elastic
    password: changeme
    index: logstash-songlyrics
    query: '{
      "size": 50,
      "aggs": {
        "Top 10 artists": {
          "terms": {
            "field": "artist.keyword",
            "size": 10
          }
        },
        "Top 10 genres": {
          "terms": {
            "field": "genre.keyword",
            "size": 10
          }
        }
      }
    }'

    # Report
    output: es2exc_output.xlsx
    hits: true
    aggs:
      Top 10 artists:
        barchart: true
        piechart: false
      Top 10 genres:
        piechart: true
        barcart: false

### 3. Result

A sheet with all the hits

![excel_hits](https://image.ibb.co/cwLWEz/001.png)

A sheet for every aggregation

![aggs1](https://image.ibb.co/b1fEZz/002.png)

![aggs2](https://image.ibb.co/g7vEZz/003.png)

## NOTES

When using via cli, in query " shall be replaced with ' -> [#2](https://github.com/MisoMadao/esxcel/issues/2)

Currently doesn't support nested aggregations.

Contribute!