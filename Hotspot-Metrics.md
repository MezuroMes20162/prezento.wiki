# Context

There are some metrics, like code similarity, that are not defined for every file in a given source code repository. They exist only to point out issues for specific regions in the code. This behaviour breaks Mezuro's aggregation and value interpretation features and consist of a specific case that must be handled accordingly.

# Example

One example of this is the [Flay](http://ruby.sadi.st/Flay.html) metric, which points out code duplications in Ruby. Its YAML output from MetricFu is example:

```yaml
:flay:
  :total_score: '445'
  :matches:
  - :reason: 1) Similar code found in :defn (mass = 72)
    :matches:
    - :name: app/controllers/projects_controller.rb
      :line: '18'
    - :name: app/controllers/repositories_controller.rb
      :line: '29'
  - :reason: 2) Similar code found in :defn (mass = 70)
    :matches:
    - :name: app/controllers/projects_controller.rb
      :line: '30'
    - :name: app/controllers/repositories_controller.rb
      :line: '41'
```

# Requisites

Looking to this output, we can get the following requisites for a HotspotResult that may support Flay and other similar metrics:

* Additional attributes
  * line
  * message
* One result may relate to another

# First solution

We segregate this kind of metric from the remaining into two separate sets that produce two different grades which then are aggregated for a final project grade.

![Imgur](http://i.imgur.com/X8RTtqa.png?1)

# Future Features