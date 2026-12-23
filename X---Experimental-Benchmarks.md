## Experimental Benchmarks Page

This page describes some benchmarks and gives representative
timings and "maxrss" (maximum resident set size) statistics.

When this page was first published in 2018, the main points of
comparison were jq and gojq.  In this edition, we add two Rust
variations of jq: jaq and njq.

Each "test" consists of a combination of a task, typically a jq program,
and some input data (possibly null).  The first test however
involves an md5 program (md5 or md5sum), first so that the md5 value of a particular
JSON file can be shown, and second to give a reference point for comparison.

Each combination of task and input data is assigned a number, given in the form (N); 
for example, the first "test" is:

(1) md5sum jeopardy.json

This page is organized as follows:

* SUMMARY: a table summarizing the performance results shown in the RESULTS section

* SOURCES: one subsection each for DATA and for PROGRAMS

* RESULTS: The results are organized into GROUPS so that the timings
  within each group are roughly comparable.  Groups are identified by
  a string such as "Mac mini M2 Pro (2023), Darwin 24.6.0, arm64".

The versions of the various programs used are given at the start of each GROUP.

### SUMMARY: "Mac mini M2 Pro (2023), Darwin 24.6.0, arm64"

Each cell is real (elapsed) seconds / maxrss in MiB. A blank cell means the test was not run with that program.

| Test | jq | gojq | jaq | njq | dasel | rq |
|---|---|---|---|---|---|---|
| (2) length jeopardy.json | 0.55 / 218 | 0.47 / 225 | 0.25 / 347 | 0.38 / 260 | 0.70 / 409 |  |
| (3) schema.jq jeopardy.json | 5.52 / 219 | 2.56 / 420 | 4.29 / 577 | 3.17 / 266 |  |  |
| (4) testzip.jq | 1.60 / 745 | 0.69 / 762 | 1.41 / 407 | 1.96 / 712 |  |  |
| (5) . jeopardy.json | 2.07 / 218 | 0.65 / 259 | 0.58 / 347 | 0.69 / 328 |  | 2.74 / 226 |
| (6) --stream 'select(length==2)' jeopardy.json | 3.73 / 3 | 3.53 / 14 | no --stream | 6.75 / 955 |  |  |
| (9) length citylots.json | 2.80 / 1258 | 2.62 / 1292 | 1.10 / 1702 | 2.45 / 1350 |  |  |
| (10) '.features\|length' citylots.json | 2.64 / 1769 | 2.56 / 1292 | 1.05 / 1702 | 2.44 / 1350 |  |  |
| (11) schema.jq citylots.json | 33.80 / 1764 | 19.71 / 2062 | 52.29 / 2659 | 52.95 / 1351 |  |  |
| (12) .features[10000].properties.LOT_NUM citylots.json | 2.71 / 1659 | 2.59 / 1292 | 1.34 / 1661 | 2.41 / 1347 |  |  |
| (12s) the same, via --stream and first(inputs) | 0.33 / 3 | 0.18 / 14 | no --stream | 43.58 / 1887 |  |  |


## SOURCES

### SOURCES: DATA
"jeopardy.json" (aka JEOPARDY_QUESTIONS1.json) [54MB]

* https://gitlab.cern.ch/slac_sandbox/ubjson/-/raw/504d419d3e6a4ab87488fcc750bb79c6f5471491/benchmarks/files/jeopardy/jeopardy.json
* https://web.archive.org/web/20180222052746/https://raw.githubusercontent.com/alicemaz/super_jeopardy/master/JEOPARDY_QUESTIONS1.json
* https://drive.google.com/file/d/0BwT5wj_P7BKXb2hfM3d2RHU1ckE/ 
* gzipped: http://skeeto.s3.amazonaws.com/share/JEOPARDY_QUESTIONS1.json.gz 

Description: https://www.reddit.com/r/datasets/comments/1uyd0t/200000_jeopardy_questions_in_a_json_file

"citylots.json" [181MB]
* https://raw.githubusercontent.com/zemirco/sf-city-lots-json/master/citylots.json
* https://drive.google.com/open?id=1dy6PNgsCBol5xBfLUpXXJ6sOnrUZ-QM_

Description: https://github.com/zemirco/sf-city-lots-json


### SOURCES: PROGRAMS

#### "schema.jq"
* https://gist.github.com/pkoppstein/a5abb4ebef3b0f72a6ed (also available at archive.org)

