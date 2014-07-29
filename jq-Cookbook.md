For delicacies too choice for the manual. 

#### Filter objects based on the contents of a key ####

E.g., I only want objects whose `genre` key contains `"house"`.

```sh
$ json='[{"genre":"deep house"}, {"genre": "progressive house"}, {"genre": "dubstep"}]'
$ echo "$json" | jq -c '.[] | select(.genre | contains("house"))'
{"genre":"deep house"}
{"genre":"progressive house"}
```

In jq version 1.4+ (that is, sufficiently recent versions of jq after 1.4), you can also use regular expressions, e.g. using the "$json" variable defined above:

```sh
$ echo "$json" | jq -c 'map( select(.genre | test("HOUSE", "i")))'
[{"genre":"progressive house"},{"genre":"progressive house"}]
```

#### Find the most recent object in an S3 bucket ####

```sh
$ json=`aws s3api list-objects --bucket my-bucket-name`
$ echo $json | jq '[.Contents[]] | max_by(.LastModified) | {Key}' 
```

Note the brackets around `.Contents[]`, they make the list of objects into an array that can be sorted.