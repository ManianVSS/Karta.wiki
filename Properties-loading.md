## Karta framework supports IOC style property loading and mapping using annotations. 

Instead of using traditional Java based property files, Karta Supports standard data file formats YAML, JSON and XML to store property data. <br/>
Property file paths can be configured in Karta Runtime Configuration.<br/>

### Declaring property groups and property key values pairs in property files
A property file is a serialization of a properties store. A properties store is a map of property group to a map of property key value pairs.<br/> Property groups and keys are String and property values can be any Serializable. The de-serialization is performed using Jackson.<br/>
Same property groups in multiple files will get merged and the existing mapping overridden in the order of loading the property files. <br/>

### Example of property definition<br/>
Lets assume we have a Serializable data structure as follows <br/>
`@Data<br/>
@NoArgsConstructor<br/>
@AllArgsConstructor<br/>
@Builder<br/>
public class ComplexDataStructure implements Serializable<br/>
{<br/>
   private static final long               serialVersionUID = 1L;<br/>
   private int                             intVal;<br/>
   private float                           floatVal;<br/>
   private String[]                        stringVal;<br/>
   private Date                            dateval;<br/>
   private ArrayList<ComplexDataStructure> children;<br/>
}`<br/>
<br/>
, this can be defined in a YAML property file under a  group name say "SomeStepDefinition" as follows <br/>
`SomeStepDefinition:
  complexDataStructure:
    intVal: 10
    floatVal: 1.0
    stringVal:
      - str1
      - str2
      - str3
    dateval: 2020-01-01
    children:
      - intVal: 20
        floatVal: 2.0
        stringVal:
          - str3
          - str4
          - str5
        dateval: 2020-01-02
      - intVal: 30
        floatVal: 3.0
        stringVal:
          - str6
          - str7
          - str9
        dateval: 2020-01-03
`
<br/>
And this property can be easily mapped in code as follows <br/>
`public class SomeStepDefinitions
{
   @PropertyMapping( group = "SomeStepDefinition", value = "complexDataStructure" )
   private ComplexDataStructure complexDataStructure;
`

### Configurator
Configurator class defines a properties store and provides methods to merge multiple property files and load the properties on an object. <br/>
//e.g.<br/>
`  MyClass object= new MyClass();object
  Configurator configurator= new Configurator();
  configurator.mergePropertiesFiles( "propertyfile1.yaml", "propertyfile2.json","propertyfile3.xml");
  configurator.loadProperties( object);
`

