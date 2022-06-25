As of the current version, the GTAGLIB has two methods that concern normal users: generate() and generate_tag_cloud(). Their details can be found bellow.


***

`
class TagGenerator(only_nouns=True, to_ascii=True, stemmer=None, use_tfidf=True, generate_bigrams = False, semantic_field_size=40, k=40, seed=0)
`

* only_nouns ({True, False}, default = True): if True, will use a pos-tagger to retrieve only nouns from the text. If False, every word available after tokenization will be considered.

* to_ascii ({True, False}, default = True): if True, converts all characters to ascii characters. If false, characters are kept as they are.

* stemmer ({"porter", "snowball", "wordnet", None}, default = None): performs stemmer or lemmatization on every word. "snowball" refers to the algorithm Porter2, while refers to the wordnet lemmatizer from NLTK. If None, no stemming or lemmatization is performed.

* use_tfidf ({True, False}, default = True): If True, uses a TfidfTransformer (TF-IDF model), from scikit-learn, to asses relevance. If False, a CountVectorizer (TF model) from scikit-learn is used instead.

* generate_bigrams ({True, False}, default = False): If True, the TfidfTransformer and the CountVectorizer will produce bigrams. If False, no bigrams will be generated.

* semantic_field_size (int+, default = 40): size of the semantic field, as defined by the works this library is based upon.

* k (int+, default = 40): number of concepts to be kept (dimensionality reduction) during the Latent Semantic Analysis step. This parameter is only valid for method = 1.

* seed (int, default = 0): seed to be used by the random number generator. Currently, not working.


***

`
generate(documents, method=2, root=None, expand_doc_tags = False, max_additions = 0)
`

* documents: list[string] 

* method: {1, 2}, default = 2

* root: string, default = None

* expand_doc_tags: {True, False}, default = False

* max_additions: {0, int+}, default = 0

***


`
generate_tag_cloud(documents, method=2, root=None, generate_atc=False, outputdir="", max_tags = 100, expand_doc_tags = False, max_additions = 0, wordcloud_object = None)
`

* documents: list[string] 

* method: {1, 2}, default = 2

* root: string, default = None

* generate_atc: {True, False}, default = False

* outputdir: string, default = ""

* max_tags: int+, default = 100

* expand_doc_tags: {True, False}, default = False

* max_additions: {0, int+}, default = 0

* wordcloud_object: WordCloud, default = None

***
