# CQL filter implementation on pygeoapi

The following examples will demonstrate the working of the implemented CQL extension on pygeoapi. The easiest way to fetch the response is to hit the APIs as followed in the examples. The requested filters can be entered as a “filter” query parameter in CQL.
 

## Getting started

The collections used for project demonstration are observatories and lakes features from CSV and GeoJSON data providers respectively.
The attribute tables of lakes and obs can be seen here:

obs.csv

![obs](https://user-images.githubusercontent.com/59408650/91673197-9781d200-eb50-11ea-883a-4818a6a32214.PNG)

lakes.geojson

![lakes1](https://user-images.githubusercontent.com/59408650/91673342-5c33d300-eb51-11ea-8c02-d72027939491.PNG)

![lakes2](https://user-images.githubusercontent.com/59408650/91673350-65bd3b00-eb51-11ea-9b6c-980d4355165f.PNG)


_**For the following API requests the default value of limit is 10, startindex is 0 and CQL query language is text**_


## Simple comparisons

Let’s get started with the simple examples. In CQL comparisons are expressed using plain text. 

* The filter **stn_id >= 35** will filter the observations that have stn_id value greater than or equals to 35:

#### Requested API:

[http://localhost:5000/collections/obs/items?f=html&filter=stn_id>=35&filter-lang=cql-text](http://localhost:5000/collections/obs/items?f=html&filter=stn_id%3E=35&filter-lang=cql-text)

#### Response:

![e](https://user-images.githubusercontent.com/59408650/91673743-327bab80-eb53-11ea-8259-e8e2a773c5ef.PNG)


* The filter **stn_id <= 604** will select observations that have stn_id less than or equals than 604:

#### Requested API:

[http://localhost:5000/collections/obs/items?f=html&filter=stn_id<=604&filter-lang=cql-text](http://localhost:5000/collections/obs/items?f=html&filter=stn_id%3C=604&filter-lang=cql-text)

#### Response:

![le](https://user-images.githubusercontent.com/59408650/91673679-e0d32100-eb52-11ea-9d32-4a5a57701ca5.png)


* If you want to look for **Lake Baikal** on the map, than the filter **name='Lake Baikal'** will fetch the details of Lake Baikal and display its location on the world's map. 

The requested API to GeoJSON Data provider for filtering Lake Baikal should be:

#### Requested API:

[http://localhost:5000/collections/lakes/items?f=html&filter=name='Lake Baikal'](http://localhost:5000/collections/lakes/items?f=html&filter=name=%27Lake%20Baikal%27)

#### Response:

![lakebaikal](https://user-images.githubusercontent.com/59408650/91674050-bb471700-eb54-11ea-9bc6-7f4d9f9f8ca9.PNG)


* To filter lakes whose id is not equals to 0, than the filter **id<>0** will reponse with all the lake collections except one with id=0.

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=100&filter=id<>0](http://localhost:5000/collections/lakes/items?limit=100&filter=id<>0)
 
#### Response:
![notequalsto](https://user-images.githubusercontent.com/59408650/91674767-a455f400-eb57-11ea-85e8-5e5b1fd22d27.png)


* If there is a requirement to fetch only 5 lakes starting from index 10 and having filter as **id>10**. _pygeoapi supports limit and startindex request parameters, so an API call is possible with CQL query filter along with other query parameters._

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=5&startindex=10&filter=id>10](http://localhost:5000/collections/lakes/items?limit=5&startindex=10&filter=id>10)

#### Response:
![greaterthan](https://user-images.githubusercontent.com/59408650/91675210-2b579c00-eb59-11ea-9af4-00cfb72376f0.png)


Due to the implementation of CQL extension on pygeoapi, it now supports all the following simple comparison operations on feature collections.

##### ** _Comparison operators:_ <, >, <=, >=, =, <>**







