This source code project provides a library for implementing graph algorithms as well as implementations of several planarity-related graph algorithms.  The origin of this project was to provide reference implementations for [Edge Addition Planarity-Related Algorithms](http://hdl.handle.net/1828/9918). This project includes implementations of:

* the core [Edge Addition Planarity Algorithm](http://dx.doi.org/10.7155/jgaa.00091), which is now the **fastest** and **simplest** linear-time method for planar graph embedding and planarity obstruction isolation (i.e., Kuratowski subgraph isolation)
* a method for [drawing planar graphs](http://dx.doi.org/10.1007/11618058_47) using visibility representations (as well as an ascii art renderer)
* an [outerplanar graph embedder and outerplanar obstruction isolator](http://dx.doi.org/10.7155/jgaa.00268)
* a number of [subgraph homeomorphism search algorithms](http://dx.doi.org/10.7155/jgaa.00268)
* low-level methods, such as for vertex, adjacency list, and edge iteration, visitation tracking, adding/deleting edges, and mixed directed and undirected edges 
* utility methods, such as for copying and duplicating graphs, performing depth first search (DFS), computing lowpoints, determining biconnected components, and traversing planar embedding faces.
* graph I/O methods, such as for adjacency list and matrix formats, G6, and GraphML.

There has been successful technology transfer into other projects of this project's code or algorithms, including:

* [Debian Linux](https://www.debian.org/) ([doc](https://packages.qa.debian.org/e/edge-addition-planarity-suite.html)), openSUSE ([pkg](https://software.opensuse.org/package/edge-addition-planarity-suite), [bld](https://build.opensuse.org/package/show/openSUSE:Factory/edge-addition-planarity-suite)), Ubuntu, and related  (see [repology](https://repology.org/project/edge-addition-planarity-suite/versions))
* Alpine, ALT, Arch, Fedora, FreeBSD, Manjaro, and MSYS2 (see [repology](https://repology.org/project/planarity/versions))
* [Gentoo Linux](https://www.gentoo.org/) ([doc](https://packages.gentoo.org/packages/sci-mathematics/planarity))
* [SageMath](http://www.sagemath.org/) ([bibl](http://www.sagemath.org/development-ack.html), [code](https://github.com/sagemath/sage/blob/develop/src/sage/graphs/planarity.pyx))
* [Open Graph Drawing Framework](https://ogdf.uos.de/) ([doc](https://ogdf.uos.de/wp-content/uploads/2019/04/ogdf.pdf))
* [Boost](http://www.boost.org/) ([bibl](http://www.boost.org/doc/libs/1_43_0/libs/graph/doc/bibliography.html))
* The [Digraphs](https://github.com/digraphs/Digraphs) Project ([code subdir(s)](https://github.com/digraphs/Digraphs/tree/main/extern), [doc](https://docs.gap-system.org/pkg/digraphs/doc/chap5.html#X7E2305528492DDC0))
* [Magma](http://magma.maths.usyd.edu.au/magma/) ([bibl](https://web.archive.org/web/20260801174446/https://magma.maths.usyd.edu.au/magma/handbook/text/1940)) 
* LinKnot: Knot Theory by Computer (see p. 7, 38 in [the book](http://xdel.ru/downloads/lgbooks/%28Series%20on%20Knots%20and%20Everything%20-%20Vol.%2021%29%20Slavik%20Jablan%20%26%20Radmila%20Sazdanovi%C4%87-LINKNOT%20Knot%20Theory%20by%20Computer-WS.pdf))
* [Nauty and Traces](https://pallini.di.uniroma1.it/) ([doc](http://cs.anu.edu.au/~bdm/nauty/nug.pdf), [former site](http://cs.anu.edu.au/~bdm/nauty/)) 
* Gleich's [MatLab-BGL Package](https://github.com/dgleich/matlab-bgl/blob/master/boyer_myrvold_planarity_test.m) uses Boost to make the Edge Addition Planarity Algorithm available to MatLab developers
* The [RBGL Boost Interface](https://www.bioconductor.org/packages/devel/bioc/manuals/RBGL/man/RBGL.pdf) makes a version of the Edge Addition Planarity Algorithm available to R developers
* The [Graph Analysis and Drawing (Grad) Library](https://github.com/renatav/GraphDrawing) makes the Edge Addition Planarity Algorithm available to Java developers (see especially [this Java source file](https://github.com/renatav/GraphDrawing/blob/master/GraphDrawingTheory/src/graph/algorithms/planarity/BoyerMyrvoldPlanarity.java))
* The [Graph Planarity Testing](https://github.com/kbrizov/Graph-Planarity-Testing) project makes the Edge Addition Planarity Algorithm available to C# developers
* The [Planarity Python Package](https://pypi.org/project/planarity/) originated by [Aric Hagberg](https://github.com/hagberg) is now a [repo in the Graph Algorithms organization](https://github.com/graph-algorithms/planarity/). This package makes the entire Edge Addition Planarity Suite's graph library is available to Python developers

For more information, please see the sections below:

[[1. Project Overview]]

[[2. Dev Setup]]

[[3. Test Support]]
