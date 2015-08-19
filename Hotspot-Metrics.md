# Context

There are some metrics, like code similarity, that are not defined for every file in a given source code repository. They exist only to point out issues for specific regions in the code. This behaviour breaks Mezuro's aggregation and value interpretation features and consist of a specific case that must be handled accordingly.

# First solution

We segregate this kind of metric from the remaining into two separate sets that produce two different grades which then are aggregated for a final project grade.

![Imgur](http://i.imgur.com/X8RTtqa.png?1)