See [*1] for alternative ways to include this module.

#### "testzip.jq"
    def zip(headers):
      headers as $headers
      | [$headers, .] | transpose | map({(.[0]): .[1]}) | add ;

    def testzip(n):
      [range(0;n)] as $row
      | $row | zip( $row|map(tostring) ) ;

    testzip(1000000) | length


## RESULTS

### GROUP: "Mac mini M2 Pro (2023), Darwin 24.6.0, arm64"

Run on 2026-12-22 with `jq-benchmarks.sh` 1.00, using these versions (as reported by each program):

* jq-1.8.2 (Homebrew, /opt/homebrew/bin/jq)
* gojq 0.12.21 (rev: d12562d/go1.27.5) (Homebrew, /opt/homebrew/bin/gojq)
* jaq 3.2.0 (Homebrew, /opt/homebrew/bin/jaq)
* njq 0.2.0 (NeuroJSON; built from source for arm64 with `cargo build --release --target aarch64-apple-darwin`)
* dasel 3.12.1 (arm64)
* rq (dflemstr/rq; arm64; `rq --version` reports "UNKNOWN"). rq 1.x no longer has a query language, so it can only run test (5).
* md5sum (GNU coreutils) 9.11

Notes:

* Each figure is from a single run.
* `user` and `sys` are CPU seconds; `real` is elapsed time; `maxrss` is the maximum resident set size in bytes.
  All are from macOS's `/usr/bin/time -l`. Where the command is a pipeline (`| wc -l`), the figures
  cover the whole pipeline, and `maxrss` is that of its largest process.
* According to file(1), jq, gojq, jaq, njq, dasel rq are all arm64 executables, so they ran natively. 
* gojq runs on more than one thread, which is why its `user` time sometimes exceeds its `real` time.
* For each test, all the programs gave the same output. The schema.jq outputs were identical
  apart from key order (gojq sorts keys), and match the values shown
  in APPENDIX 1.
* dasel and rq do not run jq programs, so they appear only where the page had an equivalent command.
  The dasel command for (2) uses dasel v3's syntax: dasel v3 rejects the page's earlier `dasel --length -f jeopardy.json`.

(1) md5sum jeopardy.json
```
md5sum jeopardy.json
2075398fa049b1c00223b2279ca5281d  jeopardy.json
user   0.11s
sys    0.01s
real   0.13s
maxrss 3604480
```

(2) length jeopardy.json
```
jq-1.8.2 length jeopardy.json
216930
user   0.48s
sys    0.05s
real   0.55s
maxrss 228737024
```

(2 gojq) length jeopardy.json
```
gojq length jeopardy.json
216930
user   0.46s
sys    0.04s
real   0.47s
maxrss 236322816
```

(2 jaq) length jeopardy.json
```
jaq length jeopardy.json
216930
user   0.20s
sys    0.04s
real   0.25s
maxrss 363806720
```

(2 njq) length jeopardy.json
```
njq length jeopardy.json
216930
user   0.33s
sys    0.04s
real   0.38s
maxrss 272171008
```

(2 dasel) length jeopardy.json
```
dasel -i json 'len($root)' < jeopardy.json
216930
user   0.92s
sys    0.08s
real   0.70s
maxrss 428752896
```

(3) schema.jq jeopardy.json
```
jq-1.8.2 -L . --arg nullable true 'include "schema"; schema' jeopardy.json > jeopardy.schema.jq.json
user   5.40s
sys    0.11s
real   5.52s
maxrss 229752832
```

(3 gojq) schema.jq jeopardy.json
```
gojq -L . --arg nullable true 'include "schema"; schema' jeopardy.json > jeopardy.schema.gojq.json
user   3.02s
sys    0.10s
real   2.56s
maxrss 439926784
```

(3 jaq) schema.jq jeopardy.json
```
jaq -L . --arg nullable true 'include "schema"; schema' jeopardy.json > jeopardy.schema.jaq.json
user   4.12s
sys    0.15s
real   4.29s
maxrss 605470720
```

(3 njq) schema.jq jeopardy.json
```
njq -L . --arg nullable true 'include "schema"; schema' jeopardy.json > jeopardy.schema.njq.json
user   3.07s
sys    0.09s
real   3.17s
maxrss 278511616
```

