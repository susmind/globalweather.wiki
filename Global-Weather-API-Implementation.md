# Environment Specification
Mule Runtime supported is minimum 4.1.4<br/>
Anypoint Studio version used is 7.3.1

# Exposing SOAP Web Service
APIKit for SOAP has been introduced by Mule 4 as Mule has removed the old CXF available in Mule 3.x to expose the WSDL and implement the SOAP operations using Mule Flows.

## What is Challenging
We can implement only one SOAP Service Binding / Port from the WSDL at a time, using one instance of SOAP APIKit Router, to implement multiple SOAP Binding / Port we need to implement Service router to identify different bindings on the same HTTP Listener and route to the respective SOAP Router, here in the WSDL we have 2 SOAP bindings one for SOAP version 1.1 and another one for SOAP version 1.2.

Also, HTTP Bindings are not supported by the SOAP Router of the APIKit so we can not implement the HTTP Bindings mentioned in the WSDL.

## Resolution

Below criteria is used to identify the SOAP requests:

### GlobalWeatherSoap
* SOAP 1.1 has content Type ‘text/xml’
### GlobalWeatherSoap12
* SOAP 1.2 has content Type ‘application/soap+xml’

### WSDL is exposed in the below URL:

[http://localhost:8080/GlobalWeather?wsdl](http://localhost:8080/GlobalWeather?wsdl)

### Try It
Use SOAP UI to hit the Endpoint for respective operations to get mock responses.

To implement the HTTP Bindings a RAML is designed according to the WSDL specification and APIKit for RAML is used to implement the HTTP operations (GET and POST).

# Exposing REST API

To implement the HTTP Bindings, we defined a RAML API following RESTful patterns.

The API Toolkit for RAML is used to implement below resource:

## GET:
### /GetCitiesByCountry
Takes query parameters CountryName and returns XML mock response
### /GetWeather
Takes query parameters CountryName and CityName and returns XML mock response

## POST:
### /GetCitiesByCountry
Takes form parameters CountryName in HTTP Body and returns XML mock response
### /GetWeather
Takes form parameters CountryName and CityName in HTTP Body and returns XML mock response

### API Console in available in the below URL:
[http://localhost:8080/console/](http://localhost:8080/console/)

![RAML API Console](https://user-images.githubusercontent.com/30960628/59975777-359a1400-95ff-11e9-9ebe-5b7f94741adf.png)

### Try It
Use Postman or API Console 'Try It' option to call the respection operations to get mock responses.