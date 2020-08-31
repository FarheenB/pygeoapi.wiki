# CQL implementation on pygeoapi

pygeoapi is a Python server implementation of the OGC API suite of standards. The implementation of CQL is based on [OGC API - Features - Part 3: Common Query Language](http://docs.opengeospatial.org/DRAFTS/19-079.html) document that defines the schema for a JSON document and exposes the set of properties or keys that may be used to construct CQL expressions for pygeoapi.

1. Install and run **pygeoapi** on localhost following the steps specified [here](https://pygeoapi.io/)

2. Go to **OpenAPI documentation**

![documentation](https://user-images.githubusercontent.com/59408650/91687762-340e9900-eb7e-11ea-8b8c-c8675ced1e9c.png)

_pygeoapi currently supports two collections **obs** and **lakes** from CSV and GeoJSON data providers in OpenAPI Documentation_

3. Providing CQL query filter along with other query parameters. For the following parameters, the default value of limit is 10, startindex 0, CQL query language is in text, resulttype is results and output format is GeoJSON

![documentation1](https://user-images.githubusercontent.com/59408650/91708419-ece4d000-eb9e-11ea-8190-7b5179a0e094.png)
![documentation2](https://user-images.githubusercontent.com/59408650/91705244-544c5100-eb9a-11ea-904f-26d6a5a27c86.PNG)
![documentation3](https://user-images.githubusercontent.com/59408650/91705231-50b8ca00-eb9a-11ea-94ae-8acbee15e885.PNG)

We can change the parameter values of any collection item to generate an API endpoint

4. Click on **Try it out** to give the parameters value

![swagger1](https://user-images.githubusercontent.com/59408650/91705755-05eb8200-eb9b-11ea-8a25-3ecbe5aa5102.png)

5. Provide the CQL query parameter in text to filter the collection features
Here assigning CQL filter as **WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371** 
and keeping the default values of all the other parameters.

![cql_parameter](https://user-images.githubusercontent.com/59408650/91706519-210ac180-eb9c-11ea-82fc-f346b9e66e61.PNG)

6. After filling the values of parameters (including CQL filter expression), click on execute. If the CQL expression is valid then an endpoint will be generated with Success code 200 and response body.
 
![swagger1](https://user-images.githubusercontent.com/59408650/91707122-04bb5480-eb9d-11ea-8f1b-7bca5e03dba5.png)

7. Furthermore the response body can be investigated by hitting the generated URL:

[http://localhost:5000/collections/lakes/items?f=json&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/lakes/items?f=json&filter=WITHIN(geometry,%20POLYGON((-80.0%20-80.0,-80.0%2050,80.0%2050,-80.0%20-80.0)))%20AND%20id%3C%3E371) 

8. Since the output format was specified as GeoJSON the response from API is the following:

![json_output](https://user-images.githubusercontent.com/59408650/91708883-9330d580-eb9f-11ea-82f8-d26c7e27df4a.PNG)

9. For the same CQL filter expression if the resulttype is chnaged to **hits**. The API response will have only the total count of features that satisfied the given fiter expression.

**Requested API:**

[http://localhost:5000/collections/lakes/items?f=json&resulttype=hits&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/lakes/items?f=json&resulttype=hits&filter=WITHIN(geometry,%20POLYGON((-80.0%20-80.0,-80.0%2050,80.0%2050,-80.0%20-80.0)))%20AND%20id%3C%3E371) 

**Response:**

![json_output2](https://user-images.githubusercontent.com/59408650/91709308-3124a000-eba0-11ea-8925-6eab67f1a87d.PNG)

10. To overlay the response from API on a map, we can change the output format of the endpoint from JSON to HTML

**Requested API:**

[http://localhost:5000/collections/lakes/items?f=html&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/lakes/items?f=html&filter=WITHIN(geometry,%20POLYGON((-80.0%20-80.0,-80.0%2050,80.0%2050,-80.0%20-80.0)))%20AND%20id%3C%3E371)   

**Response:**

![response_html](https://user-images.githubusercontent.com/59408650/91710473-f1f74e80-eba1-11ea-9b50-d7a052dcfd94.PNG)

11. If any invalid CQL filter expression is provided then the API raises an exception and the response is as follows:

**Requested API:**

[http://localhost:5000/collections/obs/items?f=json&filter=INTERSECTION(geometry,POINT (-75 45))](http://localhost:5000/collections/obs/items?f=json&filter=INTERSECTION(geometry,POINT%20(-75%2045)))

**Response:**

![invalid1](https://user-images.githubusercontent.com/59408650/91734834-11ee3880-ebc9-11ea-9c1a-de89c00ffc27.png)


**Requested API:**

[http://localhost:5000/collections/obs/items?f=html&filter=id IN ['A','B']](http://localhost:5000/collections/obs/items?f=html&filter=id%20IN%20[%22A%22,%22B%22])

**Response:**

![invalid2](https://user-images.githubusercontent.com/59408650/91734845-14509280-ebc9-11ea-8db2-1943096c11fb.png)


**Requested API:**

[http://localhost:5000/collections/obs/items?f=html&filter=name@obs](http://localhost:5000/collections/obs/items?f=html&filter=name@obs)

**Response:**

![invalid3](https://user-images.githubusercontent.com/59408650/91734850-1581bf80-ebc9-11ea-95bb-0199e3ef811d.png)


**Requested API:**

[http://localhost:5000/collections/obs/items?f=html&filter=name LIKE 2](http://localhost:5000/collections/obs/items?f=html&filter=name%20LIKE%202)

**Response:**

![invalid4](https://user-images.githubusercontent.com/59408650/91734855-16b2ec80-ebc9-11ea-8bd8-172fdcf1b124.png)



_**For more examples on different types of CQL filter expressions and responses follow to the page**_ **[Examples-of-CQL-query-filters-on-pygeoapi](https://github.com/FarheenB/pygeoapi/wiki/Example-of-CQL-query-filters-on-pygeoapi)**