(4) null testzip.jq
```
jq-1.8.2 -n -f testzip.jq
1000000
user   1.44s
sys    0.15s
real   1.60s
maxrss 781336576
```

(4 gojq) null testzip.jq
```
gojq -n -f testzip.jq
1000000
user   1.02s
sys    0.10s
real   0.69s
maxrss 799457280
```

(4 jaq) null testzip.jq
```
jaq -n -f testzip.jq
1000000
user   1.33s
sys    0.07s
real   1.41s
maxrss 426868736
```

(4 njq) null testzip.jq
```
njq -n -f testzip.jq
1000000
user   1.80s
sys    0.14s
real   1.96s
maxrss 746373120
```

(5) . jeopardy.json
```
jq-1.8.2 . jeopardy.json | wc -l
1952372
user   2.04s
sys    0.12s
real   2.07s
maxrss 228900864
```

(5 gojq) . jeopardy.json
```
gojq . jeopardy.json | wc -l
1952372
user   0.75s
sys    0.08s
real   0.65s
maxrss 271335424
```

(5 jaq) . jeopardy.json
```
jaq . jeopardy.json | wc -l
1952372
user   0.59s
sys    0.08s
real   0.58s
maxrss 363757568
```

(5 njq) . jeopardy.json
```
njq . jeopardy.json | wc -l
1952372
user   0.62s
sys    0.07s
real   0.69s
maxrss 343752704
```

(5 rq) . jeopardy.json
```
rq --format readable < jeopardy.json | wc -l
1952372
user   2.25s
sys    1.77s
real   2.74s
maxrss 236781568
```

(6) 'select(length==2)' jeopardy.json # --stream
```
jq-1.8.2 --stream 'select(length==2)' jeopardy.json | wc -l
10629570
user   3.74s
sys    0.11s
real   3.73s
maxrss 3637248
```

(6 gojq) 'select(length==2)' jeopardy.json # --stream
```
gojq --stream 'select(length==2)' jeopardy.json | wc -l
10629570
user   2.94s
sys    2.72s
real   3.53s
maxrss 15040512
```

(6 jaq) 'select(length==2)' jeopardy.json # --stream
```
jaq has no --stream option
```

(6 njq) 'select(length==2)' jeopardy.json # --stream
```
njq --stream 'select(length==2)' jeopardy.json | wc -l
10629570
user   6.55s
sys    0.34s
real   6.75s
maxrss 1001390080
```

(7) null 0
```
jq-1.8.2 -n 0
user   0.001680s
sys    0.002830s
maxrss 3604480
```

(7 gojq) null 0
```
gojq -n 0
user   0.001510s
sys    0.003310s
maxrss 6504448
```

(7 jaq) null 0
```
jaq -n 0
user   0.001450s
sys    0.002790s
maxrss 3604480
```

(7 njq) null 0
```
njq -n 0
user   0.001530s
sys    0.002770s
maxrss 3604480
```

Times are per invocation, based on 1000 iterations of a loop, after subtracting the time of the same loop running true.

(8) md5sum citylots.json
```
md5sum citylots.json
158346af5a90253d8b4390bd671eb5c5  citylots.json
user   0.36s
sys    0.05s
real   0.50s
maxrss 3604480
```

(9) length citylots.json
```
jq-1.8.2 length citylots.json
2
user   2.26s
sys    0.44s
real   2.80s
maxrss 1318944768
```

(9 gojq) length citylots.json
```
gojq length citylots.json
2
user   2.88s
sys    0.22s
real   2.62s
maxrss 1354743808
```

(9 jaq) length citylots.json
```
jaq length citylots.json
2
user   0.86s
sys    0.21s
real   1.10s
maxrss 1784807424
```

(9 njq) length citylots.json
```
njq length citylots.json
2
user   2.16s
sys    0.27s
real   2.45s
maxrss 1416101888
```

(10) '.features|length' citylots.json
```
jq-1.8.2 '.features|length' citylots.json
206560
user   2.23s
sys    0.35s
real   2.64s
maxrss 1854980096
```

(10 gojq) '.features|length' citylots.json
```
gojq '.features|length' citylots.json
206560
user   2.85s
sys    0.20s
real   2.56s
maxrss 1354317824
```

(10 jaq) '.features|length' citylots.json
```
jaq '.features|length' citylots.json
206560
user   0.85s
sys    0.19s
real   1.05s
maxrss 1784823808
```

