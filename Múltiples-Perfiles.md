Soporte para el manejo de múltiples perfiles para un mismo usuario. Esto es que un mismo usuario puede contar con varios perfiles o roles y en base a esto la aplicación mostrará variantes del menú de acuerdo al perfil seleccionado. En la Figura 1 se muestra la solicitud de las credenciales del usuario.

![Solicitud de Credenciales de Acceso](img/multiple1.png)
_**Figura 1.** Solicitud de Credenciales de Acceso_ 

Después de la validación si el usuario cuenta con múltiples perfiles se despliegan y se tendría que seleccionar uno. En la Figura 2, se muestra las diferentes opciones de perfiles.

![Selección de Perfil](img/multiple2.png)
_**Figura 2.** Selección de Perfil_

Para que la aplicación se comporte de esta manera se modificó el Login y se agregó una relación de usuario-rol para definir los perfiles. En la Figura 3, se muestra un ejemplo de definición de los diferentes perfiles asociados a un mismo usuario.

![Definición de Perfiles](img/multiple3.png)
_**Figura 3.** Definición de Perfiles_

### Pasos a seguir para soportar Múltiples Perfiles

Se tendría que definir un DataSource en dónde se definan los diferentes perfiles que se le puedan asignar al usuario.

1. Definir colección o DataSource de usuarios. En el siguiente segmento de código se muestra la definición de esta tabla con todas las propiedades a manejar. Ésta definición cuenta con validadores de tipo de datos o que cumplan algún formato.

```json
eng.dataSources["usuario"] = {
    scls: "usuario",
    modelid: "SWBForms",
    dataStore: "mongodb",
    dataSourceBase: "_suri:SWBForms:DataSource:usuario",
    displayField: "username",
    fields: [
        {name: "enabled", title: "enabled", type: "boolean"},
        {name: "id", title: "Id", type: "string", stype: "autogen", editorType: "StaticTextItem"},
        {name: "username", title: "Nombre de usuario", type: "string", required: true, validators: [eng.validators["unique"],eng.validators["id"],eng.validators["NoVacioObligatorio"]]},
        {name: "email", title: "Correo Electrónico Personal", type: "string", validators: [eng.validators["email"]]},
        {name: "password", title: "Contraseña", type: "password", required: true, validators: [eng.validators["passwordFuerte"]]},
        {name: "password_conf", title: "Confirmar contraseña", type: "password", required: false},
        {name: "ap_paterno", title: "Primer Apellido", type: "string", required: true, validators: [eng.validators["nombreValido"],eng.validators["minimo2"],eng.validators["NoVacioObligatorio"]]},
        {name: "ap_materno", title: "Segundo Apellido", type: "string", validators: [eng.validators["nombreValido"],eng.validators["minimo2"]]},
        {name: "nombre", title: "Nombre(s)", type: "string", required: true, validators: [eng.validators["nombreValido"],eng.validators["minimo2"],eng.validators["NoVacioObligatorio"]]},
        {name: "fecha_nacimiento", title: "Fecha de Nacimiento", type: "date", required: true, useTextField: true, useMask: true, validators: [eng.validators["fechaMenorActual"]]},
        {name: "fecha_nac_valida", title: "Fecha Exacta", type: "boolean"},
        {name: "lugar_nacimiento_id", title: "Lugar de Nacimiento", type: "int", required: true, stype: "select", dataSource: "cat_estado", valueField: "id"},
        {name: "sexo", title: "Sexo", type: "string", required: true, stype: "select", dataSource: "voc_sexo", valueField: "id"},
        {name: "curp", title: "CURP", type: "string", required: true, validators: [eng.validators["unique"],eng.validators["curp"]], mask: ">LLLL######LLLLLLAA"},
        {name: "rfc", title: "RFC", type: "string", required: true, validators: [eng.validators["rfc"]], mask: ">LLLL######AAA"},
        {name: "fullname", title: "Nombre Completo", type: "string"},
        {name: "cedula", title: "Cédula", type: "string", required: true, helpText: "Registrar todos los dígitos de la cédula profesional. En su defecto registrar 0 (“cero”) que es equivalente a “SIN CÉDULA”", mask: "##########"}
    ],
};
```

