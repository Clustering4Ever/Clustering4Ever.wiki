# Scalable algorithms, through Spark

## Clustering algorithms

### Scalar data

#### Batch

* _K_-Means
  * Implementation that will allow choice of the dissimilarity measure.
  * Complexity **_O(k.n.t)_**
  * **Warning*** -> works only with Euclidean distance at the moment
* Self Organizing Maps
* [Mean Shift](https://github.com/beckgael/Mean-Shift-LSH)
  * Complexity
    * Initial complexity **_O(n<sup>2</sup>)_**
    * Improved complexity **_O(n)_** under some conditions

#### Streaming

* [GStream](https://github.com/Spark-clustering-notebook/G-stream)

### Binary data

* _K_-Modes
  * Complexity **_O(k.n.t)_**
  * Implementation that will allow choice of the dissimilarity measure.
  * **Warning*** -> works only with Hamming distance at the moment

### Mixed data

* _K_-Protoypes
  * Complexity **_O(k.n.t)_**
  * **Warning*** -> works only with Hamming and Euclidean distance at the moment
* Self Organizing Maps
  * Mixed topological Map

`*` We deliberately choose to not implement other distances than Hamming and Euclidean for Spark version of _K_-Modes and _K_-Means for reason explain in their Scala cousins versions.

## Preprocessing algorithms

* Gradient ascent (Euclidean)
* Feature selection