# CQL filter implementation on pygeoapi

The following examples will demonstrate the working of the implemented CQL extension on pygeoapi. The easiest way to fetch the response is to hit the APIs as followed in the examples. The requested filters can be entered as a “filter” query parameter in CQL.
 

## Getting started

The collections used for the project demonstration here are observation and lake features from CSV and GeoJSON data providers respectively.The attribute table for observation and lake features are as follows:

**obs.csv**

![obs](https://user-images.githubusercontent.com/59408650/91673197-9781d200-eb50-11ea-883a-4818a6a32214.PNG)

**lakes.geojson**

![lakes1](https://user-images.githubusercontent.com/59408650/91673342-5c33d300-eb51-11ea-8c02-d72027939491.PNG)

![lakes2](https://user-images.githubusercontent.com/59408650/91673350-65bd3b00-eb51-11ea-9b6c-980d4355165f.PNG)


_**For the following API requests the default value of limit is 10, startindex is 0 and CQL query language is text**_


## Simple comparisons

Let’s get started with the simple examples. In CQL comparisons are expressed using plain text. 

* The filter **stn_id >= 35** will filter the observations that have **stn_id** value greater than or equals to 35:

#### Requested API:

[http://localhost:5000/collections/obs/items?f=html&filter=stn_id>=35&filter-lang=cql-text](http://localhost:5000/collections/obs/items?f=html&filter=stn_id%3E=35&filter-lang=cql-text)

#### Response:

![e](https://user-images.githubusercontent.com/59408650/91673743-327bab80-eb53-11ea-8259-e8e2a773c5ef.PNG)


* The filter **stn_id <= 604** will select observations that have **stn_id** less than or equals than 604:

#### Requested API:

[http://localhost:5000/collections/obs/items?f=html&filter=stn_id<=604&filter-lang=cql-text](http://localhost:5000/collections/obs/items?f=html&filter=stn_id%3C=604&filter-lang=cql-text)

#### Response:

![le](https://user-images.githubusercontent.com/59408650/91673679-e0d32100-eb52-11ea-9d32-4a5a57701ca5.png)


* If we want to look for Lake Baikal on the map, then the filter **name='Lake Baikal'** will fetch its details and display its location on the world's map. 

The requested API to GeoJSON Data provider for filtering Lake Baikal should be:

#### Requested API:

[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=name='Lake Baikal'](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=name=%27Lake%20Baikal%27)

#### Response:

![lakebaikal](https://user-images.githubusercontent.com/59408650/91674050-bb471700-eb54-11ea-9bc6-7f4d9f9f8ca9.PNG)


* To filter lakes whose **id** is not equals to 0, than the filter **id<>0** will response with all the lake features except the one with id=0.

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id<>0](http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id<>0)
 
#### Response:
![notequalsto](https://user-images.githubusercontent.com/59408650/91674767-a455f400-eb57-11ea-85e8-5e5b1fd22d27.png)


* If there is a requirement to fetch only 5 lakes starting from index 10 and having filter as **id>10**. _pygeoapi supports limit and startindex request parameters, so an API call is possible with CQL query filter along with other query parameters._

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=5&startindex=10&filter-lang=cql-text&filter=id>10](http://localhost:5000/collections/lakes/items?limit=5&startindex=10&filter-lang=cql-text&filter=id>10)

#### Response:
![greaterthan](https://user-images.githubusercontent.com/59408650/91675210-2b579c00-eb59-11ea-9af4-00cfb72376f0.png)


Due to the implementation of CQL extension on pygeoapi, all the simple comparison operations are now supported on any number of feature collections.

_The common comparison operators are:_ **<, >, <=, >=, =, <>**


* To select a range of values the BETWEEN operator can be used like **id BETWEEN 20 AND 25**

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id BETWEEN 20 AND 25](http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id%20BETWEEN%2020%20AND%2025)

#### Response:
![between](https://user-images.githubusercontent.com/59408650/91675654-bbe2ac00-eb5a-11ea-921a-ee838c7f46ab.png)


* If needed to filter out lake features with no **admin** then **admin IS NULL** will response with required lakes.

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=admin IS NULL](http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=admin%20IS%20NULL)

#### Response:
![is_null](https://user-images.githubusercontent.com/59408650/91675868-87232480-eb5b-11ea-8d42-8a7e930712d0.png)


## String comparisons


* In one of the above example we have already seen that comparison operators also support text values. For instance, to select only Lake Baikal, the filter was name='Lake Baikal'. But more general text/string comparisons can be made using the LIKE operator. **name NOT LIKE '%Lake%'** will extract all lakes that does not have 'Lake' anywhere in their name.

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&&filter-lang=cql-textfilter=name NOT LIKE '%Lake%'](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=name%20NOT%20LIKE%20%27%Lake%%27)

#### Response:
![not_like](https://user-images.githubusercontent.com/59408650/91676088-4a0b6200-eb5c-11ea-878c-4a6a60062d5d.png)


* Suppose we want to find all lakes whose **name** contains an 'great', regardless of letter case. We cannot use LIKE operator here as it is case sensitive. ILIKE operator can be used to ignore letter casing: **name ILIKE '%great%'**

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=name ILIKE "%great%"](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=name%20ILIKE%20%22%great%%22)

#### Response:
![ilike](https://user-images.githubusercontent.com/59408650/91676256-dae23d80-eb5c-11ea-85ca-de8f19e51de5.png)

_The comparison on strings can be performed with either of the following:_ **LIKE, NOT LIKE, ILIKE , NOT LIKE**

The CQL extension on pygeoapi supports all the above specified formats for comparing strings.
 

## List comparisons

* If we want to extract only specific lakes whose **name **is in a given list, then we can use the IN operator specifying an attribute name as in **name IN ('Lake Baikal','Lake Huron','Lake Onega','Lake Victoria')**

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=name IN ('Lake Baikal','Lake Huron','Lake Onega','Lake Victoria')](http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=name%20IN%20(%27Lake%20Baikal%27,%27Lake%20Huron%27,%27Lake%20Onega%27,%27Lake%20Victoria%27))

#### Response:
![list](https://user-images.githubusercontent.com/59408650/91677621-e33c7780-eb60-11ea-83f7-ed2dbe0e1b0e.png)


* If the requirement is to get all the lakes from the collection except the ones specified in the list then **name NOT IN ('Lake Baikal','Lake Huron','Lake Onega','Lake Victoria')** will serve our purpose.

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=name NOT IN ('Lake Baikal','Lake Huron','Lake Onega','Lake Victoria')](http://localhost:5000/collections/lakes/items?limit=1000&filter-lang=cql-text&filter=name%20NOT%20IN%20(%27Lake%20Baikal%27,%27Lake%20Huron%27,%27Lake%20Onega%27,%27Lake%20Victoria%27))

#### Response:
![not_in](https://user-images.githubusercontent.com/59408650/91677899-c05e9300-eb61-11ea-8209-645372c0e9ea.png)
![not_in2](https://user-images.githubusercontent.com/59408650/91678020-0b78a600-eb62-11ea-8e65-785025076708.png)
![not_in3](https://user-images.githubusercontent.com/59408650/91677988-f865d600-eb61-11ea-8cc1-7bfe98485f51.png)


## Combination filters

The CQL extension on pygeoapi is eligible to support filters that are a combination of more than one simple query filters.

_The logical operators are:_ **AND, OR**

* To extract all the lakes whose **id** is less than 5 and **name** starts with 'Lake' then the combination of two filters can be formed as **id<5 AND name LIKE "Lake%"**

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id<5 AND name LIKE "Lake%"](http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=id%3C5%20AND%20name%20LIKE%20%22Lake%%22)

#### Response:
![and](https://user-images.githubusercontent.com/59408650/91678987-a1adcb80-eb64-11ea-9354-3ce2ff1fc415.png)


* Furthermore, if a lake has an **admin** and its **id** is greater than 5 or its **name** contains 'lake' string irrespective of letter case, then the complex CQL filter query will be like: **admin IS NOT NULL AND id>5 OR name ILIKE "%lake%**

#### Requested API:
[http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=admin IS NOT NULL AND id>5 OR name ILIKE "%lake%"](http://localhost:5000/collections/lakes/items?limit=100&filter-lang=cql-text&filter=admin%20IS%20NOT%20NULL%20AND%20id%3E5%20OR%20name%20ILIKE%20%22%lake%%22)

#### Response:
![combination](https://user-images.githubusercontent.com/59408650/91679261-68c22680-eb65-11ea-9fd1-5b8d4ce1d873.png)


## Spatial filters

* CQL provides a full set of geometric filter capabilities. Say, for example, if we want to display only the lakes that intersect the (-90,40,-60,45) bounding box. The filter will be **BBOX(geometry, -90, 40, -60, 45)**

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=BBOX(geometry, -90, 40, -60, 45)](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=BBOX(geometry,%20-90,%2040,%20-60,%2045))

#### Response:
![bbox](https://user-images.githubusercontent.com/59408650/91679516-23eabf80-eb66-11ea-8f72-4770e28a71b4.PNG)


* Conversely, we can select the states that do not intersect the bounding box with the filter: **DISJOINT(the_geom, POLYGON((-90 40, -90 45, -60 45, -60 40, -90 40)))**

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=DISJOINT(the_geom, POLYGON((-90 40, -90 45, -60 45, -60 40, -90 40))](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=DISJOINT(the_geom,%20POLYGON((-90%2040,%20-90%2045,%20-60%2045,%20-60%2040,%20-90%2040))))

#### Response:
![disjoint](https://user-images.githubusercontent.com/59408650/91679744-c7d46b00-eb66-11ea-9cc9-edb7fdccd3e4.png)


* If needed to extract the information of a lake that contains a particular geometry. Then **CONTAINS(geometry, POLYGON((108.58 54.19, 108.37 54.04, 108.48 53.94, 108.77 54.01, 108.77 54.11, 108.58 54.19)))** will return the feature that contains a polygon of specified coordinates.

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=CONTAINS(geometry, POLYGON((108.58 54.19, 108.37 54.04, 108.48 53.94, 108.77 54.01, 108.77 54.11, 108.58 54.19)))](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=CONTAINS(geometry,%20POLYGON((108.58%2054.19,%20108.37%2054.04,%20108.48%2053.94,%20108.77%2054.01,%20108.77%2054.11,%20108.58%2054.19))))

#### Response:
![contains](https://user-images.githubusercontent.com/59408650/91680451-e6d3fc80-eb68-11ea-9a47-e1e70c26bc3b.png)


* But if needed to extract the information of lakes that are within a particular geometry. Then **WITHIN(geometry,POLYGON((-112.32 49.83, -94.21 49.83, -94.21 59.97, -112.32 59.97, -112.32 49.83)))** will return the features that are within a polygon of specified coordinates.

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=WITHIN(geometry,POLYGON((-112.32 49.83, -94.21 49.83, -94.21 59.97, -112.32 59.97, -112.32 49.83)))](http://localhost:5000/collections/lakes/items?f=html&filter-lang=cql-text&filter=WITHIN(geometry,POLYGON((-112.32%2049.83,%20-94.21%2049.83,%20-94.21%2059.97,%20-112.32%2059.97,%20-112.32%2049.83))))

#### Response:
![within](https://user-images.githubusercontent.com/59408650/91680925-82b23800-eb6a-11ea-87c4-d09ea85c56d3.PNG)


* To filter all the lakes that lies beyond 10000 meters from a location (-85 75) but its **id** should be between 15 and 25. Then the query filter can be **BEYOND(geometry,POINT(-85 75),10000,meters) AND id BETWEEN 15 AND 25**

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&limit=5&filter-lang=cql-text&filter=BEYOND(geometry,POINT(-85 75),10000,meters) AND id BETWEEN 15 AND 25](http://localhost:5000/collections/lakes/items?f=html&limit=5&filter-lang=cql-text&filter=BEYOND(geometry,POINT(-85%2075),10000,meters)%20AND%20id%20BETWEEN%2015%20AND%2025)

#### Response:
![beyond](https://user-images.githubusercontent.com/59408650/91681218-56e38200-eb6b-11ea-9151-f1d304e889ef.png)


* But if to filter all the lakes that lies within 10000 meters from a location (-85 75) but its **id** should be between 15 and 25. Then the query filter can be **DWITHIN(geometry,POINT(-85 75),10000,meters) AND id BETWEEN 15 AND 25**

#### Requested API:
[http://localhost:5000/collections/lakes/items?f=html&limit=5&filter-lang=cql-text&filter=DWITHIN(geometry,POINT(-85 75),10000,meters) AND id BETWEEN 15 AND 25](http://localhost:5000/collections/lakes/items?f=html&limit=5&filter-lang=cql-text&filter=DWITHIN(geometry,POINT(-85%2075),10000,meters)%20AND%20id%20BETWEEN%2015%20AND%2025)

#### Response:
![dwithin](https://user-images.githubusercontent.com/59408650/91681557-631c0f00-eb6c-11ea-81b8-dd1631182ab5.png)

_**No such lakes found_

_The full list of geometric predicates are:_ **EQUALS, DISJOINT, INTERSECTS, TOUCHES, CROSSES, WITHIN, CONTAINS, OVERLAPS, RELATE, DWITHIN, BEYOND**
 
The CQL extension on pygeoapi supports all the above geometric predicates to perform spatial filters on any feature collection.


## Temporal filters

* Get all the features whose time value is before a point in time such as **datetime BEFORE 2001-10-30T14:24:54Z**

#### Requested API:
[http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime BEFORE 2001-10-30T14:24:54Z](http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime%20BEFORE%202001-10-30T14:24:54Z)

#### Response:
![before](https://user-images.githubusercontent.com/59408650/91684167-44217b00-eb74-11ea-97fa-61f7cfa5657e.PNG)


* Get all the features whose time value is during a time period such as **datetime DURING 2003-01-01T00:00:00Z/2005-01-01T00:00:00Z**

#### Requested API:
[http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime DURING 2003-01-01T00:00:00Z/2005-01-01T00:00:00Z](http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime%20DURING%202003-01-01T00:00:00Z/2005-01-01T00:00:00Z)

#### Response:
![during](https://user-images.githubusercontent.com/59408650/91684486-56e87f80-eb75-11ea-9d1a-bb924a5171f7.png)


* Get all the features whose time value is after a point in time such as **datetime AFTER 2001-10-30T14:24:54Z**

#### Requested API:
[http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime AFTER 2001-10-30T14:24:54Z](http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime%20AFTER%202001-10-30T14:24:54Z)

#### Response:
![after](https://user-images.githubusercontent.com/59408650/91684262-95ca0580-eb74-11ea-8f8d-1f3cc617e2e5.PNG)


* Get all the features whose time value is during or after a time period such as **datetime DURING OR AFTER 2003-01-01T00:00:00Z/2005-01-01T00:00:00Z**

#### Requested API:
[http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime DURING OR AFTER 2003-01-01T00:00:00Z/2005-01-01T00:00:00Z](http://localhost:5000/collections/obs/items?f=html&filter-lang=cql-text&filter=datetime%20DURING%20OR%20AFTER%202003-01-01T00:00:00Z/2005-01-01T00:00:00Z)

#### Response:
![during_after](https://user-images.githubusercontent.com/59408650/91684738-f1e15980-eb75-11ea-80f1-b09cd9f99a0a.PNG)