2. Definir colección en dónde se realice la asignación de estos perfiles al usuario. En el siguiente segmento de código JSON se muestra la definición de esta tabla con todas las propiedades para esto. Los perfiles dependerán de si se les capturan los datos adicionales como Estado, Jurisdicción, Entidad y/o Empresa.

```json
eng.dataSources["usuario_rol"] = {
    scls: "usuario_rol",
    modelid: "SWBForms",
    dataStore: "mongodb",
    dataSourceBase: "_suri:SWBForms:DataSource:usuario_rol",
    fields: [
        {name: "usuario_id", title: "Usuario", type: "string", dataSource: "usuario", stype: "select", valueField: "id"},
        {name: "rol", title: "Rol", type: "string", required: true, dataSource: "Roles", stype: "select", valueField: "id"},
        {name: "estado_id", title: "Estado", type: "int", dataSource: "cat_estado", stype: "select", valueField: "id", changed: "form.clearValue('jurisdiccion_id');form.clearValue('unidad_id');"},
        {name: "jurisdiccion_id", title: "Jurisdicción", type: "long", dataSource: "cat_jurisdiccion", stype: "select", valueField: "id", getFilterCriteria: function () {
    var obj = eng.getUser().estado_id?eng.getUser().estado_id:this.form ? this.form.getValue("estado_id") : this.grid.getEditedCell(this.rowNum, "estado_id");
    return {entidad_id:obj};
}, changed: "form.clearValue('unidad_id');"},
        {name: "unidad_id", title: "Empresa", type: "string", dataSource: "unidad", stype: "select", valueField: "id", getFilterCriteria: function () {
    var obj = eng.getUser().jurisdiccion_id?eng.getUser().jurisdiccion_id:this.form ? this.form.getValue("jurisdiccion_id") : this.grid.getEditedCell(this.rowNum, "jurisdiccion_id");
    return {jurisdiccion_id:obj};
}},
    ],
};
```
 
3. Para mostrar la lista de perfiles diferentes que cuenta el usuario, se tiene que modificar el archivo ```/admin/login.jsp```, en donde se validan las credenciales del usuario, si son correctas y sólo cuenta con un perfil accede directamente a este sin necesidad de presentarle la lista de perfiles; si es correcto las credenciales y cuenta con múltiples perfiles, se le mostrará una lista para que el usuario seleccione uno para ser utilizado en esa sesión.


