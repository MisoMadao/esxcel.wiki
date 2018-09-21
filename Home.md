# Esxcel
## Elasticsearch reporting in Excel

Simple tool to create an Excel with information stored in Elasticsearch.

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

`es2exc.py --index logstash-songlyrics --query "{'_source':['artist', 'genre','song','year'],'size': 50,'aggs': {'Top 10 artists': {'terms': {'field': 'artist.keyword','size': 10}},'Top 10 genres': {'terms': {'field': 'genre.keyword','size': 10}}}}" --piechart --barchart`

### 3. Result

A sheet with all the hits

![excel_hits](https://ibb.co/cwLWEz)

A sheet for every aggregation

![aggs1](https://ibb.co/iJ6cnK)

![aggs2](https://ibb.co/ey8OSK)

## NOTES

In query, " shall be replaced with '
Doesn't support nested aggregations.
Contribute!