## SocialLink source code

`align` component contains everything needed to recreate the resource from scratch. The software covers the four main blocks described in our recent paper: *data acquisition* phase that populates the **User Index** and the **Entity Index** from raw twitter data and DBpedia chapters, *candidate acquisition* phase that populates the list of candidate profiles for each entity and *candidate selection* phase that produces final alignments. This module also contains an evaluation pipeline used to benchmark and debug the approach.

![approach](https://github.com/Remper/sociallink/raw/master/align-web/images/approach.png)

### Data Acquisition

**User Index** is built from raw Twitter data and stored to PostgreSQL database via the Apache Flink pipeline. All the code regarding the building and testing of **User Index** is located in `eu.fbk.fm.alignments.index` package. 

- `BuildUserIndex` class is used to populate `user_index` and `user_objects` tables that contain all the necessary information about users. 
- `BuildUserLSA` class is a supplementary pipeline that gathers all content related to specific user and computes a dense vector representation of this content using the Latent Semantic Analysis. The results are stored in the `user_text` table. 

Both pipelines are very straightforward to run — they require either a PostgreSQL access or dump the results into the specified file, they require files containing raw Twitter streaming API data that can be optionally gzipped. `BuildUserLSA` also requires precomputed LSA model from the `eu.fbk.utils.lsa` package of [fbk/utils library](https://github.com/fbk/utils).

The rest of the sources in this package include:
- `UserLSAInteractive` script, that is used to test those three tables once the index has been built
- `FillFromIndex` class that is used as a provider of index content for the rest of the component.

### Candidate Acquisition

The Candidate Acquisition phase is represented by the `eu.fbk.fm.alignments.pipeline.SubmitEntities` class. Its job is to submit into the `alignments` table all entity-candidate pairs in preparation for scoring. It uses `eu.fbk.fm.alignments.query` package to construct the query to the **User Index** to get the list candidates.

### Candidate Selection

Candidate Acquisition phase is represented by the `eu.fbk.fm.alignments.pipeline.ScoreEntities` class. It takes all entity-candidate pair from the database, extracts features, queries the DNN API installed separately (see [Remper/pokedem_models repository](https://github.com/Remper/pokedem_models), select the best candidate and saves everything back to the database. `eu.fbk.fm.alignments.scorer` package contains implementations of all features and feature set strategies.

From this point the database contains the resource in the `alignments` table that can be queried directly or extracted in various formats such as RDF of CSV.

### Evaluation

`eu.fbk.fm.alignments.Evaluate` class is a self-contained pipeline that uses a file with gold standard alignment to produce libsvm-compatible feature dumps for training and also performs the evaluation of the entire system.