# CQL implementation on pygeoapi

![pygeoapi-logo](https://user-images.githubusercontent.com/59408650/91727285-16adef00-ebbf-11ea-9f71-faacd3eb9011.png)


## Google Summer of Code 2020

* Author - [Farheen Bano](https://wiki.osgeo.org/wiki/User:FarheenBano)
* Mentor 1 - [https://wiki.osgeo.org/wiki/User:Francbartoli Francesco Bartoli]
* Mentor 2 - [https://wiki.osgeo.org/wiki/User:Jjesus Jorge Samuel Mendes de Jesus]
* Organization - [OSGeo,](https://www.osgeo.org/) [pygeoapi](https://pygeoapi.io/)pygeoapi


### Abstract

pygeoapi is a Python server implementation of the OGC API suite of standards. OGC API standards define modular API building blocks to spatially enable Web API in a consistent way. This standard specifies the fundamental API building blocks for interacting with features. pygeoapi provides the capability for organizations to deploy a RESTful OGC API endpoint using OpenAPI, GeoJSON, and HTML. Project/code is structured to provide functionality via plugins where data can be fetched from any backend services like remote services or local files. 

A fundamental operation performed on a collection of features is that of querying in order to obtain a subset of the data which contains feature instances that satisfy some filtering criteria. This project implements these enhanced filtering criteria in a request to a server. CQL will be used to specify how resource instances in a source collection should be filtered to identify a result set. Typically, CQL is used in query operations to identify the subset of resources that should be included in a response document. Each resource instance in the source collection is evaluated using a filtering expression. The overall filter expression always evaluates to true or false. If the expression evaluates to true, the resource instance satisfies the expression and is marked as being in the result set. If the overall filter expression evaluates to false, the data instance is not in the result set.

The project was based on OGC API - Features - Part 3: Common Query Language document that defines the schema for a JSON document that exposes the set of properties or keys that may be used to construct CQL expressions for pygeoapi.


# Motivation

pygeoapi has various data provider plugins like OGR, GeoJSON, CSV, PostGreSQL, Sqlite, Elasticsearch etc. Feature filtering has not yet been implemented at API level in pygeoapi. This functionality gives pygeoapi an advantage in the GIS community because this helps in delivering appropriate results based on the set of conditions specified by the client. Thus increases the client’s usage capabilities. 
On developing CQL feature filter implementation with JSON encoding, any combination of bbox, datetime and parameters for filtering on feature properties will be allowed on pygeoapi. The requirements on these parameters imply that only features matching all the predicates are in the result set. i.e., the logical operator between the predicates is 'AND'. The API definition may be used to determine details, e.g., on filter parameters. This depends on the needs of the client. These are clients that are in general able to use multiple APIs as long as it implements OGC API Features. Thus increases the client’s usage capabilities.


# pygeoapi before GSoC 2020

* The pygeoapi package integrates Flask as a web framework for defining the API routes/endpoints and WSGI support. Web Server Gateway Interface (WSGI) is a standard for forwarding requests to web applications written in Python language. pygeoapi supports structured metadata about a deployed instance, and is also capable of presenting feature data as structured data. 
* Before the implementation CQL on pygeoapi, the architecture of pygeoapi was as follows:

![prest_state](https://user-images.githubusercontent.com/59408650/91729258-e74cb180-ebc1-11ea-807d-1c67594f8914.png)

* The REST structure and payload are defined using yaml file structures
* The API is accessible at /openapi endpoint.
* The API page has REST description but also integrated clients that can be used to send requests to the REST endpoints and see the response provided.
* Each dataset is represented as a REST endpoint under collections.
* The service collection metadata contains a description of the collections provided by the server.
* /features/items composing the data are aggregated on the /items endpoint, in this REST endpoint it is possible to obtain all dataset, or restrict /features/items to a numerical limit, bounding box, time stamp, paging (start index).
* For each feature in the dataset we have a specific identifier (noticed that the identifier is not part of the JSON properties).
* pygeoapi has implemented various data provider plugins. 
* pygeoapi serves custom output formats.


### Updates in pygeoapi during GSoC 2020

CQL filter capabilities are added to pygeoapi as an extension to their software. This implementation allows user to request for features with an underlying layer of multiple simple or complex filter expressions. Thus providing an enhanced flexibility and better user control over response results. The added implementations are as follows:

* OpenAPI Documentation: Implementation of CQL extension on pygeoapi by following OGC Standards and generated an OpenAPI Document with CQL specifications. Whether a data provider supports CQL filter extension or not is decided from the configuration file. The related CQL schema, components and filter parameters are added in the document.

* Abstract Syntax Tree for CQL filter expression: Validation of CQL filter expressions and generation of Abstract Syntax Tree from the filter expression. Usage of lexer and parser from pycql library.

* CQL for CSV and GeoJSON data providers: Evaluation of the Abstract Syntax Tree to filter the feature collections supported by CSV and GeoJSON data providers. pycql library has implementation connection to databases using ORM, but in pygeoapi the data providers don't work with ORM. So the evaluation for all the CQL query operations are developed from scratch and by using efficient methodlogy. The evaluated output is the response from the API.

* CQL for SQLite data provider: Evaluation of the Abstract Syntax Tree to filter the feature collections supported by SQLite data provider. The AST of the CQL filter request is translated into SQL queries and then used as a request to the database. The evaluated output from the SQLite database is the response from the API.

* CQL for PostGreSQL data provider: Evaluation of the Abstract Syntax Tree to filter the feature collections supported by PostGreSQL data provider. Like SQLite quesries, the AST of the CQL filter request is translated into PostGreSQL queries by following the syntax of psycopg2 database adapter. The query is then used as a request to the database. The evaluated output from the PostGreSQL database is the response from the API.

* CQL predicates: Implementation of the following CQL predicates in pygeoapi to support filtering functionality on features.
**Simple Condition Predicate, Combination Predicate, Not Condition Predicate, Between Predicate, Like Predicate, In Predicate, Null Predicate, BBox Predicate, Spatial Predicate and Temporal Predicate**


### Future Opportunities:
There are endless possibilities that can be done with CQL query filters. The CQL expressions can further be written in JSON format to specify the filters. CQL is implemented for CSV , GeoJSON , SQLite and PostGreSQL in this scope of GSoC 2020. But it can be expanded to other data providers that pygeoapi supports such as OGR, ElasticSearch and MongoDB.


#### Working Steps:
A tutorial on how to use the added functionalities and detailed stepwise generation and evaluation of CQL endpoint can be seen in the following link. [Steps](https://github.com/FarheenB/pygeoapi/wiki/Steps-to-generate-and-execute-CQL-endpoints)

#### Working example: The operations implemented for CQL extension on pygeoapi can be seen here. [Example](https://github.com/FarheenB/pygeoapi/wiki/Example-of-CQL-query-filters-on-pygeoapi)

#### Link to Repository: [pygeoapi](https://github.com/FarheenB/pygeoapi/tree/openapi-cql-extension)
_(Pull request waiting to be merged)_

#### Link to Project's OSGeo Wiki-page: [Wiki-Page Link](https://wiki.osgeo.org/wiki/GSoC_2020_CQL_filter_implementation_on_pygeoapi)

#### RTD documentation of CQL extension: [RTD on CQL filters](https://pygeoapi-cql-filters.readthedocs.io/en/latest/configuration.html pygeoapi)

#### All links related to the project [Git Wiki](https://github.com/FarheenB/pygeoapi/wiki/GSoC-2020-CQL-implementation-on-pygeoapi)







