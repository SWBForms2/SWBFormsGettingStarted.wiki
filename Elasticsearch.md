Integración con Elasticsearch para la indexación de datos y búsqueda de información. Se utilizó el API de ElasticSearch ver.6.0.1, se hizo la definición del Schema del índice para soportar el Modelo de Datos utilizado en la aplicación. También se utilizó una herramienta Kibana 6.1.1 que es de ElasticSearch para hacer consultas y cambios al Schema. En la Figura 1, se muestra una parte de la definición del Schema utilizado.

![Figura 1. Definición Schema](img/elastic2.png)
_**Figura 1.** Definición del Schema del Índice_


El API de Elasticsearch utilizado es la de Java en donde se mandaba a Indexar la información, y si esta información en el índice ya existía se actualizaba. En la Figura 2, se muestra una parte de la implementación de el uso de esta API.

![Figura 2. Uso de API para indexar información.](img/elastic1.png)
_**Figura 2.** Uso de API para indexar información._

## Pasos para integrar SWBForms con ElasticSearch

1. Revisar versión del ElasticSsearch ver.6.0.1 a utilizar e incluirla como dependencia de la aplicación. Revisar que sea API para utilizarla en Java. En la Figura 3, se agregan las dependencias a la aplicación de Elasticsearch.

Puedes descargarlo en: [https://www.elastic.co/es/downloads/elasticsearch](https://www.elastic.co/es/downloads/elasticsearch)

![Figura 3. Dependencias Elasticsearch](img/elastic3.png)

_**Figura 3.** Dependencias Elasticsearch_

2. Del modelo de los datos a manejar a través del DataSource definido se tendrá que crear un índice que soporte éste modelo. En la Figura 4, se muestra la definición del DataSource. Puedes revisar la documentación para la creación de un DataSource en: [DataSources](https://github.com/SWBForms2/SWBFormsGettingStarted/wiki/DataSources). 

![Figura 4. Definición DataSource](img/elastic4.png)

_**Figura 4.** Definición DataSource_

En el siguiente segmento de código, se muestra la definición del schema del índice para soportar el modelo de datos. Se puede utilizar la herramienta de Elastic: Kibana para crear, modificar y hacer consultas al índice. La puedes descargar de: [https://www.elastic.co/es/kibana](Kibana)

`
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
                    "properties": {
                        "type": {
                            "type": "keyword",
                            "index": true
                        },
                        "value": {
                            "type": "keyword",
                            "index": true
                        },
                        "preferred": {
                            "type": "boolean"
                        },
                        "identifiertypeid": {
                            "type": "keyword",
                            "index": false
                        },
                        "identifiertype": {
                            "type": "keyword",
                            "index": true
                        },
                        "note": {
                            "type": "text",
                            "index": true
                        }
                    }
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
                    "properties": {
                        "type": {
                            "type": "keyword",
                            "index": false
                        },
                        "value": {
                            "type": "text",
                            "analyzer": "spanish",
                            "search_analyzer": "spanish"
                        }
                    }
                },
                "description": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "digitalObject": {
                    "properties": {
                        "downloads": {
                            "type": "long"
                        },
                        "rights": {
                            "properties": {
                                "type": {
                                    "type": "keyword",
                                    "index": true
                                },
                                "url": {
                                    "type": "keyword",
                                    "index": true
                                },
                                "rightstitle": {
                                    "type": "keyword",
                                    "index": true
                                },
                                "description": {
                                    "type": "text",
                                    "index": false
                                },
                                "holder": {
                                    "type": "text",
                                    "index": false
                                }
                            }
                        },
                        "digitalobjecttitle": {
                            "type": "text",
                            "index": false
                        },
                        "digitalobjecttitleoriginal": {
                            "type": "text",
                            "index": false
                        },
                        "url": {
                            "type": "text",
                            "index": false
                        },
                        "mediatype": {
                            "properties": {
                                "name": {
                                    "type": "text",
                                    "analyzer": "spanish",
                                    "search_analyzer": "spanish",
                                    "fields": {
                                        "raw": {
                                            "type": "keyword"
                                        }
                                    }
                                },
                                "mime": {
                                    "type": "text",
                                    "analyzer": "spanish",
                                    "search_analyzer": "spanish",
                                    "fields": {
                                        "raw": {
                                            "type": "keyword"
                                        }
                                    }
                                }
                            }
                        }
                    }
                },
                "rights": {
                    "properties": {
                        "type": {
                            "type": "text",
                            "index": false
                        },
                        "url": {
                            "type": "text",
                            "index": false
                        },
                        "rightstitle": {
                            "type": "text"
                        },
                        "description": {
                            "type": "text",
                            "index": false
                        },
                        "holder": {
                            "type": "text",
                            "index": false
                        }
                    }
                },
                "creator": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish",
                    "fields": {
                        "raw": {
                            "type": "text"
                        }
                    }
                },
                "creatornote": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "creatorgroup": {
                    "type": "text",
                    "analyzer": "spanish",
                    "search_analyzer": "spanish"
                },
                "datecreated": {
                    "properties": {
                        "format": {
                            "type": "text",
                            "index": false
                        },
                        "value": {
                            "type": "date",
                            "fields": {
                                "textvalue": {
                                    "type": "text"
                                }
                            }
                        },
                        "note": {
                            "type": "text"
                        }
                    }
                },
                "datedigital": {
                    "properties": {
                        "format": {
                            "type": "text",
                            "index": false
                        },
                        "value": {
                            "type": "text"
                        }
                    }
                },
                "dateupload": {
                    "properties": {
                        "format": {
                            "type": "text",
                            "index": false
                        },
                        "value": {
                            "type": "text"
                        }
                    }
                },
                "periodcreated": {
                    "properties": {
                        "name": {
                            "type": "text",
                            "analyzer": "spanish",
                            "search_analyzer": "spanish",
                            "fields": {
                                "raw": {
                                    "type": "keyword"
                                }
                            }
                        },
                        "datestart": {
                            "properties": {
                                "format": {
                                    "type": "text",
                                    "index": false
                                },
                                "value": {
                                    "type": "date"
                                }
                            }
                        },
                        "dateend": {
                            "properties": {
                                "format": {
                                    "type": "text",
                                    "index": false
                                },
                                "value": {
                                    "type": "date"
                                }
                            }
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
                    "properties": {
                        "format": {
                            "type": "text",
                            "index": false
                        },
                        "value": {
                            "type": "date",
                            "fields": {
                                "textvalue": {
                                    "type": "text"
                                }
                            }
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
                    "index":false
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
                    "type": "text"
                },
                "media": {
                    "type": "text"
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
`

_Definición Índice_

Algunos ejemplos de consultas útiles para revisar el índice.

3. Generar clase de Java en donde se hace referencia a ésta librería.