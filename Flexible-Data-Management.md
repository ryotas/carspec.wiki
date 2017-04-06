
## Problem and Solution

* Graph can define relationships flexibly
* Graph can define properties flexibly (= many or sparse columns in tables)

## Property Graph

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

## Semantic Graph

### Create RDF view and show how to write R2RML mapping

Open R2RML Editor on SQL Developer.

![](https://cloud.githubusercontent.com/assets/4862919/24040832/2f82feb2-0b4e-11e7-80cf-0f930c2612f8.jpg)

Open R2RML mapping file which is serialised in N-Triples format. 

* r2rml.nt

![](https://cloud.githubusercontent.com/assets/4862919/24041036/18329c80-0b4f-11e7-9484-9476d06c1296.png)

マッピングがロードされたことを「ツリー表示」タブや「R2RML」タブで確認したら、「マッピングのコミット先」に作成する RDF ビューの名前（ここでは、CARSPEC_RDFVIEW）を入力してクリックします。

<img src="https://cloud.githubusercontent.com/assets/4862919/24734109/a088d614-1ab6-11e7-8ca9-7068ff094fd3.jpg" width="500px">

### Load whole R2RML mapping from files


