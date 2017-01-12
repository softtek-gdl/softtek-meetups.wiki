**Pre condiciones.**

Deben tener instalado todo el software necesario para el desarrollo del proyecto.
* Git
* Maven
* Gradle
* Bower
* Java
Obtener el proxie indicado para su caso especifico.
* Para entornos hp, es posible obtener el proxie entrando al explorer, internet options, ir a la pestaña conections, Lan Settings, copiar el addres y colocarlo en la barra de direcciones, ahi mostrará el host y puerto. Para este ejemplo utilizo las correspondientes para HPE.

**Configuraciones necesarias.**

_Maven_
Editar archivo settings.xml, generalmente localizado en la carpeta conf, en donde fue instalado maven.
Localizar la etiqueta proxies, descomentarla y agregar el proxie. Por ejemplo:

  <proxies>
    <proxy>
      <host>web-proxy.houston.hpecorp.net</host>
      <port>8080</port>
    </proxy>
  </proxies>

_Gradle_
Se debe editar el archivo gradle el archivo gradle.properties usualmente localizado en la carpeta .gradle dentro del home de su usuario, agregando el proxy.

```bash
## Proxy setup
systemProp.proxySet="true"
systemProp.http.keepAlive="true"
systemProp.http.proxyHost=web-proxy.houston.hpecorp.net
systemProp.http.proxyPort=8080

systemProp.https.keepAlive="true"
systemProp.https.proxyHost=web-proxy.houston.hpecorp.net
systemProp.https.proxyPort=8080
## end of proxy setup
```

En este caso es posible ejecutar sin configurar el proxy usando los siguientes parametros:

```bash
-Dhttp.proxyHost=web-proxy.houston.hpecorp.net -Dhttp.proxyPort=8080
-Dhttps.proxyHost=web-proxy.houston.hpecorp.net -Dhttps.proxyPort=8080
```

Notesé que tienen que agregarse configuraciones para http y https.

_Bower_

En este caso editar el archivo .bowerrc y agregar la configuración del proxy

```groovy
{
    "directory": "app/bower_components",
    "registry": "http://bower.herokuapp.com",
    "proxy": "http://web-proxy.houston.hpecorp.net:8080",
    "https-proxy": "https://web-proxy.houston.hpecorp.net:8080"
}
```