```java
 
<%@page contentType="text/html" pageEncoding="UTF-8"
            %><%@page import="org.semanticwb.datamanager.utils.TokenGenerator"
            %><%@page import="org.semanticwb.datamanager.*"
            %><%@page import="java.util.*"
            %><%@page import="java.time.*"
            %><%@page import="java.text.*"
            %><%@page import=" java.lang.ref.ReferenceQueue"
            %><%@page import=" java.lang.ref.SoftReference"
            %><%@page import=" java.util.concurrent.ConcurrentHashMap"
%><%!
    static public SoftCache<String,Integer> userLock = new SoftCache(50, 3*60*1000);
%><%
    String contextPath = request.getContextPath();
    SWBScriptEngine eng=DataMgr.initPlatform("/admin/ds/admin.js",session); 
    eng.setDisabledDataTransforms(false);
    String username=request.getParameter("username");
    String password=request.getParameter("password");    
    String uid=request.getParameter("uid");
    String acc=request.getParameter("acc"); 
    DataObject usuario=null;    
    
    String errorMgs="";
    
    if(null!=request.getParameter("logout")){
        request.getSession().invalidate();
        response.sendRedirect(contextPath + "/");
    }

    if(username!=null && password!=null)
    {     
        
        Integer attempts=userLock.get(username);
        if(attempts==null || attempts<=5){           
            SWBDataSource ds=eng.getDataSource("usuario");  
            DataObject r=new DataObject();
            DataObject data=new DataObject();
            r.put("data", data);
            data.put("username", username);
            data.put("password", password);
            //System.out.println("query"+r);
            DataObject ret=ds.fetch(r);
            //System.out.println("model:"+ds.getModelId());

            DataList rdata=ret.getDataObject("response").getDataList("data");

            //System.out.println("rdata"+rdata);
            if(null!=rdata && !rdata.isEmpty())
            {
                usuario=rdata.getDataObject(0);
    /*          
                    DataObject user=new DataObject();

                session.setAttribute("_USER_", user);
                String path=(String)request.getAttribute("servletPath");
                if(path==null || path.equals("/login"))path="/";

                response.sendRedirect(contextPath+path);
                return;
                */  
                //System.out.println(usuario);
              boolean cuentaActiva =  usuario.getBoolean("active",false);
              boolean cuentaExpirada =  usuario.getBoolean("account_expired",false);
              boolean cuentaBloqueada =  usuario.getBoolean("account_locked",false);
              boolean contraExpirada =  usuario.getBoolean("password_expired",false);
              boolean bloquearCuenta =  usuario.getBoolean("bloquear_cuenta",false);
              if(!cuentaActiva){
                usuario = null;
                errorMgs = "Su cuenta ha sido desactivada, contacte a su administrador.";
              }else if(cuentaExpirada){
                usuario = null;
                errorMgs = "Su cuenta expiró, contacte a su administrador.";
              }else if(cuentaBloqueada){
                usuario = null;
                errorMgs = "Su cuenta esta bloqueada, contacte a su administrador.";
              }else if(contraExpirada){
                usuario = null;
                errorMgs = "Su contraseña expiró, contacte a su administrador.";
              }else if(bloquearCuenta){

                  boolean isTemporalOver = false;
                  DateFormat localFormat = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss");
                  localFormat.setTimeZone(TimeZone.getTimeZone("UTC"));
                  Date dx = localFormat.parse(usuario.getString("fecha_bloquear_cuenta"));
                  if(dx != null){
                      Date d = new Date();
                      isTemporalOver = dx == null ? false : d.compareTo(dx) > 0;
                  }
                  if(isTemporalOver){
                      usuario = null;
                      errorMgs = "Su cuenta ha sido bloqueada, contacte a su administrador.";
                  }
              }

            }else
            {
                errorMgs="Error al validar credenciales...";
                if (userLock.get(username)==null){
                    userLock.put(username,1);
                }else{
                    userLock.put(username,userLock.get(username)+1);                
                }
                if(userLock.get(username)>=5){
                    errorMgs +="Su cuenta ha sido bloqueada, por exceso de intentos";
                }
            }
        }else
        {
            errorMgs="Su cuenta ha sido bloqueada, por exceso de intentos";
        }            
    }
    if(acc!=null && uid!=null)
    {
        usuario=eng.getDataSource("usuario").fetchObjByNumId(uid);
        DataObject user=new DataObject();
        String type=acc.substring(0,3);
        String val=acc.length()>3?acc.substring(4):"";
        
        user.addParam("username", usuario.getString("username"));
        user.addParam("email", usuario.getString("email"));
        user.addParam("fullname", usuario.getString("ap_paterno","-")+" "+usuario.getString("ap_materno","-")+" "+usuario.getString("nombre","-"));
        user.addParam("usuario_id", usuario.getString("id"));
        DataList roles=new DataList();
        user.addParam("roles", roles);
         
        user.addParam("rol", type);
        
        SWBDataSource dsur=eng.getDataSource("usuario_rol");  
        DataObject query=new DataObject();
        query.addSubObject("data").addParam("usuario_id",usuario.getString("id"));
        DataObjectIterator it=dsur.find(query);
        while(it.hasNext())
        {
            DataObject user_role=it.next();
            String rol=user_role.getString("rol");
            int estado=user_role.getInt("estado_id");
            long jurisdiccion=user_role.getLong("jurisdiccion_id");
            String unidad=user_role.getString("unidad_id");               
        
            if(type.equals("glb") && estado==0 && jurisdiccion==0 && unidad==null)
            {
                roles.add(rol);
                user.addParam("rol", rol);
                user.addParam("context","Administrador General");
            }else if(type.equals("est") && jurisdiccion==0 && unidad==null)
            {
                if(val.equals(""+estado))
                {
                    roles.add(rol);
                    user.addParam("rol", rol);
                    user.addParam("estado_id", estado);
                        user.addParam("context",eng.getDataSource("cat_estado").fetchObjByProp("id",estado,DataObject.EMPTY).getString("descripcion",""));
                }
            }else if(type.equals("jur") && unidad==null)
            {
                if(val.equals(""+jurisdiccion))
                {
                    roles.add(rol);
                    user.addParam("rol", rol);
                    user.addParam("estado_id", estado);
                    user.addParam("jurisdiccion_id", jurisdiccion);
                        user.addParam("context",
                        eng.getDataSource("cat_estado").fetchObjByProp("id",estado,DataObject.EMPTY).getString("descripcion","")
                        +" / " +
                        eng.getDataSource("cat_jurisdiccion").fetchObjByProp("id",jurisdiccion,DataObject.EMPTY).getString("jurisdiccion","")
                    );
                }                
            }else if(type.equals("uni"))
            {
                if(val.equals(""+unidad))
                {
                    roles.add(rol);
                    user.addParam("rol", rol);
                    user.addParam("estado_id", estado);
                    user.addParam("jurisdiccion_id", jurisdiccion);
                    user.addParam("unidad_id", unidad);
                        user.addParam("context",
                        eng.getDataSource("cat_estado").fetchObjByProp("id",estado,DataObject.EMPTY).getString("descripcion","")
                        +" / " +
                        eng.getDataSource("cat_jurisdiccion").fetchObjByProp("id",jurisdiccion,DataObject.EMPTY).getString("jurisdiccion","")
                        +" / " +
                        eng.getDataSource("unidad").fetchObjByProp("id",unidad,DataObject.EMPTY).getString("nombre_unidad","")
                    );
                }
                
            }
        }                          
        //out.println(user);
        
        session.setAttribute("_USER_", user);
        String path=(String)request.getAttribute("servletPath");
        if(path==null || path.equals("/login"))path="/";
        response.sendRedirect(contextPath+path);        
        return;
    }
%>
<html>
    <head>
        <meta charset="UTF-8">
        <title><%=eng.getAppName()%> | Log in</title>
        <meta content='width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no' name='viewport'>
        <!-- Bootstrap 3.3.4 -->
        <link href="<%=contextPath%>/static/admin/bower_components/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" type="text/css" />    
        <!-- Font Awesome Icons -->
        <link href="<%=contextPath%>/static/admin/bower_components/font-awesome/css/font-awesome.min.css" rel="stylesheet" type="text/css" />
        <!-- Theme style -->
        <link href="<%=contextPath%>/static/admin/dist/css/AdminLTE.min.css" rel="stylesheet" type="text/css" />
        <!-- iCheck -->
        <link rel="stylesheet" href="<%=contextPath%>/static/admin/plugins/iCheck/square/blue.css">    
        <link href="<%=contextPath%>/admin/css/login.css" rel="stylesheet" type="text/css" />
    </head>
    <body class="login-page">
        <div class="login-box">
            <div class="login-logo">
                <a href="<%=contextPath%>/"><img src="<%=contextPath%>/admin/img/logo.png" width="320" alt="<%=eng.getAppName()%>"></a>
            </div><!-- /.login-logo -->
            <div class="login-box-body">
                <%if(usuario==null){%>        
                <p class="login-box-msg">Introduce tus credenciales para comenzar tu sesión</p>
                <%if(errorMgs.length()>0){%><p class="login-box-msg"><code><%=errorMgs%></code></p><%}%>
                <form action="" method="post" target="_top">
                    <div class="form-group has-feedback">
                        <input type="text" name="username" class="form-control" placeholder="Usuario" required/>
                        <span class="glyphicon glyphicon-user form-control-feedback"></span>
                    </div>
                    <div class="form-group has-feedback">
                        <input type="password" name="password" class="form-control" placeholder="Contraseña" required/>
                        <span class="glyphicon glyphicon-lock form-control-feedback"></span>
                    </div>
                    <div class="row">
                        <div class="col-xs-8">    
                            <!--
                            <div class="checkbox icheck">
                              <label>
                                <input type="checkbox" name="remember"> Recordarme
                              </label>
                            </div>       
                            -->
                        </div><!-- /.col -->              
                        <div class="col-xs-4">
                            <button type="submit" class="btn btn-primary btn-block btn-flat">Entrar</button>
                        </div><!-- /.col -->
                    </div>
                </form>
                <!--
                        <div class="social-auth-links text-center">
                          <p>- OR -</p>
                          <a href="#" class="btn btn-block btn-social btn-facebook btn-flat"><i class="fa fa-facebook"></i> Sign in using Facebook</a>
                          <a href="#" class="btn btn-block btn-social btn-google-plus btn-flat"><i class="fa fa-google-plus"></i> Sign in using Google+</a>
                        </div><!-- /.social-auth-links -->

        <!--<a href="<%=contextPath%>/passwordRecovery">Olvidé mi contraseña</a><br>-->
                <%}else{
                        SWBDataSource dsur=eng.getDataSource("usuario_rol");  
                        DataObject query=new DataObject();
                        query.addSubObject("data").addParam("usuario_id",usuario.getString("id"));
                        DataObjectIterator it=dsur.find(query);
                        boolean global=false;
                        DataList estados=new DataList();
                        DataList jurisdicciones=new DataList();
                        DataList unidades=new DataList();
                        while(it.hasNext())
                        {
                            DataObject user_role=it.next();
                            int estado=user_role.getInt("estado_id");
                            long jurisdiccion=user_role.getLong("jurisdiccion_id");
                            String unidad=user_role.getString("unidad_id");
                            if(!estados.contains(estado))
                            {
                              if(estado==0)global=true;
                              else if(jurisdiccion==0 && unidad==null)estados.add(estado);
                            }
                            if(!jurisdicciones.contains(jurisdiccion) && jurisdiccion>0 && unidad==null)jurisdicciones.add(jurisdiccion);
                            if(!unidades.contains(unidad) && unidad!=null)unidades.add(unidad);
                            //out.println(user_role);
                        }
                        //out.println("estados:"+estados);
                        //out.println("jurisdicciones:"+jurisdicciones);
                        //out.println("unidades:"+unidades);
                %>        
                <div class="box-body">
                    <form action="" method="post" target="_top">
                        <input type="hidden" name="uid" value="<%=usuario.getNumId()%>">
                        <table class="table table-bordered">
                            <tbody>
                                <tr>
                                    <th>Acceso</th>
                                    <th style="width:200px">Descripción</th>
                                    <th>Selección</th>
                                </tr>
                                <%
                                        if(global){
                                %>              
                                <tr>
                                    <td>Global</td>
                                    <td></td>
                                    <td align="center"><span class="badge bg-red"><input name="acc" type="radio" value="glb"></span></td>
                                </tr>
                                <%
                                    }
                                    if(estados.size()>0)
                                    {
                                %>              
                                <tr>
                                    <td rowspan=<%=estados.size()%>>Estatal</td>
                                    <%
                                            boolean first=true;
                                            for(Object val:estados)
                                            {      	
                                                String disp=eng.getDataSource("cat_estado").fetchObjByProp("id",val,DataObject.EMPTY).getString("descripcion","-");
                                                if(!first)out.println("              <tr>");
                                    %>                
                                    <td><%=disp%></td>
                                    <td align="center"><span class="badge bg-yellow"><input name="acc" type="radio" value="est_<%=val%>"></span></td>
                                </tr>
                                <%
                                            first=false;
                                        }
                                    }
                                    if(jurisdicciones.size()>0)
                                    {
                                %>              
                                <tr>
                                    <td rowspan=<%=jurisdicciones.size()%>>Jurisdicción</td>
                                    <%
                                            boolean first=true;
                                            for(Object val:jurisdicciones)
                                            {      	
                                                String disp=eng.getDataSource("cat_jurisdiccion").fetchObjByProp("id",val,DataObject.EMPTY).getString("jurisdiccion","-");
                                                if(!first)out.println("              <tr>");
                                    %>                
                                    <td><%=disp%></td>
                                    <td align="center"><span class="badge bg-blue"><input name="acc" type="radio" value="jur_<%=val%>"></span></td>
                                </tr>
                                <%
                                            first=false;
                                        }
                                    }
                                    if(unidades.size()>0)
                                    {
                                %>              
                                <tr>
                                    <td rowspan=<%=unidades.size()%>>Unidad Médica</td>
                                    <%
                                            boolean first=true;
                                            for(Object val:unidades)
                                            {      	
                                                String disp=eng.getDataSource("unidad").fetchObjByProp("id",val,DataObject.EMPTY).getString("nombre_unidad","-");
                                                if(!first)out.println("              <tr>");
                                    %>                
                                    <td><%=disp%></td>
                                    <td align="center"><span class="badge bg-green"><input name="acc" type="radio" value="uni_<%=val%>"></span></td>
                                </tr>
                                <%
                                            first=false;
                                        }
                                    }
                                %>              
                            </tbody>
                        </table>
                        <div class="row">
                            <div class="col-xs-8">    
                                <!--
                                <div class="checkbox icheck">
                                  <label>
                                    <input type="checkbox" name="remember"> Recordarme
                                  </label>
                                </div>       
                                -->
                            </div><!-- /.col -->              
                            <div class="col-xs-4">
                                <button type="submit" class="btn btn-primary btn-block btn-flat">Entrar</button>
                            </div><!-- /.col -->
                        </div>
                    </form>          
                </div>     
                <%}%>

            </div><!-- /.login-box-body -->
        </div><!-- /.login-box -->

        <!-- jQuery 2.1.4 -->
        <script src="<%=contextPath%>/static/admin/bower_components/jquery/dist/jquery.min.js"></script>
        <!-- Bootstrap 3.3.2 JS -->
        <script src="<%=contextPath%>/static/admin/bower_components/bootstrap/dist/js/bootstrap.min.js" type="text/javascript"></script>  
        <!-- iCheck -->
        <script src="<%=contextPath%>/static/admin/plugins/iCheck/icheck.min.js" type="text/javascript"></script>
        <script>
            $(function () {
                $('input').iCheck({
                    checkboxClass: 'icheckbox_square-blue',
                    radioClass: 'iradio_square-blue',
                    increaseArea: '20%' // optional
                });
            });
        </script>
    </body>
</html>
<%!
/**
 * Garbage collectable Cache This cache will hold up its elements as long as
 * there are no Memory problems, when it will be reduced to the last HARD_SIZE
 * elements used
 *
 * @author http://sergiomartinez.mx @SuperSerch Note: base on Dr. Heinz M.
 * Kabutz http://www.javaspecialists.eu/archive/Issue015.html
 * @param <String> All references to cached objects should be String
 * @param <V> Kind of object to store in this cache
 */
private static class SoftCache<String, V> extends AbstractMap<String, V> {

    private final Map<String, SoftReference<V>> hash = new ConcurrentHashMap<>();
    private final int HARD_SIZE;
    private final long TTL;
    private final LinkedList hardCache = new LinkedList();
    private final ReferenceQueue queue = new ReferenceQueue();

    /**
     * Creates a Garbage collectable cache HARD_SIZE defaults to 100 elements
     */
    public SoftCache() {
        this(100, 60000);
    }

    /**
     * Creates a Garbage collectable cache
     *
     * @param HARD_SIZE size of the minimum expression of this cache
     */
    public SoftCache(int HARD_SIZE, long TTL) {
        this.HARD_SIZE = HARD_SIZE;
        this.TTL = TTL;
    }

    /**
     * obtains a cached V object of key if it hasn't been garbage collected
     *
     * @param key key to search
     * @return V cached Object or null if garbage collected
     */
    @Override
    public V get(Object key) {
        V result = null;
        //we get the softReference
        SoftReference<V> soft_ref = hash.get(key);
        if (null != soft_ref) {
            //we try to get the actual object
            if (((SoftValue) soft_ref).isOld(TTL)) { //All elements are wrapped into SoftValue so the GC can colect them
                hash.remove(key);
            }
            result = soft_ref.get();
            if (null == result) {
                //if already GCed we simply clean it up
                hash.remove(key); //Even though we know the key sill allways be String, the AbstractMap ask for an Object key
            } else {
                //we add it to the hardcache
                synchronized (hardCache) {
                    hardCache.addFirst(result);
                    if (hardCache.size() > HARD_SIZE) {
                        //we remove the lastone to keep it in size
                        hardCache.removeLast();
                    }
                }
            }
        }
        return result;
    }

    //Internal Class to keep track of keys and values
    private class SoftValue extends SoftReference {

        private final Object key;
        private final long created = System.currentTimeMillis();

        public SoftValue(Object referent, Object key, ReferenceQueue q) {
            super(referent, q);
            this.key = key;
        }

        public boolean isOld(long TTL) {
            return (created + TTL) < System.currentTimeMillis();
        }

    }

    //Cache clean up of garbage collected elements,
    //when an element is GCed, the GC puts it into queue
    private void processQueue() {
        SoftValue sv;
        synchronized (queue) {
            while ((sv = (SoftValue) queue.poll()) != null) {
                hash.remove(sv.key);
            }
        }
    }

    /**
     * Puts an element into the cache
     *
     * @param key key of the element
     * @param value Object to cache
     * @return previous value stored with the same key or null if that key has
     * not been used
     */
    @Override
    public V put(String key, V value) {
        processQueue();
        return (V) hash.put(key, new SoftValue(value, key, queue));
    }

    /**
     * Removes an Object from the cache
     *
     * @param key key of the object to remove
     * @return the Object associated with the key or null if not existed or
     * garbage collected
     */
    @Override
    public V remove(Object key) {
        processQueue();
        SoftReference<V> value = hash.remove(key);
        return (null == value) ? null : value.get();
    }

    /**
     * Clears the cache
     */
    @Override
    public void clear() {
        synchronized (hardCache) {
            hardCache.clear();
        }
        processQueue();
        hash.clear();
    }

    /**
     * Number of cached elements
     *
     * @return number of cached elements
     */
    @Override
    public int size() {
        processQueue();
        return hash.size();
    }

    /**
     * as this element might change the behavior of garbage collection of
     * internal objects has been disabled
     *
     * @return throws UnsupportedOperationException
     */
    @Override
    public Set entrySet() {
        throw new UnsupportedOperationException();
    }

}
%>
```

4. Lo siguiente que se tiene que hacer es un filtrado y/o asignación de los valores con los que cuenta el usuario de acuerdo al perfil seleccionado. Para ésto se tiene que definir un DataProcessor que haga lo siguiente. En la sección del Request del DataProcessor se tiene que alinear los valores del usuario al request para que de ésta forma filtre o asigne estos valores para las tres acciones de Add, Update y Remove en la configuración del DataProcessor.

```javascript
function(request, dataSource, action, trxParams){
    if(this.user && this.user.estado_id)request.data.estado_id=this.user.estado_id;
    if(this.user && this.user.jurisdiccion_id)request.data.jurisdiccion_id=this.user.jurisdiccion_id;
    if(this.user && this.user.unidad_id)request.data.unidad_id=this.user.unidad_id;
    return request;
}
``` 