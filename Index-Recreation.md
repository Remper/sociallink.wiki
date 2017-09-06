### Step 1: generate user LSA index

```
flink run \
  -d \
  -c eu.fbk.fm.alignments.index.BuildUserLSA \
  alignments-1.1-SNAPSHOT-jar-with-dependencies.jar \
    -t /path/to/twitter/stream \
    --lsa-path /path/to/lsa \
    -r /path/to/output
```