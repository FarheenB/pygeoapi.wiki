# CQL implementation on pygeoapi

pygeoapi is a Python server implementation of the OGC API suite of standards. The implementation of CQL is based on OGC API - Features - Part 3: Common Query Language document that defines the schema for a JSON document and exposes the set of properties or keys that may be used to construct CQL expressions for pygeoapi.

1. Install and run pygeoapi on localhost following the steps specified [here](https://pygeoapi.io/)

2. Go to OpenAPI documentation
![documentation](https://user-images.githubusercontent.com/59408650/91687762-340e9900-eb7e-11ea-8b8c-c8675ced1e9c.png)

4. Providing CQL query filter along with other query parameters. By default limit is 10, startindex 0, CQL query language is in text and resulttype is results

5.
![swagger1](https://user-images.githubusercontent.com/59408650/91689569-04619000-eb82-11ea-9d34-7ffacfe97e71.png)

6.

4. The generated API endpoint
[http://localhost:5000/collections/obs/items?f=json&resulttype=hits&filter=WITHIN(geometry, POLYGON((-80.0 -80.0,-80.0 50,80.0 50,-80.0 -80.0))) AND id<>371](http://localhost:5000/collections/obs/items?f=json&filter=WITHIN%28geometry%2CPOLYGON%28%28-80.0%20-80.0%2C-80.0%2050%2C80.0%2050%2C-80.0%20-80.0%29%29%29%20AND%20id%3C%3E371)

4. Hit the API File type
![json_response](https://user-images.githubusercontent.com/59408650/91688445-987e2800-eb7f-11ea-945c-c86090e169ff.png)

5. 
