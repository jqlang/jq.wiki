For delicacies too choice for the manual. 

TOC
* [Find the maximal elements in an array](#Find the maximal elements in an array)
* [Emit the ids of JSON objects in a Riak database](#Emit the ids of JSON objects in a Riak database)
* [Filter objects based on the contents of a key](#Filter objects based on the contents of a key)
* [Find the most recent object in an S3 bucket](#Find the most recent object in an S3 bucket)
* [Add an element to an object array](#Add on element to an object array)

#### Find the maximal elements of an array ####
```
# Given an array of values as input, generate a stream of values of the 
# maximal elements as determined by f.
# Notes:
# 1. If the input is [] then the output stream is empty.
# 2. If f evaluates to null for all the input elements,
#    then the output stream will be the stream of all the input items.

def maximal_by(f):
  (map(f) | max) as $mx
  | .[] | select(f == $mx);
```
Example:
```
[ {"a":1, "id":1},  {"a":2, "id":2}, {"a":2, "id":3}, {"a":1, "id":4} ] | maximal_by(.a)
```
emits the objects with "id" equal to 2 and 3.
#### Emit the ids of JSON objects in a Riak database ####

The following script illustrates how `curl` and `jq` can work nicely together, especially
if the entities stored at each Riak key are JSON entities.

The specific task we consider is as follows:

**Task:** Given a <a href="https://en.wikipedia.org/wiki/Riak">Riak</a> database at $RIAK with a bucket $BUCKET,
and assuming that each value at each riak key is a JSON entity,
then for each top-level object or array of objects,
emit the value if any of its "id" key; the values should be emitted as a stream, it being understood that
if any of the objects does not have an "id" key, then it should be skipped.

The following script has been tested as a bash script with these values for RIAK and BUCKET:
 
    RIAK=http://127.0.0.1:8098
    BUCKET=test

```sh
curl -Ss "$RIAK/buckets/$BUCKET/keys?keys=stream" |\
  jq -r '.keys[] | @uri' |\
while read key
do
  curl -Ss "$RIAK/buckets/$BUCKET/keys/$key?keys"
done | jq 'if type == "array" then .[] | .id elif type == "object" then .id else empty end'
```

#### Filter objects based on the contents of a key ####

E.g., I only want objects whose `genre` key contains `"house"`.

```sh
$ json='[{"genre":"deep house"}, {"genre": "progressive house"}, {"genre": "dubstep"}]'
$ echo "$json" | jq -c '.[] | select(.genre | contains("house"))'
{"genre":"deep house"}
{"genre":"progressive house"}
```

In jq version 1.4+ (that is, in sufficiently recent versions of jq after 1.4), you can also use regular expressions, e.g. using the "$json" variable defined above:

```sh
$ echo "$json" | jq -c 'map( select(.genre | test("HOUSE", "i")))'
[{"genre":"progressive house"},{"genre":"progressive house"}]
```

#### Find the most recent object in an S3 bucket ####

```sh
$ json=`aws s3api list-objects --bucket my-bucket-name`
$ echo "$json" | jq '.Contents | max_by(.LastModified) | {Key}' 
```
#### Add an element to an object array  ####

Given an array of objects, I want to add another key to all elements in each of those objects based on existing keys:

```sh
  $ json='[{"a":1,"b":2},{"a":1,"b":1}]'
  $ echo "$json" | jq 'map(. + {color:(if (.a/.b) == 1 then "red" else "green" end)})'

>> [{"color":"green","b":2,"a":1},{"color":"red","b":1,"a":1}]
```
**Explanation**
This example uses the `map()` operator. The filter for `map`  copies all the keys of the input object using `.` and then merges this new object with the `color` object using the `+` operator. The `color` object itself is formed using the `if` conditional operator.