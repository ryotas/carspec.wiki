
## Problem and Solution

* Graph can define relationships flexibly
* Graph can define properties flexibly (= many or sparse columns in tables)

## How to – Property Graph

### Transform table data into graph format using unpivot function

Vertex table (opv) and edge table (ope) can be generated with UNPIVOT SQL function. 

* create_opx.sql

Usage of UNPIVOT function:

```
SELECT
  id AS vertex_id
, key_name
, value
FROM body
UNPIVOT EXCLUDE NULLS (
  value FOR key_name IN (
    model, category, name, battery_type, steering, suspension_front, suspention_rear, ..))
```

### Export graph data into files (opv/ope format)

* export_csv.sql

### Load data from files to property graph

The test script opens Groovy Shell to interactively use Java API.

* load_to_pg.groovy

```
..
opgdl.loadData(opg, vfile, efile, 4/*dop*/);
..
```

<img src="https://cloud.githubusercontent.com/assets/4862919/24733566/7fbc5710-1ab3-11e7-8f34-7d3b809cdd2e.jpg" width="500px">

## How to – Semantic Graph

* Create RDF view and show how to write R2RML mapping - SQL Developer



* Load whole R2RML mapping from files - SQL Developer



