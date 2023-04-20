The persistence formats implemented include JSON and XML.

These implementations are inherited from the serializer interface.

## JSON
With the JSON format the "[JettisonMappedXmlDriver](https://x-stream.github.io/javadoc/com/thoughtworks/xstream/io/json/JettisonMappedXmlDriver.html)" class was used to read and write the data to file which also uses the xStream serialization [library](https://x-stream.github.io/).

## XML
For the XML implementation the xStream [library](https://x-stream.github.io/) was solely used for the read and writing as xStream fully supports XML serialization format.