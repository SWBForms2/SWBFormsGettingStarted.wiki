Se utilizaron scripts de transformación para el mapeo de datos a una estructura definida que se utilizó en un proyecto. El Script de mapeo es en código de JavaScript, se hacía una extracción de datos, se guardaban todos los datos en una base de datos propia de la fuente de datos para después hacer un procesamiento de la información de cada registro utilizando el Script por cada fuente de datos, ya que manejaban los metadatos de diferente forma. Con ésto se transformaban los datos quedando todos de una misma forma para su despliegue. En la Figura 1 se muestra la aplicación en donde se administraban estos extractores y cada uno con su Script de transformación.  

![Figura 1. Script de transformación](img/mapeo1.png)
_**Figura 1.** Script de transformación_

### Script de transformación

A continuación se muestra a detalle un Script en JavaScript para transformar un objeto JSON que se hace un cast para pasarlo a un DataObject y se procesa con este Script entregando un nuevo objeto JSON transformado. Esta transformación se realiza para cada objeto almacenado en la base de datos MongoDB.

```javascript
function(data) {
/**
Transformation CSV file Script
**/
    var doURL = "https://sever.domain/multimedia/PRODUCTION/";
    var ret = {};
    var idArray =[];
    var elType = [];
    var elTitle = [];
    var elDescrip = [];
    var elkeys = [];
    var elLang = [];
    var elLang2 = [];
    var dObjs = [];
    var elCollection = [];
    var elCreator = [];
    var arrHolder = [];
    var elGenerator = [];
    var urlLicense = "";
    var missing = [];
    var rightsTitle = "";
    var rights = "";
    var dotype = {};

// Más de la colección
    if (data.headersetspec) {
        if(data.headersetspec.indexOf(",")>-1){
            var colles = data.headersetspec.split(',');
            for (var i = 0; i < colles.length; i++ ) {
                elCollection.push(colles[i]);
            }
        } else {
             elCollection.push(colles);
        }
    }
    ret.collection = elCollection;
// Identificador
    idArray.push({type:"oai", value: data.headeridentifier, preferred:true});
// Tipo de BIC    
    if (data.modsmods_modsmods_genre){
        if(data.modsmods_modsmods_genre.indexOf(",")>-1){
            var colles = data.modsmods_modsmods_genre.split(',');
            for (var i = 0; i < colles.length; i++ ) {
                elType.push(colles[i]);
            }
        } else {
             elType.push(data.modsmods_modsmods_genre);
        }
    }
// Título
    var tmpTitle = "";
    if(data.modsmods_modsmods_titleinfomods_title && typeof data.modsmods_modsmods_titleinfomods_title === 'string') {
        tmpTitle = data.modsmods_modsmods_titleinfomods_title;
        tmpTitle = tmpTitle.replace(new RegExp("´", 'g'),"'");
        tmpTitle = tmpTitle.replace(new RegExp("‘", 'g'),"'");
        tmpTitle = tmpTitle.replace(new RegExp("“", 'g'),'"');
        tmpTitle = tmpTitle.replace(new RegExp("”", 'g'),'"');
        tmpTitle = tmpTitle.replace(new RegExp("`", 'g'),"'");
        elTitle.push({type: "main", value: tmpTitle});
    }  
// Abstracto, descripción
    var fullDescription = "";
    if(data.modsmods_modsmods_abstract && typeof data.modsmods_modsmods_abstract === 'string') {
        fullDescription = data.modsmods_modsmods_abstract;
        fullDescription = fullDescription.replace(new RegExp("´", 'g'),"'");
        fullDescription = fullDescription.replace(new RegExp("‘", 'g'),"'");
        fullDescription = fullDescription.replace(new RegExp("“", 'g'),'"');
        fullDescription = fullDescription.replace(new RegExp("”", 'g'),'"');
        fullDescription = fullDescription.replace(new RegExp("`", 'g'),"'");
        elDescrip.push(fullDescription);
    }  
