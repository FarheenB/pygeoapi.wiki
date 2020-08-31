# CQL implementation on pygeoapi

pygeoapi is a Python server implementation of the OGC API suite of standards. The implementation of CQL is based on OGC API - Features - Part 3: Common Query Language document that defines the schema for a JSON document and exposes the set of properties or keys that may be used to construct CQL expressions for pygeoapi.

1. Install and run **pygeoapi** on localhost following the steps specified [here](https://pygeoapi.io/)

2. Go to **OpenAPI documentation**
![documentation](https://user-images.githubusercontent.com/59408650/91687762-340e9900-eb7e-11ea-8b8c-c8675ced1e9c.png)

pygeoapi currently supports two collections obs and lakes from CSV and GeoJSON data providers in OpenAPI Documentation.

4. Providing CQL query filter along with other query parameters. For the following parameters, the default value of limit is 10, startindex 0, CQL query language is in text, resulttype is results and output format is GeoJSON

![swagger1](https://user-images.githubusercontent.com/59408650/91689569-04619000-eb82-11ea-9d34-7ffacfe97e71.png)
![documentation2](https://user-images.githubusercontent.com/59408650/91705244-544c5100-eb9a-11ea-904f-26d6a5a27c86.PNG)
![documentation3](https://user-images.githubusercontent.com/59408650/91705231-50b8ca00-eb9a-11ea-94ae-8acbee15e885.PNG)

We can change the parameter values of any collection item to generate an API endpoint

5. Click on **Try it out ** to give the parameters value

![swagger1](https://user-images.githubusercontent.com/59408650/91705755-05eb8200-eb9b-11ea-8a25-3ecbe5aa5102.png)

6. Provide the CQL query parameter in text to filter the collection features
Here assigning CQL filter as **WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371** 
and keeping the default values of all the other parameters.

![cql_parameter](https://user-images.githubusercontent.com/59408650/91706519-210ac180-eb9c-11ea-82fc-f346b9e66e61.PNG)

7. After filling the values of parameters (including CQL filter expression), click on execute. The generated endpoint will look like as below:
 
![swagger1](https://user-images.githubusercontent.com/59408650/91707122-04bb5480-eb9d-11ea-8f1b-7bca5e03dba5.png)

8. Hit the generated URL

[http://localhost:5000/collections/obs/items?f=json&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/obs/items?f=json&filter=WITHIN(geometry,%20POLYGON((-80.0%20-80.0,-80.0%2050,80.0%2050,-80.0%20-80.0)))%20AND%20id%3C%3E371) 

6.

4. The generated API endpoint
[http://localhost:5000/collections/obs/items?f=json&resulttype=hits&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/obs/items?f=json&resulttype=hits&filter=WITHIN%28geometry%2CPOLYGON%28%28-80.0%20-80.0%2C-80.0%2050%2C80.0%2050%2C-80.0%20-80.0%29%29%29%20AND%20id%3C%3E371)

4. Hit the API File type
![json_response](https://user-images.githubusercontent.com/59408650/91688445-987e2800-eb7f-11ea-945c-c86090e169ff.png)

5. 
