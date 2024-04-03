# Indexing

## Corpus Indexing
To index a corpus into the NP Solr API, we require the presence of raw parquet corpus file in the mounted volume ``"/data/source"`` of the ``"np-solr-api"`` service. In the data example you have the ``NP_all.parquet`` file that contains a small corpus. To index this corpus into Solr, we do as depicted in the following image:

![Corpus indexing example](https://github.com/nextprocurement/NP-Backend-Dockers/blob/main/static/Images/np_index_corpus.png)

This process creates a corpus collection named ``"np_all"`` in Solr. The collection includes all the metadata available in the corpus file. To maintain consistency among all the possible corpora indexed into the Solr collection, we rename the fields ``"id"``, ``"title"``, and ``"date"`` to these pseudonyms, regardless of their original names. The instructions for performing these field equivalences must be specified in the ``"np_config/config.cf"`` file prior to indexing. For more detailed information, you can refer to [here](https://github.com/nextprocurement/NP-Backend-Dockers/blob/main/np-config/readme.md).

During corpus indexing, an entry is also created in the "corpora" collection. This collection stores information about all the corpus collections indexed in the Solr instances, along with their indexed models.

## Model Indexing

To index a model, the following requirements must be met:

1. A topic model folder should be present in the mounted volume ``"/data/source"`` of the ``"ewb-restapi"``. The folder should be named after the model, containing at least the ``"TMmodel"`` folder and the training configuration file (``"trainconfig.json"``).

2. The model to be indexed must be associated with a corpus that has already been indexed into the Solr instance.

To index a model (e.g., a model named ``"Mallet_5_topics"``), follow the steps illustrated in the image below:

![Model indexing example](https://github.com/nextprocurement/NP-Backend-Dockers/blob/main/static/Images/np_index_model.png)

This process creates a model collection named ``"mallet-5_topics"`` in Solr. The collection includes all the metadata available in the model's ``"TMmodel"`` folder, namely word distribution, size, entropy, coherence, number of active documents, chemical description, labels, vocabulary, and coordinates in a 2D-space for each topic in the model.

Additionally, the corpus collection associated with the model is modified by adding two fields to each document that has a topical representation for that model:

* ``"doctpc_{model_name}"`` contains the document-topic distribution given by the model with the name "model_name".
* ``"sim_{model_name}"`` contains a list of the 50 most similar documents to the given document, according to the model with the name "model_name".
These additional fields are included in the corpus information within the ``"corpora"`` collection. Furthermore, the name of the model collection is added to the list of models associated with that corpus.

# Endpoints

## Collections
The endpoints in this category refer to generic Solr-related operations that, in principle, **will only be used internally:**
- ``/collections/createCollection/``: Creates a Solr collection.
- ``/collections/deleteCollection/``: Deletes a Solr collection.
- ``/collections/listCollections/``: List all collections available in the Solr instance.
- ``/collections/query/``: Performs a generic Solr query.

## Corpora
These endpoints performs corpora-related operations, that is, those related with the management, indexing and listing of linguistic data sets or collections known as corpora:
- ``/corpora/deleteCorpus/``: Deletes a corpus collection.
- ``/corpora/indexCorpus/``: Index a corpus in a Solr collection, the name of such a collection being that of the logical corpus that describes the corpus.
- ``/corpora/listAllCorpus/``: List all the corpus collections available in the Solr instance.
- ``/corpora/listCorpusModels/``: List all the models associated with a specific corpus previously indexed in Solr.

## Models
These endpoints performs models-related operations, that is, those related with the management, indexing and listing of topic models:
- ``/models/deleteModel/``: Deletes a model collection.
- ``/models/indexModel/``: Index the model information in a model collection and its corresponding corpus collection.
- ``/models/listAllModels/``: List all model collections available in the Solr instance.

## Queries

Below is a list of queries accessible for retrieving information from the corpus and indexed models within Solr via the NP Solr API.

| Endpoint                      | Internal name | Returns                                                                                                                              | Format                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-------------------------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| getThetasDocById              | Q1            | Document-topic distribution of a selected document in a corpus collection.                                                           | ```{"thetas": thetas}```                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| getCorpusMetadataFields       | Q2            | Name of the metadata fields available for a specific corpus collection.                                                              | ```{"metadata_fields": meta_fields}```                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| getNrDocsColl                 | Q3            | Number of documents in a collection.                                                                                                 | ```{"ndocs": ndocs}```                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| getDocsWithHighSimWithDocByid | Q5            | Documents that have a high semantic relationship with a selected document based on the document-topic distribution of a given model. | ```[{"id": id1, "score": score1 }, {"id": id2, "score": score2 }, ...]```                                                                                                                                                                                                                                                                                                                                                                                                            |
| getMetadataDocById            | Q6            | Metadata of a selected document in a corpus collection.                                                                              | ```{"metadata1": metadata1, "metadata2": metadata2, "metadata3": metadata3, ... }```                                                                                                                                                                                                                                                                                                                                                                                                 |
| getDocsWithString             | Q7            | Ids of the documents in a corpus collections in which a given field contains a given string.                                         | ```[{"id": id1}, {"id": id2}, ...]```                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| getTopicsLabels               | Q8            | Label associated to each of the topics in a given topic model.                                                                       | ```[{"id": id1, "tpc_labels": label1 }, {"id": id2, "tpc_labels": label2}, ...]```                                                                                                                                                                                                                                                                                                                                                                                                   |
| getTopicTopDocs               | Q9            | Top documents for a given topic.                                                                                                     | ```[{"id": id1, "thetas": thetas1, "num_words_per_doc": num_words_per_doc1 }, {"id": id2, thetas": thetas2, "num_words_per_doc": num_words_per_doc2}, ...]```                                                                                                                                                                                                                                                                                                                        |
| getModelInfo                  | Q10           | Information (chemical description, label, statistics, top docs, etc.) associated to each topic in a model collection.                | ```[{"id":id1, "betas": betas1, "alphas": alphas1, "topic_entropy":entropies1, "topic_coherence":cohrs1, "ndocs_active":active1, "tpc_descriptions":desc1, "tpc_labels":labels1, "coords":coords1, "top_words_betas":top_words_betas1,}, {"id":id2, "betas": betas2, "alphas": alphas2, "topic_entropy":entropies2, "topic_coherence":cohrs2, "ndocs_active":active2, "tpc_descriptions":desc2, "tpc_labels":labels2, "coords":coords2, "top_words_betas":top_words_betas2}, ...]``` |
| getDocsSimilarToFreeTextTM    | Q14           | Documents that are semantically similar to a free text based on the document-topic distribution of a given model.                    | ```[{"id": id1, "score": score1 }, {"id": id2, "score": score2 }, ...]```                                                                                                                                                                                                                                                                                                                                                                                                            |
| getDocsRelatedToWord          | Q20           | Documents related to a word according to a given topic model.                                                                        | ```{"topic_id":"topic_id_value","topic_str":"topic_string_value","similarity_score":similarity_score_value,"docs":[{"id":"doc_id_value","topic_relevance":topic_relevance_value,"num_words_per_doc":num_words_value},{"id":"doc_id_value","topic_relevance":topic_relevance_value,"num_words_per_doc":num_words_value},...]}```                                                                                                                                                      |
| getDocsSimilarToFreeTextEmb   | Q21           | Documents that are semantically similar to a given free text using BERT embeddings.                                                  | ```[{"id": id1, "title": title1, "score": score1 }, {"id": id2, "title": title2, "score": score2 }, ...]```                                                                                                                                                                                                                                                                                                                                                                          |