// Palabras Clave
    if(data.oai_dcoai_dc_dcdc_subject && typeof data.oai_dcoai_dc_dcdc_subject === 'string') {
        var palabras = data.oai_dcoai_dc_dcdc_subject;
        palabras = palabras.replace(new RegExp("´", 'g'),"'");
        palabras = palabras.replace(new RegExp("‘", 'g'),"'");
        palabras = palabras.replace(new RegExp("“", 'g'),'"');
        palabras = palabras.replace(new RegExp("”", 'g'),'"');
        palabras = palabras.replace(new RegExp("`", 'g'),"'");
        if (palabras.indexOf(',') > -1){ //revisando si son palabras clave separadas por ","
            var arrklist = palabras.split(',');
            for(var i = 0; i<arrklist.length; i++){
                if(elkeys.indexOf(arrklist[i])==-1){
                    elkeys.push(arrklist[i]);
                }
            }
        } else {  //es una palabra clave
            if(elkeys.indexOf(palabras)==-1){
                elkeys.push(palabras);
            }
        }
        ret.keywords = elkeys; 
    }
// Creadores
    var dc_creators = data.oai_dcoai_dc_dcdc_creator || undefined;
    if (dc_creators) {
        if (dc_creators.indexOf(',') > -1){ //revisando si son creadores separadas por ","
            var arrklist = dc_creators.split(';');
            for(var i = 0; i<arrklist.length; i++){
                elCreator.push(arrklist[i]);
            }
        } else {  //es una palabra clave
            elCreator.push(dc_creators);
        }
    }
// Lenguaje
    if (data.oai_dcoai_dc_dcdc_language) {
        elLang.push(data.oai_dcoai_dc_dcdc_language); 
    }
// Grupo linguistico
    if (data.nota_lengua) {
        elLang2.push(data.nota_lengua); 
    }            
// Lugar. 
    if(data.oai_dcoai_dc_dcdc_coverage){
        ret.lugar = data.oai_dcoai_dc_dcdc_coverage;
    }

    if(data.oai_dcoai_dc_dcdc_lugar){
        if(ret.lugar){
            ret.lugar += ", "+ data.oai_dcoai_dc_dcdc_lugar;
        } else {
            ret.lugar = data.oai_dcoai_dc_dcdc_lugar;
        }
    }
// Generador del BIC        
    var generators = data.oreatom_entryatom_sourceatom_generator || undefined;
    if (generators) {
        if (generators.indexOf(',') > -1){ //revisando si son varios generadores del BIC separados por ","
            var arrklist = generators.split(',');
            for(var i = 0; i<arrklist.length; i++){
                elGenerator.push(arrklist[i]);
            }
        } else {  //un generador del BIC
            elGenerator.push(generators);
        }
    }
    
        // Fecha cronología
    var timeline_date = data.nota_fecha || undefined;
    if (timeline_date && timeline_date.trim().length > 0) {
        ret.timelinedate = {"format": "", "value": timeline_date.trim()};
    }

// Fecha
    var bic_dates = data.fecha || undefined;
    if (bic_dates && bic_dates.trim().length > 0 && bic_dates.trim().toLowerCase() !== "no identificada" && bic_dates.trim().toLowerCase() !== "s/f" && bic_dates.trim().toLowerCase() !== "sin fecha") {
        if (timeline_date && timeline_date.trim().length > 0) {
            ret.datecreated = {"format": "", "value": timeline_date.trim(), note: bic_dates.trim()};
        } else {
            ret.datecreated = {"format": "", note: bic_dates.trim()};
        }
    }
    
    
// Rights digital objects
    var derechos = {};
    if(data.derechos){
        rightsTitle = data.derechos;
        derechos.rightstitle = rightsTitle;
    }
    if(data.declaracion_de_uso){
        rights = data.declaracion_de_uso;
        derechos.description = rights;
    }
    if(data.url_declaracion){
        urlLicense = data.url_declaracion;
        derechos.url = urlLicense;
    }
    if (data.media) {
        dotype.mime = data.media.toLowerCase();
        dotype.name = data.media.toLowerCase();
        derechos.media = dotype;
    } else {
        dotype.mime = "";
        dotype.name = "";
        derechos.media = dotype;
    }

