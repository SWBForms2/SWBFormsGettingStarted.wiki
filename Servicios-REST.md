Se implementaron estos servicios REST con anotaciones Jersey, utilizado para la entrega de resultados a través de consultas. En la Figura 1 podemos ver el uso de estas anotaciones para la definición del servicio. En ésta misma implementación el servicio ofrecido era la de la búsqueda. Esto es un complemento de lo desarrollado con Elasticsearch, el de exponer los resultados de as consultas con servicios REST.

![Figura 1. Definición servicio REST](img/rest1.png)
_**Figura 1.** Definición servicio REST_

En la Figura 2 se muestra cómo se configuraba el peso de las propiedades más significativas en la búsqueda de información. También se manejaban una serie de parámetros adicionales para especializar la búsqueda, así como la configuración del filtrado de información.

![Figura 2. Configuración del peso de propiedades](img/rest2.png)
_**Figura 2.** Configuración del peso de propiedades_

También se utilizó como EndPoint OAI-PMH (Open Archive Initiative-Protocol for Metadata Harvesting) para exponer datos para su extracción. En estas dos implementaciones se utilizó la definición del índice de ElasticSearch que se hace referencia en esta documentación. En la Figura 3 se muestra una parte de la implementación de este servicio de EndPoint OAI-PMH.

![Figura 3. Implementación EndPoint OAI-PMH](img/rest3.png)
_**Figura 3.** Implementación EndPoint OAI-PMH_

### Pasos a seguir para implementar servicios REST

1. Para el servicio de búsqueda, lo primero sería verificar las librerías y versión a utilizar para implementarlo. Aquí se va a utilizar anotaciones Jersey para proporcionar el servicio, para acceder a éste servicio es como se indica en **@Path(value="/search")** . En el siguiente segmento de código Java se muestra cómo se utiliza. Para este ejemplo se utilizó la versión 2.25.1 de Jersey y Javax versión 2.0.2.

```java

import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;
import javax.ws.rs.core.Context;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.MultivaluedMap;
import javax.ws.rs.core.Response;
import javax.ws.rs.core.UriInfo;
/// .......
// Annotation for service access
@Path(value="/search")
public class SearchEndPoint {
    private static final Logger LOG = Logger.getLogger(SearchEndPoint.class);
    private static RestHighLevelClient elastic = Util.ELASTICSEARCH.getElasticClient();
    private static String indexName = SearchEndPoint.getIndexName();
    public static final String REPO_INDEX = "indexName";
    public static final String REPO_INDEX_TEST = "indexName_test";
    private static final LoadingCache<String, JSONObject> objectCache = Caffeine.newBuilder().expireAfterWrite(10L, TimeUnit.MINUTES).refreshAfterWrite(5L, TimeUnit.MINUTES).maximumSize(100000L).build(k -> SearchEndPoint.getObjectById(k));


     /**
     * Processes search request by keyword or identifier.
     *
     * @param context {@link UriInfo} object with request context information.
     * @return Response object with search results
     */
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public Response search(@Context UriInfo context) {
        MultivaluedMap params = context.getQueryParameters();
        String id = (String)params.getFirst((Object)"identifier");
        String q = (String)params.getFirst((Object)"q");
        String from = (String)params.getFirst((Object)"from");
        String size = (String)params.getFirst((Object)"size");
        String sort = (String)params.getFirst((Object)"sort");
        String attr = (String)params.getFirst((Object)"attr");
        String filter = (String)params.getFirst((Object)"filter");
        JSONObject ret = null;
   
        if (null == id || id.isEmpty()) {
            if (null == q) {
                q = "*";
            }
            int f = -1;
            int s = 100;
            if (null != from && !from.isEmpty()) {
                f = Integer.parseInt(from);
            }
            if (null != size && !size.isEmpty()) {
                s = Integer.parseInt(size);
            }
            String[] sp = new String[1];
            if (null != sort && !sort.isEmpty()) {
                if (sort.contains(",")) {
                    sp = sort.split(",");
                } else {
                    sp[0] = sort;
                }
            }
            ret = this.searchByKeyword(q, f, s, sp, attr, filter);
        } else {
            ret = this.searchById(id);
        }
        if (null == ret) {
            return Response.status((Response.Status)Response.Status.NOT_FOUND).encoding("utf8").build();
        }
        return Response.ok((Object)ret.toString()).encoding("utf8").build();
    }


```

