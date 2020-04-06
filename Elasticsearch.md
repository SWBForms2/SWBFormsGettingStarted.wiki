Integración con Elasticsearch para la indexación de datos y búsqueda de información. Esta implementación se desarrollo para que en conjunto con la indexación y búsqueda de información que proporciona Elasticsearch se complementaba con el desarrollo de servicios REST para la entrega de resultados de consultas de usuarios en un portal implementado con SemanticWebBuilder. No se integró para el funcionamiento interno de SWBForms.

Se utilizó el API de ElasticSearch ver.6.0.1, se hizo la definición del Schema del índice para soportar el Modelo de Datos a utilizar en la aplicación. También se puede utilizar la herramienta Kibana 6.1.1 que es de ElasticSearch para hacer consultas y cambios al Schema. En la Figura 1, se muestra una parte de la definición del Schema utilizado.

![Figura 1. Definición Schema](img/elastic2.png)
_**Figura 1.** Definición del Schema del Índice_


El API de Elasticsearch a utilizar es la de Java en donde se manda a Indexar la información, y si esta información en el índice ya existe se actualiza. En la Figura 2, se muestra una parte de la implementación de el uso de esta API.

![Figura 2. Uso de API para indexar información.](img/elastic1.png)
_**Figura 2.** Uso de API para indexar información._

## Pasos para integrar SWBForms con ElasticSearch

1. Revisar versión del ElasticSsearch ver.6.0.1 a utilizar e incluirla como dependencia de la aplicación. Revisar que sea API para utilizarla en Java. En la Figura 3, se agregan las dependencias a la aplicación de Elasticsearch.