// Digital Objects
    var digObj = data.digital_object || undefined;
    if (digObj) {
        if(digObj.indexOf(",")>-1){
            var arrklist = digObj.split(',');
            for(var i = 0; i<arrklist.length; i++){
                var liga = arrklist[i];
                if(arrklist[i].length>0){
                    var n = liga.lastIndexOf("/");
                    var filename = liga.substring(n+1);
                    n = filename.lastIndexOf(".");
                    var fileext = filename.substring(n+1);
                    var objDO = {};
                    var objMedia = {};
                    objMedia.mime = fileext;
                    objMedia.name = filename;
                    objDO.mediatype = objMedia;
                    var o_rights = {};
                    o_rights.url = urlLicense;
                    if(rightsTitle.length>0){
                        o_rights.rightstitle = rightsTitle;
                    } 
                    if(rights.length>0){
                        o_rights.description = rights;
                    } 
                    objDO.rights = o_rights;
                    objDO.url = doURL+arrklist[i];
                    dObjs.push(objDO);
                }
            }
        } else {
            if(digObj.length>0){
                var n = digObj.lastIndexOf("/");
                var filename = liga.substring(n+1);
                n = filename.lastIndexOf(".");
                var fileext = filename.substring(n+1);
                var objDO = {};
                var objMedia = {};
                objMedia.mime = fileext;
                objMedia.name = filename;
                objDO.mediatype = objMedia;
                var o_rights = {};
                o_rights.url = urlLicense;
                if(rightsTitle.length>0){
                    o_rights.rightstitle = rightsTitle;
                } 
                if(rights.length>0){
                    o_rights.description = rights;
                } 
                objDO.rights = o_rights;
                objDO.url = doURL+digObj;
                dObjs.push(objDO);
            } else {
                ret.forIndex = false;
            }
        }
    } else {
        ret.forIndex = false;
    }

    // Publisher
    ret.publisher = "";
    if(data.oai_dcoai_dc_dcdc_publisher){
        ret.publisher = data.oai_dcoai_dc_dcdc_publisher;
    }

    // Holder
    if(data.institucion){
        arrHolder.push(data.institucion);
    }

    // Thumbnail
    ret.resourcethumbnail = "";
    if(data.thumbnail){
        //  /storage/inali/thumbnails/620.jpg
        var strthumbnail  = data.thumbnail;
        //sstrthumbnail = strthumbnail.replace("/storage/","");
        ret.resourcethumbnail = doURL + strthumbnail;
    }

    ret.rights = derechos;
    ret.lang = elLang;
    ret.grplang = elLang2;
    ret.digitalObject = dObjs;
    ret.creator = elCreator;
    ret.identifier = idArray;
    ret.oaiid = data.oaiid;
    ret.generator = elGenerator;  // Pertenece a la colección
    ret.recordtitle = elTitle;
    ret.resourcetype = elType;
    if(arrHolder.length===0){
        arrHolder.push("Instituto Nacional de Lenguas Indígenas");
    }
    ret.holder = arrHolder;
    ret.description = elDescrip;
    ret.resourcestats= {"views":0};
    ret.indexcreated = Date.now();
    ret.destacado = false;

    return ret;
}
```
 
### Procesamiento y transformación

En el siguiente segmento de código Java se pueda ver que se carga el Script de transformación y la información se dejan en un DataObject, si este objeto ya existe en la base de datos se actualiza la información y si no es agregado. Este código es una parte de una clase Java de un TimerTask que se ejecuta hasta que termina de de procesar los elementos de la fuente de datos.

```java
            log.trace("\n\n\n>>>>>>>>>> TRANSFORMING <<<<<<<<<<<<<<<<<\n\n\n");
            String idScript = extractorDef.getString("transScript");
            SWBDataSource dsTScript = engine.getDataSource("TransformationScript");
            DataObject doTS = dsTScript.fetchObjById(idScript);
            String scriptsrc = doTS.getString("script");
            ScriptEngineManager factory = new ScriptEngineManager();
            long numItemsIndexed = 0;
            long numItemsDeleted = 0;
            if (null != scriptsrc && scriptsrc.trim().length() > 0 && (getStatus() == STATUS.STOPPED || getStatus() == STATUS.FINISHED
                    || getStatus() == STATUS.LOADED)) {
                extractorDef.put("status", STATUS.PROCESSING.name());
                dsExtract.updateObj(extractorDef);
                ScriptEngine screngine = factory.getEngineByName("JavaScript");
                DataObjectScriptEngineMapper mapper = new DataObjectScriptEngineMapper(screngine, scriptsrc);
                //Generar el nuevo DataObject combinado por cada prefix
                try {
                    //Create index in spanish language
                    IndexOptions opts = new IndexOptions();
                    opts.defaultLanguage("spanish");

                    DB db = ExtractorManager.client.getDB(extractorDef.getString("name").toUpperCase());
                    DBCollection objects = db.getCollection("fullobjects");
                    MongoCollection mcoll = Util.MONGODB.getMongoClient().getDatabase(extractorDef.getString("name").toUpperCase()).getCollection("TransObject");
                    mcoll.dropIndexes();
                    mcoll.createIndex(Indexes.compoundIndex(Indexes.text("identifier.value"), Indexes.text("recordtitle.value"), Indexes.text("description"), Indexes.text("oaiid"),Indexes.text("culturaoaiid")), opts);
                    SWBDataSource transobjs = engine.getDataSource("TransObject", extractorDef.getString("name").toUpperCase());
                    DataObject dobj = null;

                    try {
                        DBCursor cursor = objects.find();
                        while (null != cursor && cursor.hasNext()) {
                            if (getStatus() == STATUS.STOPPED || getStatus() == STATUS.ABORTED) {
                                break;
                            }
                            DBObject next = cursor.next();
                            //Se tiene que hacer el llamado al proceso de transformación validando si el objeto está eliminado "deleted"
                            String str_deleted = (String) next.get("status");
                            if (null != str_deleted && str_deleted.equals("deleted")) {
                                numItemsDeleted++;
                                continue;
                            }
                            dobj = (DataObject) DataObject.parseJSON(next.toString());
                            String annotationKey = dobj.getString("oaiid", "").replace(":", "_").replace("/", "__");
                            dobj.put("annKey", annotationKey);
                            try {
                                DataObject result = mapper.map(dobj);
                                HashMap<String, String> hmmaptable = Util.SWBForms.loadExtractorMapTable(engine, extractorDef);
                                // Mapeo de propiedades definidas en la tabla con los a encontrar en los catálogos 
                                // Se actualizan las propiedades del DataObject
                                if (!hmmaptable.isEmpty()) {
                                    Util.SWBForms.findProps(result, hmmaptable, engine);
                                }
                                if(!result.containsKey("forIndex")){
                                    result.put("forIndex", true);
                                }
                                
                                DataObject r = new DataObject();
                                DataObject data = new DataObject();
                                r.put("data", data);
                                data.put("oaiid", result.getString("oaiid"));

                                DataObject ret = transobjs.fetch(r);
                                DataList rdata = ret.getDataObject("response").getDataList("data");
                                DataObject dobjnew = null;
                                if (!rdata.isEmpty()) {
                                    //Se actualiza la información del objeto existente
                                    DataObject dobjrdata = (DataObject) rdata.get(0);
                                    result.put("_id",dobjrdata.getString("_id"));
                                    dobjnew = transobjs.updateObj(result);
                                } else {
                                    //Se agrega nuevo registro
                                     dobjnew = transobjs.addObj(result); 
                                }
                                numItemsIndexed++;
                            } catch (Exception e) {
                                log.error("Error en el mapeo...");
                                e.printStackTrace(System.out);
                            }

                            if (numItemsIndexed % 1000 == 0 && numItemsIndexed > 0) {
                                log.trace("Items Indexed: " + numItemsIndexed);
                            }
                        }
                        cursor.close();
                        log.trace("Total Items Indexed: " + numItemsIndexed);
                        log.trace("Total Items Deleted: " + numItemsDeleted);

                        //eliminando colección fullobjects
                        objects.drop();
                    } catch (Exception e) {
                        log.error("Error al indexar\n", e);
                    }
                    extractorDef.put("status", STATUS.FINISHED.name());
                    extractorDef.put("indexed", numItemsIndexed);
                    dsExtract.updateObj(extractorDef);

                } catch (Exception e) {
                    log.error("Error al procesar la Base de Datos", e);
                    extractorDef.put("processed", numItemsIndexed);
                    dsExtract.updateObj(extractorDef);
                }
            }
```
 