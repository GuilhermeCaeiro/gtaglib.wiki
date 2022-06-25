As of the current version, the GTAGLIB has two methods that concern normal users: generate() and generate_tag_cloud(). Their details can be found bellow.


***

`
TagGenerator(only_nouns=True, to_ascii=True, stemmer=None, use_tfidf=True, generate_bigrams = False, semantic_field_size=40, k=40, seed=0)
`

Parameters

* only_nouns ({True, False}, default = True): if True, will use a pos-tagger to retrieve only nouns from the text. If False, every word available after tokenization will be considered.

* to_ascii ({True, False}, default = True): if True, converts all characters to ascii characters. If false, characters are kept as they are.

* stemmer ({"porter", "snowball", "wordnet", None}, default = None): performs stemmer or lemmatization on every word. "snowball" refers to the algorithm Porter2, while "wordnet" refers to the wordnet lemmatizer from NLTK. If None, no stemming or lemmatization is performed.

* use_tfidf ({True, False}, default = True): If True, uses a TfidfTransformer (TF-IDF model), from scikit-learn, to asses relevance. If False, a CountVectorizer (TF model) from scikit-learn is used instead.

* generate_bigrams ({True, False}, default = False): If True, the TfidfTransformer and the CountVectorizer will produce bigrams. If False, no bigrams will be generated.

* semantic_field_size (int+, default = 40): size of the semantic field, as defined by the works this library is based upon.

* k (int+, default = 40): number of concepts to be kept (dimensionality reduction) during the Latent Semantic Analysis step. This parameter is only valid for method = 1.

* seed (int, default = 0): seed to be used by the random number generator. Currently, not working.

Returns

* A TagGenerator object.


***

`
generate(documents, method=2, root=None, expand_doc_tags = False, max_additions = 0)
`

Parameters

* documents (list[string]): List of documents, where each document is a string.

* method ({1, 2}, default = 2): Methods implemented by GTAGLIB. 1 refers to method 1 and 2 to method 2. For further information, refer to the works this library is based upon.

* root (string, default = None): The root words to be used by method 1 to generate the set summary tag cloud. Only works if method = 1.

* expand_doc_tags ({True, False}, default = False): If True and method = 2, for each tag in a semantic field, synonyms (synset names of synonyms that are nouns) will be added. If False or method = 1, synonyms will not be added.

* max_additions ({0, int+}, default = 0): If > 0, upper limit on the number of synonyms to be added for a given tag. If = 0, all synonyms available (considering only synset names) will be added for a given tag.

Returns

* A triple ([abstract_tags[]], set_summary_tags[], [differential_tags[]])

***


`
generate_tag_cloud(documents, method=2, root=None, generate_atc=False, outputdir="", max_tags = 100, expand_doc_tags = False, max_additions = 0, wordcloud_object = None)
`

Parameters

* documents (list[string]): List of documents, where each document is a string.

* method ({1, 2}, default = 2): Methods implemented by GTAGLIB. 1 refers to method 1 and 2 to method 2. For further information, refer to the works this library is based upon.

* root (string, default = None): The root words to be used by method 1 to generate the set summary tag cloud. Only works if method = 1.

* generate_atc ({True, False}, default = False): If True, creates (generates file) the abstract tag cloud. If False, only the set summary tag cloud and the differential tag cloud will be generated.

* outputdir (string, default = ""): Path to the directory where the tag cloud images will be saved. If = "", the images will be saved in the directory where the code is run.

* max_tags (int+, default = 100): Maximum number of words to be shown in the tag clouds. This parameter will be used by the WordCloud object created by GTAGLIB if wordcloud_object = None. If wordcloud_object != None, this parameter is not used.

* expand_doc_tags ({True, False}, default = False): If True and method = 2, for each tag in a semantic field, synonyms (synset names of synonyms that are nouns) will be added. If False or method = 1, synonyms will not be added.

* max_additions ({0, int+}, default = 0): If > 0, upper limit on the number of synonyms to be added for a given tag. If = 0, all synonyms available (considering only synset names) will be added for a given tag.

* wordcloud_object ({WordCloud Object, None}, default= None): If = WordCloud Object, GTAGLIB will use this object to create the tag cloud images. If None, GTAGLIB will create a WordCloud object with default settings.

Returns

* A tuple (set_summary_tags{}, [differential_tags{}]) or a triple ([abstract_tags{}], set_summary_tags{}, [differential_tags{}]), where [differential_tags{}] is used to represent a list of dictionaries, where the each dictionary refers to a document, having tags of that document as keys and relevance scores as values. Those are the dictionaries passed to WordCloud.


***
