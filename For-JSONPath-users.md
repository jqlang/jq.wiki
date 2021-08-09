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
and like this in [JSON Pointer](https://tools.ietf.org/html/rfc6901):
```
/store/book/0/title
```
and like this in jq:
```
.store.book[0].title
```
One important point about jq here is that jq is stream-oriented: the jq expression shown above can be run not just against a single object, but also against a stream of objects.  

In general, given a stream of JSON entities as input, jq will produce a stream of outputs. The input entities may be any mix of any JSON types, not just objects or arrays.

### Concepts
##### "."
JSONPath distinguishes between the "root object or element" ($) and "the current object or element" (.).  jq simply uses . to refer to the current JSON entity and so it is context-dependent: it can refer to items in the input stream of the jq process as a whole, or to the output of a filter.  To refer to items in the input stream of the jq process as a whole, one can initially bind "." to a jq variable, e.g. ". as $in".
##### ".."
In jq, the `..` filter generates a stream of all the entities at the ends of all paths, including the "." path.
The first item generated is in fact the input entity itself.

For example, `[1,2] | ..` generates three entities, the array itself, and its two components.

### Examples
The JSONPath website includes a single-object "database" to illustrate JSONPath queries.  With thanks to Stefan Goessner, a copy of that JSON object is appended for ease of reference. The examples in this section can be run against that database.

<table>
<header>
<td>JSONPath               </td><td>jq</td><td>		Result
</header>

<tr><td>$.store.book[*].author	</td><td>.store.book[].author			</td><td> the authors of all books in the store
</tr><tr><td>$..author 		</td><td>..&#124;objects.author			</td><td> all authors (whether of books or not(*)) 
</tr><tr><td>$.store.* 		</td><td>.store # see (**) 				</td><td> everything in the store
</tr><tr><td>$.store..price 	</td><td>.store&#124;..&#124;objects.price 		</td><td> the price of everything in the store (*)
</tr><tr><td>$..book[2] 		</td><td>..&#124;objects&#124;select(has("book")).book[2]	</td><td> the third book mentioned anywhere (*)
</tr><tr><td>$..book[2] 		</td><td>..&#124;objects&#124;.book//empty&#124;.[2]   	</td><td> the third book mentioned anywhere (*)
</tr><tr><td> 			</td><td>.store.book[2]              		</td><td> the third book in the store
</tr><tr><td>$..book[(@.length-1)]	</td><td>..&#124;objects.book[-1]			</td><td> the last-mentioned book amongst all books (*)

</tr><tr><td>$..book[0,1]		</td><td>..&#124;objects.book//empty&#124;.[0:2]	 	</td><td> the first two books (*)
</tr><tr><td>			</td><td>.store.book[0:2]			</td><td> the first two books in the store			
</tr><tr><td>$..book[?(@.isbn)] 	</td><td>..&#124;objects&#124;.book//empty &#124; .[] &#124;select(.isbn) </td><td> all books with an isbn number (*)
</tr><tr><td>			</td><td>.store.book[] &#124; select(.isbn)          </td><td> all books in the store with an isbn number
</tr><tr><td>$..book[?(@.price&lt;10)] </td><td>..&#124;objects&#124;.book//empty &#124; .[] &#124;select(.price &lt; 10) </td><td> all books cheaper than 10 (*)
</tr><tr><td>			</td><td> .store.book[] &#124; select(.price &lt; 10)	      </td><td>all books in the store cheaper than 10
</tr><tr><td>..			</td><td> ..		</td><td> All members of the JSON structure
</table>

(*) These queries will locate the items, irrespective of the specific structure of the input.

(**) The jq query
```
.store|keys
```
yields ["bicycle", "book"] and thus everything in the store (whether bicycyles, books, or anything else)
can be retrieved using:
```
   .store[ .store|keys[] ]
```

or even more succinctly:
```
.store[]
```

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