## Server Security
BlueNimble Server (Api Gateway or Node Runtime) is accessible through network protocols exposed by the installed plugins. By default, there is only the [inbound-http](https://github.com/bluenimble/serverless/tree/master/plugins/bluenimble-plugin-inbound.http.jetty) plugin providing access through the http protocol.

## Configuring SSL
Edit [Http Plugin Descriptor](https://github.com/bluenimble/serverless/blob/master/plugins/bluenimble-plugin-inbound.http.jetty/src/main/resources/plugin.json)
    ````json
    "ssl": {
      "port": "[ vars.plugins.https.port | '8443' ]",
        "keystore": "[ vars.plugins.https.keystore | '' ]",
        "password": "[ vars.plugins.https.password | '' ]"
    }
    ````


