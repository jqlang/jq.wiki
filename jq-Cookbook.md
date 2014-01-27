For delicacies too choice for the manual. 

#### Filter objects using contains ####

E.g., I only want objects whose `genre` key contains `"house"`.

```sh
$ json='[{"genre":"deep house"}, {"genre": "progressive house"}, {"genre": "dubstep"}]'
$ echo $json | jq '[.[] | . as $obj | .genre | if contains("house") then $obj else empty end]'
[{"genre":"deep house"}, {"genre": "progressive house"}]
```

_NB: there will be a better way to do this when regex is implemented._



#### Find the most recent object in an S3 bucket ####

```sh
$ json=`aws s3api list-objects --bucket my-bucket-name`
$ echo $json | jq '[.Contents[]] | max_by(.LastModified) | {Key}' 
```

Note the brackets around `.Contents[]`, they make the list of objects into an array that can be sorted.