En esta implementación se exponía un servicio de "search" en el cual se recibía una serie de información adicional en la petición y se determina si se buscaba por un elemento en específico o si se respondía a una consulta por una palabra clave.Aquí mismo se indica el tipo de respuesta que entrega el servicio, para este caso es **MediaType.APPLICATION_JSON**.

```java

    @GET
    @Produces(MediaType.APPLICATION_JSON)

```

2. Para el servicio EndPoint OAI-PMH se implementa de igual forma, la diferencia es la entrega de los resultados cambia el formato que debe de ser en XML y también se cambia el acceso al servicio que viene siendo la anotación **@Path("/v1/oai2")**. La solicitud de información a éste servicio debe de cumplir con una serie de parámetros (verb, metadataPrefix). El siguiente segmento de código muestra un ejemplo de cómo se puede implementar.

```java

import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.core.*;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import java.io.StringWriter;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;

@Path("/v1/oai2")
public class OAIEndPoint {
    private MongoDatabase db = null;
    private int recordLimit = 100;
    private MongoClient mongo;

    public OAIEndPoint() {
        mongo = MongoConnManager.getMongoClient();
        db = mongo.getDatabase("MEDIATECAUTF8");
    }

    @GET
    @Produces(MediaType.APPLICATION_XML)
    public Response getOAIXMLRequest(@Context UriInfo context) {
        MultivaluedMap<String, String> params = context.getQueryParameters();
        Document doc = createOAIPMHEnvelope();
        int page = 0;

        String verb = params.getFirst("verb");
        String metadataPrefix = params.getFirst("metadataPrefix");
        String token = params.getFirst("resumptionToken");
        String oaiid = params.getFirst("identifier");

        boolean hasVerb = null != verb && !verb.isEmpty();
        boolean hasToken = null != token && !token.isEmpty();
        boolean hasMetadataPrefix = null != metadataPrefix && !metadataPrefix.isEmpty();
        boolean hasIdentifier = null != oaiid && !oaiid.isEmpty();

        if (hasToken) {
            metadataPrefix = token.substring(0, token.lastIndexOf("_"));
            page = Integer.parseInt(token.substring(token.lastIndexOf("_")+1, token.length()));
        }

        if (!hasVerb) {
            createErrorNode(doc, "badVerb", "Illegal verb");
            return Response.ok(documentToString(doc, false)).build();
        } else if (!hasToken && !hasMetadataPrefix) {
            createErrorNode(doc, "badArgument", verb + " must receive the metadataPrefix");
            return Response.ok(documentToString(doc, false)).build();
        }

        if (hasToken && hasMetadataPrefix) {
            createErrorNode(doc, "badArgument", "ResumptionToken cannot be sent together with from, until, metadataPrefix or set parameters");
            return Response.ok(documentToString(doc, false)).build();
        }

        if ("ListIdentifiers".equals(verb)) {
            getNodeObjects(doc, metadataPrefix, page, true);
        } else if ("ListRecords".equals(verb)) {
            getNodeObjects(doc, metadataPrefix, page, false);
        } else if ("GetRecord".equals(verb)) {
            if (!hasIdentifier) {
                createErrorNode(doc, "badArgument", "GetRecord verb requires the use of the parameters - identifier and metadataPrefix");
                return Response.ok(documentToString(doc, false)).build();
            }
            getOAIObject(doc, metadataPrefix, oaiid);
        }

        return Response.ok(documentToString(doc, false)).build();
    }

```

En esta implementación se exponía un servicio de "/search" en el cual se recibía una serie de información adicional en la petición y se determina si se buscaba por un elemento en específico o si se respondía a una consulta por una palabra clave. Aquí mismo se indica el tipo de respuesta que entrega el servicio, para este caso es **MediaType.APPLICATION_XML**.

```java

    @GET
    @Produces(MediaType.APPLICATION_XML)

```
