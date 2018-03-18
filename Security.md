## Server Security
BlueNimble Server (Api Gateway or Node Runtime) is accessible through network protocols exposed by the installed plugins. By default, there is only the [inbound-http](https://github.com/bluenimble/serverless/tree/master/plugins/bluenimble-plugin-inbound.http.jetty) plugin providing access to the server through the http protocol.

## Configuring SSL
Edit [Http Plugin Descriptor](https://github.com/bluenimble/serverless/blob/master/plugins/bluenimble-plugin-inbound.http.jetty/src/main/resources/plugin.json)

    "ssl": {
        "port": "[ vars.plugins.https.port | '8443' ]",
        "keystore": "[ vars.plugins.https.keystore | '' ]",
        "password": "[ vars.plugins.https.password | '' ]"
    }

Set the https port number (default to 8443), the keystore JKS file (relative to the plugin home directory) and the keystore/key password. The http plugin supports only the JKS store type, there is plans to support PKCS12 in the near future.

If you have installed custom plugins from BlueNimble Marketplace or from the community, please make sure to visit specific documentation and read their guidelines to secure server communication.

## Securing the Management API
When you install BlueNimble for the first time, either through sources or binaries, the management api is not secured to allow you to download the playground keys. 

The Management API and the install web page is just an api like any other custom api you careate for your needs. To secure it, edit the 3 services (endpoints) below and remove **security->enabled** or set to **false** since it's default to true.

- [Describe Instance Service](https://github.com/bluenimble/serverless/blob/master/apis/bluenimble-apis-mgm/src/main/resources/resources/services/instance/Describe.json)
- [Download Space Keys Service](https://github.com/bluenimble/serverless/blob/master/apis/bluenimble-apis-mgm/src/main/resources/resources/services/spaces/DownloadKeys.json)
- [Get Resource Service](https://github.com/bluenimble/serverless/blob/master/apis/bluenimble-apis-mgm/src/main/resources/resources/services/static/GetResource.json)
 
  

