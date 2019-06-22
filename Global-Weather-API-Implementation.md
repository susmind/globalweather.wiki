# Exposing SOAP Web Service
APIKit for SOAP has been introduced by Mule 4 as Mule has removed the old CXF available in Mule 3.x to expose the WSDL and implement the SOAP Bindings using Mule Flows.

We can implement only one SOAP or HTTP Service Binding / Port from the WSDL at a time, using one instance of APIKit Config for SOAP, to implement multiple SOAP Binding / Port we need to implement Service router to identify different bindings on the same HTTP Listener and route to the respective SOAP Router, here in the WSDL we have 2 SOAP bindings one for SOAP version 1.1 and another one for SOAP version 1.2.

Below criteria is used to identify the SOAP requests:

## GlobalWeatherSoap
* SOAP 1.1 has content Type ‘text/xml’
## GlobalWeatherSoap12
* SOAP 1.2 has content Type ‘application/soap+xml’

HTTP Bindings are not supported by the SOAP Router of the APIKit for SOAP so we can not implement the HTTP Bindings mentioned in the WSDL.

### WSDL is exposed in the below URL:

[http://localhost:8080/GlobalWeather?wsdl](http://localhost:8080/GlobalWeather?wsdl)

## Exposing RESTful API

To implement the HTTP Bindings, we defined a RAML API to following RESTful pattern.
