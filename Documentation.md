Provides ability to work with data from web services using SQL.

# Benefits

* ability to select data from web service using different criteria (filters, sort, aggregation, other sql features);
* ability to join/union data from web service with other table data (probably output of another web service);
* export of data from web service into table view; 
* common interface for any web service.

# Details

Implemented using [Foreign data wrappers](http://wiki.postgresql.org/wiki/Foreign_data_wrappers). ([SQL/MED](http://wiki.postgresql.org/wiki/SQL/MED))

Main complexity here is to build easy interface for wide range of web services. Main goal for this implementation is [RESTfull](http://en.wikipedia.org/wiki/REST#RESTful_web_services) services.

# Configuration

Each FDW will have following configuration options:

* __uri__ - base URI for web service;
* __uri_select__ - part of URI for selection command, default - "";
* __uri_insert__ - part of URI for insert command, default - "" (reserved for future);
* __uri_delete__ - part of URI for delete command, default - "" (reserved for future);
* __uri_update__ - part of URI for update command, default - "" (reserved for future);
* __method_select__ - http method for select command, default value - "GET";
* __method_insert__ - http method for insert command, default value - "PUT";
* __method_delete__ - http method for delete command, default value - "DELETE";
* __method_update__ - http method for update command, default value - "POST";
* __request_user_agent__ - "User-Agent" http header to use, default "www_fdw postgres extension";
* __request_user_header__ - additional http header to use, default "";
* __request_serialize_callback__ - callback for forming request (for non standard cases, will be covered later);
* __request_serialize_type__ - type which shows how quals are passed to the request_serialize_callback, possible value:
    * __log__ - default, same serialization as with debug_print_parse option;
    * __null__ - doesn't specify it and pass as null value;
    * __json__ - tree is serialized into json string;
    * __xml__ - tree is serialized into xml string;
* __request_serialize_human_readable__ - formatted/intended quals, possible value:
    * __0__ - no;
    * __1__ - yes;
* __response_type__ - web service response content type, possible values:
    * __json__ - default value;
    * __xml__;
    * __other__;
* __response_deserialize_callback__ - callback for parsing responses of "other" type;
* __response_iterate_callback__ - callback for extracting/iterating rows from response.

* __ssl_cert__  - corresponds to [CURLOPT_SSLCERT](http://curl.haxx.se/libcurl/c/CURLOPT_SSLCERT.html)
* __ssl_key__ - corresponds to [CURLOPT_SSLKEY](http://curl.haxx.se/libcurl/c/CURLOPT_SSLKEY.html)
* __cainfo__ - used to specify a certificate authority bundle file (crt file path) [CURLOPT_CAINFO](http://curl.haxx.se/libcurl/c/CURLOPT_CAINFO.html)	
* __proxy__ - proxy server to use instead of going direct [CURLOPT_PROXY](http://curl.haxx.se/libcurl/c/CURLOPT_PROXY.html)	

# Commands

There is following correspondence between sql commands and http methods:

* SELECT - GET
* INSERT - PUT
* DELETE - DELETE
* UPDATE - POST

There are configurable options for correspondence above.

In the current version (postgres 9.1) there is no implementation for FDW INSERT/DELETE/UPDATE. But stuff related for INSERT/DELETE/UPDATE is reserved for future.

# Request

Since all request parameters to web service are pairs (key,value), therefore default behavior for request preparation is:

pack pairs (column, value) from sql query as "column=pair". Operators differ from "=" will raise an error (if __request_serialize_callback__ wasn't specified).

__request_serialize_callback__ is designed for non standard request preparation (aliases for parameters, default parameters etc). Also it gives a way to form url string or specify post data.

# Response

If __response_deserialize_callback__ is specialized it will be called. It's return value is array of result rows.

Other way if response type is one of:

* __json__
* __xml__

response will be auto parsed. First array (with all elements of the same type/structure) will be returned (breadth-first search).

For __other__ response type there is no auto parsing and __response_deserialize_callback__ has to be specialized.

If __response_iterate_callback__ is specified it will be called from `IterateForeignScan` function with current tuple.

# Callbacks

Example:

    CREATE OR REPLACE FUNCTION test_response_deserialize_callback(options WWWFdwOptions, response xml)
        RETURNS SETOF www_fdw_test AS $$
    DECLARE
        rows RECORD;
        title text;
        link text;
        snippet text;
        r RECORD;
    BEGIN
        RAISE NOTICE 'options parameter: %', options;
        RAISE NOTICE 'response parameter: %', response;
        FOR rows IN SELECT unnest(xpath('/doc/rows/row', response)) LOOP
            title := (xpath('/row/title/text()', rows.unnest))[1];
            link := (xpath('/row/link/text()', rows.unnest))[1];
            snippet := (xpath('/row/snippet/text()', rows.unnest))[1];
            r := ROW(title, link, snippet);
            RETURN NEXT r;
        END LOOP;
    END; $$ LANGUAGE PLPGSQL;

Callback function name is passed as FDW option:

    CREATE SERVER www_server FOREIGN DATA WRAPPER www_fdw OPTIONS
        (response_iterate_callback 'example_response_iterate_callback');

Call to this function is implemented through [SPI](http://www.postgresql.org/docs/9.1/interactive/spi.html).

More callback examples can be found at [Examples](https://github.com/cyga/www_fdw/wiki/Examples).

# Examples

For more real examples check [Examples](https://github.com/cyga/www_fdw/wiki/Examples).

Extension installation:

    -- Install the extension
    CREATE EXTENSION www_fdw;

    -- Create the foreign server, a pointer to the web service.
    CREATE SERVER www_service FOREIGN DATA WRAPPER www_fdw 
        OPTIONS (uri 'URI', ...OTHER_PARAMETERS_HERE...);

    CREATE USER MAPPING FOR current_user SERVER www_service;

Example for [Google search API](http://code.google.com/apis/customsearch/v1/overview.html):

    CREATE SERVER www_fdw_google_search_server FOREIGN DATA WRAPPER www_fdw 
        OPTIONS (uri 'https://ajax.googleapis.com/ajax/services/search/web?v=1.0');

    CREATE USER MAPPING FOR current_user SERVER www_fdw_google_search_server;

    CREATE FOREIGN TABLE www_fdw_google_search (
      title text,
      link text,
      snippet text,
      q text /* used for easy query specifying */
    ) SERVER www_fdw_google_search_server;

Queries examples:

    select title,snippet from www_fdw_google_search where q=’cat dog’ limit 1;
        title                                  |             snippet
    -------------------------------------------+----------------------------------------------
     CatDog - Wikipedia, the free encyclopedia | CatDog is an American animated television ...

    -- example of union with full text search:
    select * from documents where body @@ plainto_tsquery('cat dog')
    union
    select title,snippet from www_fdw_google_search where q=’cat dog’ limit 1;
        name                                   |             body
    -------------------------------------------+----------------------------------------------
     cat and dog                               | cat and dog set on a pavement
     CatDog - Wikipedia, the free encyclopedia | CatDog is an American animated television ...

Other interesting examples:

* different [Google APIs](http://code.google.com/labs/):
    * [books](http://code.google.com/apis/books/);
    * [maps (geocoding for example)](http://code.google.com/apis/maps/documentation/webservices/);
    * [social graph](http://code.google.com/apis/socialgraph/docs/api.html);
    * ...
* [wiki API](http://www.mediawiki.org/wiki/API:Opensearch);
* [twitter](https://dev.twitter.com/docs/api);
* [facebook](http://developers.facebook.com/) / [Google+](https://developers.google.com/+/api/) / other social nets;
* lot more.

# More

Besides providing specialized callbacks there is another way: building web service "in the middle", which translates formats. In simplest case it implements GET returning json array with row objects. 

Central place is realization of extension core, which will be developed & QAed independently from any callback/web_services implementations. In this case it will be really easy to reuse this extension with minimum of coding for new services. From the other side, any complicated service can be handled with more complex callbacks.
