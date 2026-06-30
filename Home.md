This source code project provides a library for implementing graph algorithms as well as implementations of several planarity-related graph algorithms.  The origin of this project is the reference implementation for the [Edge Addition Planarity Algorithm](http://dx.doi.org/10.7155/jgaa.00091), which is now the **fastest** and **simplest** linear-time method for planar graph embedding and planarity obstruction isolation (i.e. Kuratowski subgraph isolation). This project includes implementations of:

* the core [Edge Addition Planarity Algorithm](http://dx.doi.org/10.7155/jgaa.00091) (combinatorial planar graph embedder and planarity obstruction isolator)
* a method for [drawing planar graphs](http://dx.doi.org/10.1007/11618058_47) using visibility representations (as well as an ascii art renderer)
* an [outerplanar graph embedder and outerplanar obstruction isolator](http://dx.doi.org/10.7155/jgaa.00268)
* a number of [subgraph homeomorphism search algorithms](http://dx.doi.org/10.7155/jgaa.00268)
* several useful low-level methods, such as graph depth first search (DFS), lowpoint, and planar embedding face traversal.

There has been successful technology transfer into other projects of this project's code or algorithms, including:

* [Debian Linux](https://www.debian.org/) ([doc](https://packages.qa.debian.org/e/edge-addition-planarity-suite.html)), openSUSE ([pkg](https://software.opensuse.org/package/edge-addition-planarity-suite), [bld](https://build.opensuse.org/package/show/openSUSE:Factory/edge-addition-planarity-suite)), Ubuntu, and related  (see [repology](https://repology.org/project/edge-addition-planarity-suite/versions))
* Alpine, ALT, Arch, Fedora, FreeBSD, Manjaro, and MSYS2 (see [repology](https://repology.org/project/planarity/versions))
* [Gentoo Linux](https://www.gentoo.org/) ([doc](https://packages.gentoo.org/packages/sci-mathematics/planarity))
* [SageMath](http://www.sagemath.org/) ([bibl](http://www.sagemath.org/development-ack.html), [code](https://github.com/sagemath/sage/blob/develop/src/sage/graphs/planarity.pyx))
* [Open Graph Drawing Framework](https://ogdf.uos.de/) ([doc](https://ogdf.uos.de/wp-content/uploads/2019/04/ogdf.pdf))
* [Boost](http://www.boost.org/) ([bibl](http://www.boost.org/doc/libs/1_43_0/libs/graph/doc/bibliography.html))
* Gleich's [MatLab-BGL Package](https://github.com/dgleich/matlab-bgl/blob/master/boyer_myrvold_planarity_test.m) uses Boost to make the planarity algorithm available to MatLab developers
* The [RBGL Boost Interface](https://www.bioconductor.org/packages/devel/bioc/manuals/RBGL/man/RBGL.pdf) makes the planarity algorithm available to R developers 
* The [Planarity Python Package](https://pypi.org/project/planarity/) originated by [Aric Hagberg](https://github.com/hagberg) is now a [repo in the Graph Algorithms organization](https://github.com/graph-algorithms/planarity/)
* The [Digraphs](https://github.com/digraphs/Digraphs) Project ([code subdir(s)](https://github.com/digraphs/Digraphs/tree/main/extern))
* [LinKnot](http://math.ict.edu.rs:8080/webMathematica/LinkSL/cont.htm) ([bibl](http://math.ict.edu.rs:8080/webMathematica/LinkSL/bibl.htm))
* [Magma](http://magma.maths.usyd.edu.au/magma/) ([bibl](https://magma.maths.usyd.edu.au/magma/handbook/text/1940)) 
* [Nauty and Traces](https://pallini.di.uniroma1.it/) ([doc](http://cs.anu.edu.au/~bdm/nauty/nug.pdf), [former site](http://cs.anu.edu.au/~bdm/nauty/)) 

For more information, please see the sections below:

[[1. Project Overview]]

[[2. Dev Setup]]

[[3. Test Support]]
