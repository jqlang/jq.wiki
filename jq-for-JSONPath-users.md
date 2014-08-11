### PRELIMINARY DRAFT ###

[JSONPath](http://goessner.net/articles/JsonPath) is a JSON query language that was influenced by Xpath and bears some similarity to jq.  

jq, while being more powerful than JSONPath, nevertheless enables one to write queries that are usually as simple as, and sometimes even simpler than, the corresponding JSONPath queries.  

For example, the XPath expression:
```
/store/book[1]/title
```
would look like this in JSONPath:
```
$.store.book[0].title
```
and like this in jq:
```
.store.book[0].title
```
One important point about jq here is that jq is stream-oriented: the jq expression shown above can be run not just against a single object, but also against a stream of objects.  

In general, given a stream of JSON entities as input, jq will produce a stream of outputs. The input entities may be any mix of any JSON types, not just objects or arrays.

The JSONPath website includes a single-object "database" to illustrate JSONPath queries.  A copy of that JSON object is appended, with thanks to Stefan Goessner, for ease of reference. 

### Concepts
JSONPath distinguishes between the "root object or element" ($) and "the current object or element" (.).  jq simply uses . to refer to the current JSON entity, but it is context dependent, as it can refer to the input stream of the jq process as a whole, or to the output of a filter.  To refer to the input stream of the jq process as a whole, one can bind "." to a jq variable.


### Examples

COMING SOON

### Illustrative Object

```
{ "store": {
    "book": [ 
      { "category": "reference",
        "author": "Nigel Rees",
        "title": "Sayings of the Century",
        "price": 8.95
      },
      { "category": "fiction",
        "author": "Evelyn Waugh",
        "title": "Sword of Honour",
        "price": 12.99
      },
      { "category": "fiction",
        "author": "Herman Melville",
        "title": "Moby Dick",
        "isbn": "0-553-21311-3",
        "price": 8.99
      },
      { "category": "fiction",
        "author": "J. R. R. Tolkien",
        "title": "The Lord of the Rings",
        "isbn": "0-395-19395-8",
        "price": 22.99
      }
    ],
    "bicycle": {
      "color": "red",
      "price": 19.95
    }
  }
}
```