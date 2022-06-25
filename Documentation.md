As of the current version, the GTAGLIB has two methods that concern normal users: generate() and generate_tag_cloud(). Their details can be found bellow.


***

`
class TagGenerator(only_nouns=True, to_ascii=True, stemmer=None, use_tfidf=True, generate_bigrams = False, semantic_field_size=40, k=40, seed=0)
`

***

`
generate(self, documents, method=2, root=None, expand_doc_tags = False, max_additions = 0)
`


***


`
generate_tag_cloud(documents, method=2, root=None, generate_atc=False, outputdir="", max_tags = 100, expand_doc_tags = False, max_additions = 0, wordcloud_object = None)
`


***
