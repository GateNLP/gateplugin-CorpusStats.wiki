# CorpusStatsCollocationsPR Developer Documentation

See also the [User Documentation](https://johann-petrak.github.io/gateplugin-CorpusStats/doc-CorpusStatsCollocationsPR)

## Association measure calculation

Probability estimates:
* the basic "event" or item counted is a context. The total number of contexts is counted and the number of times each term or pair occurs one or more times in a context is also counted. 
* A context is formed like this:
  * if a `spanAnnotationType` is specified, then contexts are confined to be within each span, otherwise the whole document is used as a single span. 
  * if a `splitAnnotationType` is specified, then contexts are confined to the areas between split annotations or a split annotation and the beginning or end of a span, this is called a split-span. 
  * if a `slidingWindowSize` is specified, then at least one context is created from the split-span. If the split-span is larger than the context window size (if there are more terms in the split-span) then a context is created for each sequence of `slidingWindowSize` terms withing the split-span. 
  * if a context does not contain at least two terms, it is ignored, however it is not checked if the terms are of the same or different types if two term types are used
* Total number of contexts: ![.](http://chart.apis.google.com/chart?cht=tx&chl=N_c)
* Number of contexts a term a occurs in one or more times: ![.](http://chart.apis.google.com/chart?cht=tx&chl=c(a))
* Number of contexts the terms a and b cooccur in: ![.](http://chart.apis.google.com/chart?cht=tx&chl=c(a,b)=c(b,a))
* The default way to calculate probabilities p(a) for a term a or p(a,b) for a pair (a,b) is 
![p(t)=\frac{c(a)}{N_c}, p(a,b)=\frac{c(a,b)}{N_c}](http://chart.apis.google.com/chart?cht=tx&chl=p%28t%29%3D%5Cfrac%7Bc%28a%29%7D%7BN_c%7D%2C%20p%28a%2Cb%29%3D%5Cfrac%7Bc%28a%2Cb%29%7D%7BN_c%7D)