(10 njq) '.features|length' citylots.json
```
njq '.features|length' citylots.json
206560
user   2.15s
sys    0.28s
real   2.44s
maxrss 1415446528
```

(11) schema.jq citylots.json
```
jq-1.8.2 -L . --argjson nullable true 'include "schema"; schema' citylots.json > citylots.schema.jq.json
user   32.47s
sys    1.15s
real   33.80s
maxrss 1849458688
```

(11 gojq) schema.jq citylots.json
```
gojq -L . --argjson nullable true 'include "schema"; schema' citylots.json > citylots.schema.gojq.json
user   22.51s
sys    1.45s
real   19.71s
maxrss 2161770496
```

(11 jaq) schema.jq citylots.json
```
jaq -L . --argjson nullable true 'include "schema"; schema' citylots.json > citylots.schema.jaq.json
user   48.94s
sys    2.62s
real   52.29s
maxrss 2788573184
```

(11 njq) schema.jq citylots.json
```
njq -L . --argjson nullable true 'include "schema"; schema' citylots.json > citylots.schema.njq.json
user   51.26s
sys    1.42s
real   52.95s
maxrss 1416675328
```

(12) .features[10000].properties.LOT_NUM citylots.json
```
jq-1.8.2 '.features[10000].properties.LOT_NUM' citylots.json
"091"
user   2.24s
sys    0.40s
real   2.71s
maxrss 1739800576
```

(12 gojq) .features[10000].properties.LOT_NUM citylots.json
```
gojq '.features[10000].properties.LOT_NUM' citylots.json
"091"
user   2.86s
sys    0.21s
real   2.59s
maxrss 1354891264
```

(12 jaq) .features[10000].properties.LOT_NUM citylots.json
```
jaq '.features[10000].properties.LOT_NUM' citylots.json
"091"
user   0.88s
sys    0.39s
real   1.34s
maxrss 1741684736
```

(12 njq) .features[10000].properties.LOT_NUM citylots.json
```
njq '.features[10000].properties.LOT_NUM' citylots.json
"091"
user   2.17s
sys    0.22s
real   2.41s
maxrss 1412857856
```

```
jq-1.8.2 -n --stream 'first(inputs | select(.[0] == ["features",10000,"properties","LOT_NUM"])) | .[1]' citylots.json
"091"
user   0.31s
sys    0.01s
real   0.33s
maxrss 3620864
```

```
gojq -n --stream 'first(inputs | select(.[0] == ["features",10000,"properties","LOT_NUM"])) | .[1]' citylots.json
"091"
user   0.16s
sys    0.02s
real   0.18s
maxrss 15073280
```

```
njq -n --stream 'first(inputs | select(.[0] == ["features",10000,"properties","LOT_NUM"])) | .[1]' citylots.json
"091"
user   40.96s
sys    2.24s
real   43.58s
maxrss 1978499072
```


## APPENDIX 1: Output

"jeopardy.schema.json"
```
{
  "air_date": "string",
  "answer": "string",
  "category": "string",
  "question": "string",
  "round": "string",
  "show_number": "string",
  "value": "string"
}
```

"citylots.schema.json"
```
{
  "type": "string",
  "features": [
    {
      "geometry": {
        "coordinates": [
          [
            [
              "JSON"
            ]
          ]
        ],
        "type": "string"
      },
      "properties": {
        "BLKLOT": "string",
        "BLOCK_NUM": "string",
        "FROM_ST": "string",
        "LOT_NUM": "string",
        "MAPBLKLOT": "string",
        "ODD_EVEN": "string",
        "STREET": "string",
        "ST_TYPE": "string",
        "TO_ST": "string"
      },
      "type": "string"
    }
  ]
}
```
## FOOTNOTES

[*1]

These examples use jq's -L option to specify that the module file schema.jq is in the present working directory (pwd).
If the module file is not in the pwd, then one possibility would be to specify the directory using the -L option.
An alternative would be to omit the -L option and to specify the directory in the `include` directive instead, as for example:

jq --arg nullable true 'include "schema" {search: "."}; schema' jeopardy.json

For further details about using `include`, see the jq documentation.

An alternative way to use schema.jq would be to uncomment the very last line (i.e., so it reads `schema`),
and then invoke jq or gojq with the -f option, e.g. as follows:

jq --arg nullable true -f schema.jq INPUTFILE

where INPUTFILE is the input file.
