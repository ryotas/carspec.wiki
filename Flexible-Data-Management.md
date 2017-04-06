
## Problems and Solutions

Problems
* Components may have multilevel hierarchical relationships (hasPart) as well as horizontal relationships.
* Components may have many attributes which are not shared in difference models.

Solutions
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

### Load whole R2RML mapping from files and create RDF view

Open R2RML Editor on SQL Developer.

![](https://cloud.githubusercontent.com/assets/4862919/24040832/2f82feb2-0b4e-11e7-80cf-0f930c2612f8.jpg)

Import R2RML mapping file which is serialised in N-Triples format. 

* r2rml.nt

![](https://cloud.githubusercontent.com/assets/4862919/24041036/18329c80-0b4f-11e7-9484-9476d06c1296.png)

* Commit this mapping to a RDF view "carspec_rdfview". マッピングがロードされたことを「ツリー表示」タブや「R2RML」タブで確認したら、「マッピングのコミット先」に作成する RDF ビューの名前（ここでは、CARSPEC_RDFVIEW）を入力してクリックします。

<img src="https://cloud.githubusercontent.com/assets/4862919/24734109/a088d614-1ab6-11e7-8ca9-7068ff094fd3.jpg" width="500px">

### Executing SPARQL Queries

* Open SPARQL Editor and execute the following SPARQL queries.

```
PREFIX   ex: <http://example.com/ns#>
SELECT DISTINCT ?c2 ?c2_model ?c2_type
WHERE 
  { <http://data.example.com/body/DAA-NHP10-AHXXB> ex:hasPart ?c2 .
    ?c2 ex:model ?c2_model . ?c2 rdf:type ?c2_type . }
LIMIT 1000
```

```
PREFIX   ex: <http://example.com/ns#>
SELECT DISTINCT ?c1_model ?c1_type ?c2_model ?c2_type ?c3_model ?c3_type ?c4_model ?c4_type
WHERE 
  { <http://data.example.com/body/DAA-NHP10-AHXXB> ex:hasPart ?c2 . ?c2 ex:hasPart ?c3 . ?c3 ex:hasPart ?c4 .
    ?c1 ex:model ?c1_model . ?c1 rdf:type ?c1_type .
    ?c2 ex:model ?c2_model . ?c2 rdf:type ?c2_type . 
    ?c3 ex:model ?c3_model . ?c3 rdf:type ?c3_type .
    ?c4 ex:model ?c4_model . ?c4 rdf:type ?c4_type }
LIMIT 1000
```

### Creating (Materialized) Semantic Model

Create a table to store triples.

    CREATE TABLE carspec_table ( triple SDO_RDF_TRIPLE_S );
    GRANT SELECT,INSERT on carspec_table to MDSYS;

Create a model.

Load ata from the staging table. (This operation should be done with SQL Dev GUI, but not working yet.)

    EXECUTE SEM_APIS.bulk_load_from_staging_table('carspec_model','RDFUSER','STAGING')