Puedes descargarlo en: [https://www.elastic.co/es/downloads/elasticsearch](https://www.elastic.co/es/downloads/elasticsearch)

![Figura 3. Dependencias Elasticsearch](img/elastic3.png)

_**Figura 3.** Dependencias Elasticsearch_

2. Del modelo de los datos a manejar a través del DataSource definido se tendrá que crear un índice que soporte éste modelo. En el siguiente segmento de código JSON, se muestra la definición del DataSource. Puedes revisar la documentación para la creación de un DataSource en: [DataSources](https://github.com/SWBForms2/SWBFormsGettingStarted/wiki/DataSources). En este modelo de datos contiene muchas propiedades, esto se pensó para poder contener y almacenar información distinta dependiendo del tipo de objeto a almacenar. 

```json
eng.dataSources["DataSourceName"] = {
    scls: "TransObject",
    modelid: "ModelDataBase",
    dataStore: "mongodb",
    displayField: "recordtitle",
    fields: [
        {name: "creatorgroup", title: "Grupo creador", type: "string"},
        {name: "serie", title: "Serie", type: "string"},
        {name: "dimension", title: "Dimensiones", type: "string"},
        {name: "category", title: "Categoría", type: "string"},
        {name: "subcategory", title: "Sub-Categoría", type: "string"},
        {name: "datecreated", title: "Fecha creación BIC", type: "date"},
        {name: "datecreatednote", title: "Fecha creación BIC (texto)", type: "string"},
        {name: "bictype", title: "Tipo de BIC", type: "string"},
        {name: "collection", title: "Más de la colección", type: "string"},
        {name: "reccollection", title: "Colección", type: "string"},
        {name: "lugar", title: "Lugar", type: "string"},
        {name: "uriid", title: "URI Id", type: "string"},
        {name: "rights", title: "Derechos", type: "string"},
        {name: "rightsdescription", title: "Descripción de derechos", type: "string"},
        {name: "rightsurl", title: "URL derechos", type: "string"},
        {name: "timelinedate", title: "Año cronología (Nota fecha)", type: "int"},
        {name: "gprlang", title: "Grupo Idioma", type: "string"},
        {name: "unidad", title: "Unidad", type: "string"},
        {name: "publisher", title: "Institución creadora del BIC", type: "string"},
        {name: "resourcethumbnail", title: "Thumbnail (URL)", type: "string"},
        {name: "timelinethumbnail", title: "Thumbnail cronología (URL)", type: "string"},
        {name: "creatornote", title: "Nota creador", type: "string"},
        {name: "credits", title: "Crédito", type: "string"},
        {name: "unidadid", title: "Tipo de unidad", type: "string"},
        {name: "forIndex", title: "Indexar registro", type: "boolean"},
        {name: "datedigital", title: "Fecha digitalización (año)", type: "int"},
        {name: "unidadtype", title: "Tipo Unidad", type: "string"},
        {name: "formatid", title: "Tipo de formato", type: "string"},
        {name: "resourcetype", title: "Formato", type: "string"},
        {name: "datestart", title: "Fecha rango Inicial (año)", type: "int"},
        {name: "dateend", title: "Fecha Rango Final (año)", type: "int"},
        {name: "bictypeid", title: "Id tipo BIC", type: "string"},
        {name: "encabezamiento", title: "Encabezamiento", type: "string"},
        {name: "digitalObjectOriginalName", title: "Nombre Original del Objeto Digital", type: "string"},
        {name: "digitalObjectName", title: "Nombre Objeto Digital", type: "string"},
        {name: "important", title: "Destacado", type: "boolean"},
        {name: "chapter", title: "Capítulo", type: "string"},
        {name: "availableformats", title: "Formatos disponibles", type: "string"},
        {name: "reference", title: "Referencia Bibliográfica", type: "string"},
        {name: "documentalfund", title: "Fondo Documental", type: "string"},
        {name: "dimensiontypeid", title: "Id Tipo Dimensión", type: "string"},
        {name: "dimensiontype", title: "Tipo de dimensión", type: "string"},
        {name: "editorial", title: "Editorial", type: "string"},
        {name: "digitalObjectURL", title: "Objeto digital URL", type: "string"},
        {name: "oaiid", title: "Identificador OAIID ", type: "string"},
        {name: "identifier", title: "Id Original", type: "string"},
        {name: "identifiertype", title: "Tipo de identificador", type: "string"},
        {name: "identifiertypeid", title: "Id tipo de identificador", type: "string"},
        {name: "recordtitle", title: "Título", type: "text", required: true, width: "*"},
        {name: "description", title: "Descripción", type: "text", width: "*", length: 500},
        {name: "author", title: "Autor", type: "string", addUnknownValues: true, multiple: true, valueMap: [], editorType: "MultiComboBoxItem"},
        {name: "generales", title: "Generales", type: "section"},
        {name: "keywords", title: "Palabras clave", type: "string", required: true, addUnknownValues: true, editorType: "MultiComboBoxItem", multiple: true, valueMap: []},
        {name: "holderid", title: "Id Institución", type: "string"},
        {name: "holder", title: "Institución", type: "select", stype: "select", dataSource: "Instituciones"},
        {name: "digitalObject", title: "Objeto Digital", required: true, stype: "file"},
        {name: "lang", title: "Lenguaje", type: "select", stype: "select", dataSource: "idiomas", multiple: true},
        {name: "control", title: "Control", type: "section", defaultValue: "Control"},
        {name: "deleted", title: "Borrado", type: "boolean"},
        {name: "forIndex", title: "Indexar ", type: "boolean"},
        {name: "created", title: "Fecha de Registro", type: "date", editorType: "StaticTextItem"},
        {name: "creator", title: "Usuario Creador interno", type: "string", editorType: "StaticTextItem"},
    ],
};
```

En el siguiente segmento de código, se muestra la definición del schema del índice y el comando para agregarlo para soportar el modelo de datos. Se puede utilizar la herramienta de Elastic: Kibana, que se utiliza para crear, modificar y hacer consultas al índice. La puedes descargar de: [https://www.elastic.co/es/kibana](Kibana)

```json
PUT [IndexName]
{
    "settings": {
        "analysis": {
            "filter": {
                "spanish_stop": {
                    "type": "stop",
                    "stopwords": "_spanish_" 
                },
                "spanish_stemmer": {
                    "type": "stemmer",
                    "language": "light_spanish"
                }
            },
            "analyzer": {
                "spanish": {
                    "tokenizer": "standard",
                    "filter": [
                        "lowercase",
                        "spanish_stop",
                        "spanish_stemmer"
                    ]
                }
            }
        }
    },
    "mappings": {
        "bic": {
            "dynamic_templates": [
                {
                    "strings_as_keywords": {
                        "match_mapping_type": "string",
                        "mapping": {
                            "type": "text",
                            "fields": {
                                "keyword": {
                                    "type": "keyword",
                                    "ignore_above": 256
                                }
                            }
                        }
                    }
                }
            ],
            "properties": {
                "indexcreated": {
                    "type": "date"
                },
                "indexupdated": {
                    "type": "date"
                },
                "oaiid": {
                    "type": "keyword"
                },
                "identifier": {
                    "type": "keyword"
                },
                "identifiertypeid": {
                    "type": "keyword",
                    "index": false
                },
                "identifiertype": {
                    "type": "keyword",
                    "index": true
                },
                "identifiernote": {
                    "type": "text",
                    "index": true
                },
                "resourcestats": {
                    "properties": {
                        "views": {
                            "type": "long"
                        }
                    }
                },
                "resourcetype": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "recordtitle": {
                    "type": "text",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "description": {
                    "type": "text"
                },
                "digitalObjectURL": {
                    "type": "text",
                    "index": false
                },
                "digitalObjectName": {
                    "type": "text",
                    "index": false
                },
                "digitalObjectOriginalName": {
                    "type": "text",
                    "index": false
                },
                "digitalObjectMime": {
                    "type": "text",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "digitalObjectDownloads": {
                    "type": "long",
                    "index": false
                },
                "digitalObject": {
                    "properties": {
                        "id": {
                            "type": "keyword",
                            "index": false
                        },
                        "name": {
                            "type": "text",
                            "index": false
                        },
                        "lastModifiedDate": {
                            "type": "date"
                        },
                        "size": {
                            "type": "long"
                        },
                        "target_name": {
                            "type": "text",
                            "index": false
                        },
                        "type": {
                            "type": "keyword",
                            "index": false
                        }
                    }
                },
                "rightstitle": {
                    "type": "text",
                    "fields": {
                        "keyword": {
                            "type": "keyword"
                        }
                    }
                },
                "rightsdescription": {
                    "type": "text",
                    "index": false
                },
                "rightsurl": {
                    "type": "text",
                    "index": false
                },
                "author": {
                    "type": "text",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "authornote": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "authorgroup": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "datecreated": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "datecreatednote": {
                    "type": "text"
                },
                "datedigital": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "dateupload": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "perioddatestart": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "perioddateend": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "perioddatename": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "holder": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "holderid": {
                    "type": "keyword"
                },
                "holdernote": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "publisher": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish",
                    "fields": {
                        "raw": {
                            "type": "keyword"
                        }
                    }
                },
                "collection": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "reccollection": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "lang": {
                    "type": "keyword"
                },
                "grplang": {
                    "type": "keyword"
                },
                "keywords": {
                    "type": "keyword"
                },
                "lugar": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "state": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "dimension": {
                    "type": "text"
                },
                "dimensionid": {
                    "type": "keyword"
                },
                "dimensiontype": {
                    "type": "keyword"
                },
                "unidad": {
                    "type": "keyword"
                },
                "unidadid": {
                    "type": "keyword"
                },
                "unidadtype": {
                    "type": "keyword"
                },
                "serie": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "chapter": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "episode": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "credits": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "encabezamiento": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "availableformats": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "resourcethumbnail": {
                    "type": "keyword",
                    "index": false
                },
                "timelinethumbnail": {
                    "type": "text",
                    "index": false
                },
                "timelinedate": {
                    "type": "date",
                    "fields": {
                        "textvalue": {
                            "type": "text"
                        }
                    }
                },
                "bictype": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "bictypeid": {
                    "type": "keyword"
                },
                "bictypeidnote": {
                    "type": "keyword"
                },
                "bicnoteid": {
                    "type": "text"
                },
                "bicnotedate": {
                    "type": "text"
                },
                "path": {
                    "type": "text",
                    "index": false
                },
                "destacado": {
                    "type": "boolean"
                },
                "reference": {
                    "type": "text",
                    "index": false
                },
                "documentalfund": {
                    "type": "text"
                },
                "direction": {
                    "type": "text"
                },
                "production": {
                    "type": "text"
                },
                "music": {
                    "type": "text"
                },
                "libretto": {
                    "type": "text"
                },
                "musicdirection": {
                    "type": "text"
                },
                "knownarea": {
                    "type": "text",
                    "index": false
                },
                "compatiblecompu": {
                    "type": "boolean",
                    "index": false
                },
                "compatiblesphone": {
                    "type": "boolean",
                    "index": false
                },
                "compatibletablet": {
                    "type": "boolean",
                    "index": false
                },
                "metadata": {
                    "type": "text",
                    "index": false
                },
                "biccustodyentity": {
                    "type": "text"
                },
                "youtubeurl": {
                    "type": "keyword",
                    "index": false
                },
                "director": {
                    "type": "text"
                },
                "producer": {
                    "type": "text"
                },
                "screenplay": {
                    "type": "text"
                },
                "distribution": {
                    "type": "text"
                },
                "number": {
                    "type": "text",
                    "index": false
                },
                "subtitle": {
                    "type": "text"
                },
                "editorial": {
                    "type": "keyword"
                },
                "miniature": {
                    "type": "keyword"
                },
                "technique": {
                    "type": "keyword"
                },
                "hiperonimo": {
                    "type": "keyword"
                },
                "material": {
                    "type": "keyword"
                },
                "discipline": {
                    "type": "keyword"
                },
                "mediaid": {
                    "type": "keyword",
                    "index": false
                },
                "formatid": {
                    "type": "keyword",
                    "index": false
                },
                "invited": {
                    "type": "keyword"
                },
                "theme": {
                    "type": "keyword"
                },
                "synopsis": {
                    "type": "keyword"
                },
                "programurl": {
                    "type": "keyword",
                    "index": false
                },
                "fundid": {
                    "type": "keyword",
                    "index": false
                },
                "producerid": {
                    "type": "keyword",
                    "index": false
                },
                "folio": {
                    "type": "keyword",
                    "index": false
                },
                "supportid": {
                    "type": "keyword",
                    "index": false
                },
                "colorid": {
                    "type": "keyword",
                    "index": false
                },
                "conservationstate": {
                    "type": "text"
                },
                "characters": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "observations": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "labels": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "userid": {
                    "type": "keyword",
                    "index": false
                },
                "no_sobre": {
                    "type": "keyword",
                    "index": false
                },
                "catalog": {
                    "type": "keyword",
                    "index": false
                },
                "period": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "curaduria": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "inscripcion": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "cultura": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "origin": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "acervo": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "techmaterial": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "inscripcionobra": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "formato": {
                    "type": "keyword"
                },
                "media": {
                    "type": "keyword"
                },
                "clasification": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "genre": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "movs": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "category": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "subcategory": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "acts": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "holdercustody": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "clase": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "important": {
                    "type": "long"
                },
                "press": {
                    "type": "text"
                },
                "forIndex": {
                    "type": "boolean"
                },
                "catchall": {
                    "type": "text"
                }
            }
        }
    }
}

```

### Algunos ejemplos de consultas útiles para revisar el índice a través de Kibana.

Para borrar todo el indice por query

```json
 POST [IndexName]/_delete_by_query
   {
    "query": {
       "match_all": {}
    }
  }
```

Para hacer búsquedas
```json
  GET _search
  {
    "query": {
      "match_all": {}
     }
  }  

GET /[IndexName]/_search
{
  "query": {
    "match_all": {}
  }
}

GET /[IndexName]/_search
{
  "query": {
    "match": {
      "holder.raw":"Instituto Nacional de Antropología e Historia"
    }
  }
}

GET /[IndexName]/_search
{
    "query": {
        "common": {
            "body": {
                "query": "hierbas medicinales",
                "cutoff_frequency": 0.001,
                "low_freq_operator": "and"
            }
        }
    }
}

GET /[IndexName]/_search
{
    "query": {
        "common": {
            "body": {
                "query": "hierbas medicinales",
                "cutoff_frequency": 0.001,
                "minimum_should_match": 2
            }
        }
    }
}

POST /[IndexName]/_delete_by_query
{
  "query": {
    "match_all": {
    }
  }
}

POST /[IndexName]/_delete_by_query
{
  "query": {
    "match": {
      "holder.raw":"Instituto Nacional de Antropología e Historia"
    }
  }
}

DELETE [IndexName]

```

3. Generar clase de Java en donde se hace referencia a ésta librería. En la implementación de la aplicación se importan las librerías de Elasticsearch a utilizar. A continuación se muestran las librerías que se han utilizado en la integración. Aquí se desarrolla la funcionalidad que se requiera mediante esta clase de Java.

```java
import org.elasticsearch.action.DocWriteResponse;
import org.elasticsearch.action.get.GetRequest;
import org.elasticsearch.action.get.GetResponse;
import org.elasticsearch.action.search.SearchRequest;
import org.elasticsearch.action.search.SearchResponse;
import org.elasticsearch.action.update.UpdateRequest;
import org.elasticsearch.action.update.UpdateResponse;
import org.elasticsearch.client.RestHighLevelClient;
import org.elasticsearch.index.query.BoolQueryBuilder;
import org.elasticsearch.index.query.Operator;
import org.elasticsearch.index.query.QueryBuilder;
import org.elasticsearch.index.query.QueryBuilders;
import org.elasticsearch.rest.RestStatus;
import org.elasticsearch.script.Script;
import org.elasticsearch.script.ScriptType;
import org.elasticsearch.search.SearchHit;
import org.elasticsearch.search.SearchHits;
import org.elasticsearch.search.aggregations.AggregationBuilder;
import org.elasticsearch.search.aggregations.AggregationBuilders;
import org.elasticsearch.search.aggregations.Aggregations;
import org.elasticsearch.search.aggregations.bucket.histogram.DateHistogramAggregationBuilder;
import org.elasticsearch.search.aggregations.bucket.histogram.DateHistogramInterval;
import org.elasticsearch.search.aggregations.bucket.histogram.Histogram;
import org.elasticsearch.search.aggregations.bucket.terms.Terms;
import org.elasticsearch.search.aggregations.bucket.terms.TermsAggregationBuilder;
import org.elasticsearch.search.builder.SearchSourceBuilder;
import org.elasticsearch.search.sort.SortOrder;
import org.json.JSONArray;
import org.json.JSONObject;

``` 

Después de generar la clase en Java, debes realizar las pruebas correspondientes para verificar funcionamiento esperado y hacer la indexación después de hacer el procesamiento de datos. Esta implementación se utiliza con servicios REST para exponer los datos que son resultados de consultas directas a Elasticsearch. Los servicios REST se explican en la siguiente sección:  [Servicios REST](/SWBForms2/SWBFormsGettingStarted/wiki/Servicios-REST)