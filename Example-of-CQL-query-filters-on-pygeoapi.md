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


## Simple comparisons

Let’s get started with the simple examples. In CQL comparisons are expressed using plain text. The filter stn_id <= 60 will select observations that have stn_id less than or equals to 604:

