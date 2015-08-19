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

In summary we have:

* A list of `reasons`
  * The `reason` attribute contains a message about the issue
    * The message may say if the duplication is a similarity or identically where the first one is not so severe as the first one.
    * A mass value that is a numerical quantification of the duplication severity
  * Each reason has the `matches` attribute which is a list
    * file `name`
    * `line`

# Requisites

Looking to this output, we can get the following requisites that are not yet supported:

* Additional attributes
  * line
  * message
* One result may relate to another

# First solution

We segregate this kind of metric from the remaining into two separate sets which are illustrated below:

![Hotspot UML and ER](http://i.imgur.com/X8RTtqa.png?1)

MetricResult becomes a superclass which are extended by:
* `TreeResult` which keeps the default behaviour from `MetricResult` that already exists
* `HotspotResult`

## Pros and Cons

## Side effects

# Future features

There are some features that are desired but we will leave them out for now:

* Store the hotspot code regions, not just the lines
* Give grades for hotspot metrics