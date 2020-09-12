This source code project provides a library for implementing graph algorithms as well as implementations of several planarity-related graph algorithms.  The origin of this project is the reference implementation for the [Edge Addition Planarity Algorithm](http://dx.doi.org/10.7155/jgaa.00091), which is now the **fastest** and **simplest** linear-time method for planar graph embedding and planarity obstruction isolation (i.e. Kuratowski subgraph isolation). This project includes implementations of:

* the core [Edge Addition Planarity Algorithm](http://dx.doi.org/10.7155/jgaa.00091) (combinatorial planar graph embedder and planarity obstruction isolator)
* a method for [drawing planar graphs](http://dx.doi.org/10.1007/11618058_47) using visibility representations (as well as an ascii art renderer)
* an [outerplanar graph embedder and outerplanar obstruction isolator](http://dx.doi.org/10.7155/jgaa.00268)
* a number of [subgraph homeomorphism search algorithms](http://dx.doi.org/10.7155/jgaa.00268)
* several useful low-level methods, such as graph depth first search (DFS), lowpoint, and planar embedding face traversal.

There has been successful technology transfer into other projects this project's code or algorithms, including:

* [Debian Linux](https://www.debian.org/) ([doc](https://packages.qa.debian.org/e/edge-addition-planarity-suite.html))
* [Open Graph Drawing Framework](https://ogdf.uos.de/) ([doc](https://ogdf.uos.de/wp-content/uploads/2019/04/ogdf.pdf))
* [Boost](http://www.boost.org/) ([bibl](http://www.boost.org/doc/libs/1_43_0/libs/graph/doc/bibliography.html))
* [LinKnot](http://math.ict.edu.rs:8080/webMathematica/LinkSL/cont.htm) ([bibl](http://math.ict.edu.rs:8080/webMathematica/LinkSL/bibl.htm)),
* [Magma](http://magma.maths.usyd.edu.au/magma/) ([bibl](http://magma.maths.usyd.edu.au/magma/htmlhelp/text1707.htm)), 
* [Nauty](http://cs.anu.edu.au/~bdm/nauty/) ([doc](http://cs.anu.edu.au/~bdm/nauty/nug.pdf)), 
* [Sage](http://www.sagemath.org/) ([bibl](http://www.sagemath.org/development-ack.html)),
* Hagberg's [Python Wrapper](https://github.com/hagberg/planarity/), and
* Gleich's [MatLab Wrapper](https://github.com/dgleich/matlab-bgl/blob/master/boyer_myrvold_planarity_test.m).  
