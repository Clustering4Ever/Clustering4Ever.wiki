# Scala algorithms

## Clustering algorithms

### An excelent machine learning scala/java library which keeps your [Smile](https://haifengl.github.io/smile/clustering.html)

### Scalar data

* [Jenks Natural Breaks](https://en.wikipedia.org/wiki/Jenks_natural_breaks_optimization)
  * A mono dimensionnal clustering
* [_K_-Means](clustering/scala/src/main/scala/K-Means/README.md)
  * Complexity **_O(k.n.t)_**
  * Implementation allowing the choice of the dissimilarity measure.
  * **Warning** -> with another distance than Euclidean, similarity matrix in _O(n<sup>2</sup>)_ of each cluster is computed to find the best prototype, depending on cluster size it can becomes way slower than Euclidean
* [Tensor biclustering](https://papers.nips.cc/paper/6730-tensor-biclustering). 
  The original code is proposed by Feizi et al. 2017 NIPS 2017 in [matlab](https://github.com/SoheilFeizi/Tensor-Biclustering) 
### Binary data

* _K_-Modes
  * Complexity **_O(k.n.t)_**
  * Implementation allowing the choice of the dissimilarity measure.
  * **Warning** -> with another distance than Hamming, similarity matrix in _O(n<sup>2</sup>)_ of each cluster is computed to find the best prototype, depending on cluster size it can becomes way slower than Hamming

### Mixed data

* _K_-Protoypes
  * Complexity **_O(k.n.t)_**
  * **Warning*** -> with another distance than Hamming, similarity matrix in _O(n<sup>2</sup>)_ of each cluster is computed to find the best prototype, depending on cluster size it can becomes way slower than HammingEuclidean

## Preprocessing algorithms

* Gradient ascent
    * **Warning**, there's no theorical guaranty with other distance than Euclidean
    * 4 kernels
      * K Nearest Neighbors
      * Gaussian
      * Flat
      * Sigmoid

<p align="center"><img src ="https://media.giphy.com/media/2viYwU7kHW8uNmmKvd/giphy.gif" /></p>

* Rough Set Features Selection

## [Quality Indexes](Documentation/doc/QualityIndexes.md)

### External indexes

* Mutual Information (scala & spark)
* Normalized Mutual Information (scala & spark)

### Internal indexes

* Davies Bouldin (scala & spark)
* Ball-Hall (scala & spark)
* Silhouette (scala)