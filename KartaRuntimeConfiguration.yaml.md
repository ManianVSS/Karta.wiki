## The Karta runtime configuration file. Refer to the comments on each field.
### Environment and java system properties passed are expanded for the template variables with syntax ${varName} example: ${KARTA_HOME}

### List of directories where plugin jars are to be loaded from
pluginsDirectories:
  - "${KARTA_HOME}/plugins/"
  - "."
### The list of plugin names which are to be enabled. Only enabled plugins are intialized and closed
enabledPlugins:
  - Kriya
  - DataFilesTestDataSource
  - LoggingTestEventListener

### The default feature source parser plugin name
defaultFeatureSourceParserPlugin: Kriya
### The default step runner plugin name
defaultStepRunnerPlugin: Kriya
### The default list of test data source plugin name
defaultTestDataSourcePlugins:
  - DataFilesTestDataSource

### The list of property files to load properties from (YAML/JSON/XML based on file extention)
propertyFiles:
  - KartaRuntimeProperties.yaml

### The SSL connection properties for Karta if enabling SSL for node communication
sslProperties:
  trustStoreType: jks<br/>
  trustStore: "${KARTA_HOME}/bin/trustStore.jks"<br/>
  trustStorePassword: changeit<br/>
  keyStoreType: pkcs12<br/>
  keyStore: "${KARTA_HOME}/bin/keyStore.p12"<br/>
  keyStorePassword: changeit<br/>

### The name of this node
nodeName: local

### List of nodes/minions
nodes:
  - name: Node1<br/>
    host: localhost<br/>
    port: 17171<br/>
    enableSSL: true<br/>
    nodeType: RMI<br/>
    minion: true<br/>
    <br/>
  - name: Node2<br/>
    host: localhost<br/>
    port: 18090<br/>
    enableSSL: true<br/>
    nodeType: REST<br/>
    minion: true<br/>

### Number of threads to use to run tests with
testThreadCount: 1
