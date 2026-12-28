<!-- Chapter: appC | C Manifolds and bundles | PDF p.582-597 -->


<!-- PAGE 582 -->

## Manifolds and bundles

Life is a short affair; We should try to make it smooth, and free from strife.

Euripides (c. 480-c. 406)

Given a shape or a space to understand, such as a two-dimensional spherical surface, we are usually tempted to embed it in a higher dimensional Euclidean space (e.g. three-dimensional space in this case) in order to examine its structure. However, in studying the spacetimes of general relativity, it is certainly not given that the spacetime of our Universe actually lives in some higher dimensional Euclidean space. We must therefore come to terms with a more intrinsic, geometrical description of the fabric of spacetime in terms of a manifold, without relying on the artifice of embedding it in a higher dimensional space. A manifold has only a little mathematical structure of its own. We only insist that a manifold be a smooth space without awkward discontinuities or unusual joints. Manifolds fit naturally with physical models described in terms of classical field theory which rely on this notion of smoothness. Thus, when we examine singularities, we can characterize them as places where the smooth manifold description breaks down. \( ^{1} \)

A good working definition of a manifold is a space that looks locally flat and Euclidean. This constrains the space to change smoothly, since a space full of discontinuities cannot look Euclidean at each of its points. Coordinates, functions, and curves can be defined on manifolds. We can perform calculus on manifolds, use them to define vectors and, if we choose, define metrics on them in order to work out lengths and angles. Nature, as explained by general relativity, seems to be based on the metric and so these two separate ingredients, manifold and metric, form the basis of the geometrical description of Nature.

The manifold point of view is a natural one for describing the geometry of physics. We call ordinary three-dimensional space, the manifold \(\mathbb{R}^3\) it is simply the space in which 3-vectors live. Space can then be thought of as the manifold \(\mathbb{R}^3\) with a flat metric \(d( , )\) defined on it that can be used to measure lengths. Special relativity asserts that spacetime is the manifold \(\mathbb{R}^4\) (i.e. the space of 4-vectors) with a flat metric \(\eta( , )\) defined on it. In general relativity, spacetime is a manifold, usually called \(\mathcal{M}\), on which a Lorentz metric \(g( , )\) is defined. The curvature of the spacetime is related to the matter distribution in spacetime via Einstein's equation.

In this book, we have been doing our physics on a (pseudo) Riemann manifold, which possesses a connection and a metric. In fact, the Rie-

<!-- FIGURE/IMAGE: image bbox=[685, 123, 958, 231] p.582 -->

C

C. 1 Preliminaries 566

C. 2 Maps and functions 567

C. 3 One-to-one, into, and onto 567

C. 4 Continuous maps 568

C. 5 Manifolds, coordinates, and charts 569

C. 6 Functions on the manifold 571

C. 7 Differentiation on the manifold 572

C. 8 Compact regions 575

C. 9 Curves 575

C.11 Fibre bundles 578  

Chapter summary 580

The material in this appendix lies behind the mathematics presented in this book, particularly the material on differential geometry. Although we have tried to minimize its use in the main body of the book, this mathematics provides the reason why modern general relativity looks the way it does, and is therefore used in many modern books on general relativity. For example, the study of singularities used to understand the structure of black holes and cosmology is especially reliant on the use of many of the ideas introduced here.

<!-- FIGURE/IMAGE: image bbox=[698, 737, 921, 841] p.582 -->

Fig. C.1 The tetramannifold \((\mathcal{M},\mathfrak{g})\) with its metric structure exists at the top of a pyramid of concepts in mathematical


<!-- PAGE 583 -->

\(^{2}\)For those not inclined to venture any further at this stage, here's an executive summary of the content of this appendix: general relativity takes place in smooth spacetime. The most basic mathematical structure that has this smoothness is a manifold. On a manifold, instead of a coordinate transformation we have the diffeomorphism and instead of the idea of a boundary we have the notion of compactness. Tangent vectors live in a manifold called a tangent space. The combination of a manifold and a tangent space is known as a fibre bundle.

(a)

(b)

<!-- FIGURE/IMAGE: image bbox=[62, 348, 167, 377] p.583 -->

<!-- FIGURE/IMAGE: image bbox=[203, 350, 306, 379] p.583 -->

(c)

<!-- FIGURE/IMAGE: image bbox=[73, 390, 162, 421] p.583 -->

(d)

<!-- FIGURE/IMAGE: image bbox=[208, 395, 293, 420] p.583 -->

<!-- FIGURE/IMAGE: image bbox=[123, 437, 246, 472] p.583 -->

(f)

(g)

<!-- FIGURE/IMAGE: image bbox=[63, 482, 303, 646] p.583 -->

(h)

Fig. C.2 (a) Open interval; (b) closed interval; (c) the union of \(A\) and \(B\); (d) the intersection of \(A\) and \(B\); (e) \(A\) is a subset of \(B\); (f) an open ball in \(\mathbb{R}^2\); (g) an open cover of a set \(A\), which is a subset of \(\mathbb{R}^2\); (h) a non-Hausdorff space.

mann manifold is built upon a series of concepts, as shown in Fig. C.1. In this appendix, we take a step back, forgetting many of the mathematical notions we take for granted, such as the distances and times encoded in the metric. We shall deal with manifolds from the primitive point of view that everything needs to be built from scratch. Taking as little baggage as possible with us, we shall attempt to build a set of concepts suitable to describe the geometrical fabric of the Universe. This topic starts with simple notions of sets and intervals and then introduces the study of manifolds and their structure. We finish by describing some simple concepts of fibres and bundles that lie behind the tangent spaces of differential geometry and the physics of gauges. \( ^{2} \)

## C.1 Preliminaries

A space with a metric defined on it is called a metric space. The metric allows us to work out how far points are from other points. We call a space without a metric a topological space. This has less structure, but we tend to describe points in the neighbourhood of other points in terms of parts of the space known as open subsets, which encode its topology. We introduce some of the relevant ideas here and in Fig. C.2. We start with some primitive notions of sets (or collections of objects or points) and intervals (i.e. a subset of points between two end points, or the neighbourhood of points between two end points). A manifold then turns out to be a set with some special properties. Let's start with some definitions:

- The open interval \(a < x < b\), not including the endpoints \(a\) and \(b\) is written \((a, b)\) [Fig. C.2(a)]. The closed interval \(a \leq x \leq b\), which includes the endpoints \(a\) and \(b\) is written \([a, b]\) [Fig. C.2(b)].

- The expression \( p \in A \) denotes that \( p \) is an element of the set \( A \).

- The expression \( A \cup B \) denotes the union of sets \( A \) and \( B \): the set of objects belonging to \( A, B \) or both [Fig. C.2(c)].

- The expression \( A \cap B \) denotes the intersection of sets \( A \) and \( B \): the set of objects belonging to both \( A \) and \( B \) [Fig. C.2(d)].

- The expression \( A \subset B \) denotes that \( A \) is a subset of \( B \) [Fig. C.2(e)].

- The expression \(\varnothing\) denotes the empty set, containing no elements.

- \(\mathbb{R}\) is the set of real numbers.

- We define \(\mathbb{R}^n\) to be the \(n\)-dimensional Euclidean space we usually use for vector algebra. A point in \(\mathbb{R}^n\) is a sequence of real numbers \((x^{1}, x^{2}, x^{3}, \ldots x^{n})\), sometimes called an \(n\)-tuple. The space \(\mathbb{R}^n\) is a metric space: with the distance between points is given by

\[| x - y | = \left[ \sum_ {\mu = 1} ^ {n} (x ^ {\mu} - y ^ {\mu}) ^ {2} \right] ^ {\frac {1}{2}}.\]

(C.1)

An open ball in \(\mathbb{R}^n\) of radius \(r\) centred around a point \(y\) consists of the points \(x\) such that \(|x - y| < r\). This is an example of an open subset of the set \(\mathbb{R}^n\) [Fig. C.2(f)]. It is some region, usually assumed close to \(y\), that doesn't include its boundary.


<!-- PAGE 584 -->

- A set of points \( S \) of \( \mathbb{R}^n \) is open if every point in \( S \) has an open neighbourhood entirely within \( S \). Such a set can be expressed as a union of open balls. Any reasonable chunk of \( \mathbb{R}^n \) is open if we don't include its boundary in the set. A collection \( O \) of open sets is an open cover of a set \( A \) if every point in \( A \) is in the collection \( O \) [Fig. C.2(g)].

- The Hausdorff property of a set in \(\mathbb{R}^n\) is the feature that any two distinct points have neighbourhoods that don't intersect (i.e. any line can be infinitely subdivided). A non-Hausdorff space is typified by branching [Fig. C.2(h)]. We shall only ever deal with Hausdorff spaces.

With the simple notions defined, we move on to discussing how to relate one element of a space to another element in another space.

## C.2 Maps and functions

The basic tool for examining the properties of the various mathematical structures of use in physics is mapping. A map \( f \) from space \( \mathcal{M} \) to space \( \mathcal{N} \) is a rule that associates with an element \( x \) of \( \mathcal{M} \) a unique element \( y \) of \( \mathcal{N} \). The idea is shown in Fig. C.3. The simplest map is a\( ^3 \) real function. For such a function, both \( \mathcal{M} \) and \( \mathcal{N} \) are elements of the set \( \mathbb{R} \) (i.e. the set of real numbers). The function \( f \) takes an element \( x \) and spits out an element \( y \). The notation saying that \( f \) maps elements in \( \mathcal{M} \) to elements in \( \mathcal{N} \) is written as

\[f: \mathcal {M} \to \mathcal {N},\]

(C.2)

or in terms of the elements themselves

\[f: x \mapsto y = f(x).\]

(C.3)

When a map is a real-valued function of n variables we write \(f : \mathbb{R}^n \to \mathbb{R}\). This simply amounts to saying that we input a n-stuple \((x^1, ..., x^n)\) to the function and output a single number.\(^4\)

We can combine different mappings. If we have two maps \( f \) and \( g \), \( f: \mathcal{M} \to \mathcal{N} \) and \( g: \mathcal{N} \to \mathcal{L} \), then there is a map called the composition of \( f \) and \( g \) denoted \( g \circ f \), which maps \( \mathcal{M} \) to \( \mathcal{L} \). In ordinary algebra, \( g \circ f \) would be written as \( g(f(x)) \).

## C.3 One-to-one, into, and onto

The points, mapped from the subset of points \( S \) in \( \mathcal{M} \) to points in \( \mathcal{N} \), form a new set \( T \) called the image of \( S \) under \( f \), or \( f(S) \). The set \( S \) is called the inverse image, i.e. \( S = f^{-1}(T) \). Using the notion of images, we can identify several sorts of mapping.

- If the map is many-to-one, then the inverse image of some point of \(\mathcal{N}\) is not a single point in \(\mathcal{M}\) [Fig. C.4(a)].

- If every point in \( f(S) \) has a unique inverse image point in \( S \), then \( f \) is said to be one-to-one or 1-1 [Fig. C.4(b) and (c)].

- If a map \(\mathcal{M} \to \mathcal{N}\) is defined for all points in \(\mathcal{M}\) (i.e. \(S = \mathcal{M}\)), then the mapping is from \(\mathcal{M}\) into \(\mathcal{N}\) [Fig. C.4(b and c)].

\(^{3}\)In many texts, such as this one, the terms map and function are used interchangeable.

<!-- FIGURE/IMAGE: image bbox=[688, 222, 957, 340] p.584 -->

Fig. C.3 A function as a mapping: input an element \( x \), output an element \( y = f(x) \).

\(^{4}\)Of course, we would usually write this as \(f(x^{1},...,x^{n})=y\).

<!-- FIGURE/IMAGE: image bbox=[688, 459, 951, 588] p.584 -->

<!-- FIGURE/IMAGE: image bbox=[690, 595, 949, 703] p.584 -->

<!-- FIGURE/IMAGE: image bbox=[691, 710, 950, 819] p.584 -->

Fig. C.4 (a) many-to-one and (b) into mappings. (c) A bijection, which is both 1-1 and onto.


<!-- PAGE 585 -->

\(^{5}\)Other terms which are used in the mathematical literature to classify functions are:

- injective = one-to-one;

- surjective = onto;

- bijective = both surjective and injective.

The 'sur' in 'surjective' is from the French sur meaning on. The 'bi' in bijective reminds you that bijective combines two properties.

(a)

<!-- FIGURE/IMAGE: image bbox=[45, 295, 173, 388] p.585 -->

<!-- FIGURE/IMAGE: image bbox=[181, 294, 309, 390] p.585 -->

(c)

<!-- FIGURE/IMAGE: image bbox=[47, 397, 308, 493] p.585 -->

Fig. C.5 Functions discussed in Example C.5.

\(^{6}\)This continuous deformation is only one example of a homeomorphism and the definition in terms of maps makes it rather more general.

- If every point in \(\mathcal{N}\) has an inverse image (not necessarily a unique one), we say it is a mapping from \(\mathcal{M}\) onto \(\mathcal{N}\).

- A map that is both 1-Ornd onto and a bijective [Fig. C]s have a One bijective depends have a unip inverse then a step, which denote \( f^{-1} \):en as S. The step is then also active.

Example C.1

Figure C.5 shows examples of function \( f: \mathbb{R} \to y = f(x) \), which can be thought of as maps from \( \mathbb{R} \) to \( \mathbb{R} \), i.e. \( f: \mathbb{R} \to \mathbb{R} \).

(i) Figure C.5(a) is 1-1, but not onto.

(ii) Figure C.5(b) is onto but not 1-1.

(iii) Figure C.5(c) is a bijection (i.e. both 1-1 and onto).

(iv) Figure C.5(d) is neither 1-1 nor onto.

## C.4 Continuous maps

The mathematician is often looking for ways to say that two spaces or systems look the same, or at least similar, since this constitutes a useful method of classifying the structure of a space. The way this is done in mathematical physics is via the use of morphisms. Roughly, a morphism is a type of map that preserves structure, allowing us to move between two spaces in order to compare them. Two sorts of morphisms are relevant in geometry: the homeomorphism and the diffeomorphism. The latter is the important morphism for general relativity. We shall first meet the homeomorphism which can be used, in this context, to say that two spaces share the same sort of continuous structure. The diffeomorphism is similar, but also includes the idea that the spaces are differentiable.

A map \(\phi : \mathcal{M} \to \mathcal{N}\) is continuous at point \(x\) in \(\mathcal{M}\) if any open set of \(\mathcal{N}\) containing \(\phi(x)\) contains the image of an open set of \(\mathcal{M}\) containing \(x\).

A homeomorphism is a 1-1, onto map from one space to another which is continuous and whose inverse is continuous.

Two spaces with a homeomorphism between them are said to be homeo-

on a phomepoghly sporeper a homeomorsh preserves the topological properties of a space, so that its overall shape or overall structure is a sense. In this sense, as a homeomorphism allows us to say that a space belongs to another space. If this sense is exact, then one example of a homeomorphism to be in mind is a continuous defm object. If you imagine that objects are made from a mother being they then you can perform out bis into another without breaking it, punching holes with clay, glue bisparate parts or healing up holes already there, the objects are loom or phic.


<!-- PAGE 586 -->

Example C.2

Some examples of things that are homeomorphisms and things that aren't are the following. [Some terminology (in italics) is explained later in the chapter.]

I The unit disc is the interior interior circle. It is homeothepic to the interior of a unit square, as the square can be continuously defined in the square.

II The graph of a differentiable function is homeomorphic to the domain of the function.

III A differentiable parametrization of a curve is a homeomorphism between the domain of parametrization and the curve.

IV A coffee mug and doughnut can be continuously deformed into one another (Fig. C.6). This continuous deformation is one example of a homeomorphism, so the coffee mug and doughnut are homeomorphic.

V The set \(\mathbb{R}^n\) is not homeomorphic to \(\mathbb{R}^n\) if \(m\neq n\).

VI The Euclidean real line is not homeomorphic to the circle. (This is because the unit circle is compact, but the real line is not.)

## C.5 Manifolds, coordinates, and charts

As we have said, the symbol \(\mathbb{R}^n\) represents the set of all \(n\)-tuples of real numbers \((x^1, x^2, x^3, ..., x^n)\). This is another way of saying it is the ordinary space in which vectors live. It is also known as flat, Euclidean space. We started with the idea that a manifold is a set of points that, locally, looks like \(\mathbb{R}^n\). A more precise definition is as follows:

The set \(\mathcal{M}\) is a manifold if each point of \(\mathcal{M}\) has an open neighbourhood that is homeomorphic to an open set of \(\mathbb{R}^n\) for some \(n\).

If an object has some point that at no level of magnification can be made to look like the flat space of \(\mathbb{R}^n\), then it is not a manifold. Note that a manifold, on its own, does not preserve lengths, angles, or other geometric quantities.

Example C.3

Some examples of manifolds are the following:

- The \(m\)-dimensional space \(\mathbb{R}^m\) itself is a manifold. It looks locally like \(\mathbb{R}^m\), after all

- The circle \(S^1\) is a manifold. It looks locally like \(\mathbb{R}\) [see Fig. C.7(a)].

- The sphere \(S^2\) is a manifold, looking locally like \(\mathbb{R}^2\) [see Fig. C.7(b)].

- The torus \( T^2 \) is a manifold, looking locally like \( \mathbb{R}^2 \) [see Fig. C.7(c)].

- A plane with a line jutting out of it (Fig. 31.1 in Chapter 31) is not a manifold. The point of intersection never looks smooth at any level of magnification.

- The double cone (Fig. 31.1) is not a manifold. The position where the apex of one cone touches the other never looks smooth.

A point \(\mathcal{P}\) in an \(m\)-dimensional manifold \(\mathcal{M}\) exists independently of any coordinates. However, we want to be able to identify points like \(\mathcal{P}\) on the manifold using our familiar coordinates \((x^{1},\dots,x^{m})\) which, to remind you, live in \(\mathbb{R}^m\). To do this, we need to map between the manifold \(\mathcal{M}\) and \(\mathbb{R}^m\). However, that map won't necessarily be a homeomorphism

<!-- FIGURE/IMAGE: image bbox=[692, 225, 957, 281] p.586 -->

Fig. C.6 A coffee mug can be continuously deformed into a doughnut. Note that this only works because the coffee mug has a handle. A handleless coffee mug is not homeomorphic to the doughnut because, at some stage of the deformation, you would need to rip a hole in the 'deformable clay'. Hole-making is not a continuous deformation.

(a)

<!-- FIGURE/IMAGE: image bbox=[688, 463, 957, 603] p.586 -->

(c)

Fig. C.7 (a) A circle \( S^1 \) looks locally like \( \mathbb{R} \). Note that by 'circle' we mean the one-dimensional space that is the boundary of a disc. (b) A sphere \( S^2 \) looks locally like \( \mathbb{R}^2 \). Note that by 'sphere' we mean the two-dimensional space that is the boundary of a ball (i.e. what is often called a 'spherical surface'). (c) A torus \( T^2 \) is the product space \( S^1 \times S^1 \) obtained from two circles (shown here as the two circles in bold). It looks locally like \( \mathbb{R}^2 \). A torus is the space describing the surface of an (edible) doughnut.


<!-- PAGE 587 -->

<!-- FIGURE/IMAGE: image bbox=[45, 135, 310, 244] p.587 -->

Fig. C.8 An open set \(U\) of the manifold \(\mathcal{M}\) is mapped to the set \(\phi(U)\) in \(\mathbb{R}^m\).

(a)

<!-- FIGURE/IMAGE: image bbox=[48, 351, 291, 451] p.587 -->

(b)

<!-- FIGURE/IMAGE: image bbox=[46, 462, 293, 570] p.587 -->

(c)

<!-- FIGURE/IMAGE: image bbox=[43, 577, 299, 677] p.587 -->

Fig. C.9 Coordinate neighbourhoods, chosen to cover the unit circle manifold. (a) The homeomorphism \(\phi_1\) maps a point from the subset \(U_{1}\) on the manifold to a value \(\theta\). (b) We must exclude the point shown from \(U_{1}\), since this could be mapped to both 0 and \(\theta\). (c) A different subset \(U_{2}\) excludes a different point to that excluded from \(U_{1}\).

since \(\mathcal{M}\) and \(\mathbb{R}^m\) might have different topologies. However, since \(\mathcal{M}\) looks like \(\mathbb{R}^m\) locally, a homeomorphism \(\phi\) (which we call a coordinate function) can be constructed which maps between \(U\) and \(\mathbb{R}^m\), where \(U\) is called a coordinate neighbourhood; this is an open set of the manifold, \(U \subset \mathcal{M}\), which contains \(\mathcal{P}\). In mathematical language, \(\phi : U \to \mathbb{R}^m\), and this setup is shown pictorially in Fig. C.8. The coordinate function \(\phi\) is represented by \(m\) real functions of the point \(\mathcal{P}\), written as \(\{x^1(\mathcal{P}), ..., x^m(\mathcal{P})\}\). This set is also often called a coordinate, for the sake of brevity. There is lots of scope for confusion here because we generally use \(x\) to represent the functions of \(\mathcal{P}\), and the coordinates themselves. A simple shorthand equation to keep in mind is that the coordinates are given by

\[x ^ {\mu} = \phi (\mathcal {P}).\]

(C.4)

In words: Input a point \(S\) from \(U\) and output a point \(x^{\mu}\) in orm. Since \(\phi\) is a homomorphism, we therefore can a unique inverse, we can write in the sense of the way we found

\[\mathcal {P} = \phi^ {- 1} (x ^ {\mu}),\]

(C.5)

which, in words, says that we input a coordinate \( x^{\mu} \) to \( \phi^{-1} \) which outputs a point \( \mathcal{P} \) on the open set \( U \) on the manifold.

We have to focus on the coordinate neighbourhood \( U \subset \mathcal{M} \), rather than on the whole manifold, because the coordinate function \( \phi \) often cannot be 1-1 over the entire manifold (because \( \mathcal{M} \) only looks like \( \mathbb{R}^m \) locally). We only need to be able map the region of \( \mathcal{M} \) close to the point \( \mathcal{P} \) to \( \mathbb{R}^m \) using our particular homeomorphism \( \phi \). We can then map the manifold near other points to \( \mathbb{R}^m \) using a different homeomorphism.

Example C.4

The unit circle is a manifold. We set up a map \(\phi_1\) which takes points on the manifold to the coordinate \(\theta\) in \(\mathbb{R}\), assumed to vary between 0 and \(2\pi\) [see Fig. C.9(a)]. However, this won't work for all points in the manifold since the point \(\mathcal{P}\) which we describe in \(\mathbb{R}\) as \(\theta = 0\) is also ascribed the point in \(\mathbb{R}\) called \(\theta = 2\pi\). The map \(\phi\) that takes points on the manifold to \(\mathbb{R}\) is not 1-1 if we include this point, so we are forced to drop it completely. The subset \(U_{1}\) of \(\mathcal{M}\), for which \(\phi_1\) is well defined, then encompasses all of the unit circle except this troublesome point \(\mathcal{P}\) [see Fig. C.9(b)].

In general, we may need a collection to compen sets, \( U \) and \( \phi_i \) a collection of maps \( \phi_i \), to complete our choice option. We can also be able to patch these easily together manifoldely cover the manifold.

Example C.5

Returning to the unit circle, we can see with an alternative subset of the nan-ifold \(\mathcal{M}\), called \(U_{2}\). This one is well done, as whole of the circle at a point \(\mathcal{Q}\) is \(\pi\). As draw in Fig. 6, we see that the one that a nap \(\phi\) would be \(\pi\) and/or \(-\pi\). The nap \(\phi\) does however take all other points on \(U_{2}\) to capture in the open interval \(-\pi\) to \(-\pi\). We see that by missing \(\mathcal{Q}\) we do capture the point \(\mathcal{P}\) that was not covered by \(U_{1}\). Takeover theory, \(U_{1}\) and \(U_{2}\) are seen to cover \(\mathcal{M}\).


<!-- PAGE 588 -->

Generally, then, the subsets \( U_{i} \) are a family of open subsets that, taken together, cover \( \mathcal{M} \). The map \( \phi_i \) maps from the subset \( U_{i} \) onto an open subset of \( \mathbb{R}^m \). The subset \( U_{i} \) is called a coordinate neighbourhood. The pair \( (U_{i},\phi_{i}) \) is called a chart.\(^7\) The whole family of charts \( \{(U_{i},\phi_{i})\} \) is called an atlas.

Example C.6 Consider two examples of spaces: (i) \(m\)-dimensional Euclidean space. A single chart covers all of this space. (ii) One-dimensional space. There are two possible manifolds: the line \(\mathbb{R}^1\) and the circle \(S^1\). A single chart covers the line. As we saw before, (at least) two charts are needed to cover the circle.

In having more than one set of coordinates (i.e. more than one chart), we do ask that they are compatible. Consider a manifold \(\mathcal{M}\) with overlapping subsets \(U\) and \(V\) (Fig. C.10). The point \(\mathcal{P}\) lies in the overlapping region. Homeomorphisms are defined such that \(\phi : U \to \mathbb{R}^m\) and \(\psi : V \to \mathbb{R}^m\). We have charts \((U, \phi)\) and \((V, \psi)\) and write \(\phi(\mathcal{P}) = x^\mu\) and \(\psi(\mathcal{P}) = y^\mu\). By defining a composite map that combines the two homeomorphisms, we are able to recover the idea of a coordinate transformation. In order to get from \(x^\mu\) to \(y^\mu\) (and motivated by the diagram in Fig. C.10), we write

\[y^{\mu} = \psi \circ \phi^{-1}(x^{\mu}).\]

(C.6)

In words, input a coordinate \( x^{\mu} \) that is taken to a point \( \mathcal{P} \) on \( \mathcal{M} \) and output a coordinate \( y^{\mu} \) that corresponds to the same point.

We are now in the position to put a thing together and write down a more technical description of a manifold. There's very little here we haven't seen it in what

A manifold \(\mathcal{M}\) has the following properties

- Each \(\mathcal{P} \in \mathcal{M}\) lies in at least one \(i\) the set \(U_i\) (i.e. the \(\{U_i\}\) cover is a)

- For each \(i\) there is a homeorphism \(\phi: U_i \to \varphi(J_i)\), where \(\phi(U_i)\) is an open subset of

- Where any two sets \( u_i \) and \( U_j \) which take, we have a composite means point \( u_i \circ j^{-1} \) which takes points in \( \phi_i(U_i \cap U_j) \subset \mathbb{P}^m \) and points in \( \phi_j(U_i \cap U_j) \).

## C.6 Functions on the manifold

As introduced above, a function can be thought of as a map. In addition, a function can be thought of as living on a manifold. However, we really only have access to coordinates in \(\mathbb{R}^m\) and so we often want to input and output these coordinates when interacting with objects defined on the manifold. Let's consider the function \(f:\mathcal{M}\to \mathbb{R}\), that inputs some point \(\mathcal{P}\) in the \(m\)-dimensional manifold \(\mathcal{M}\), and outputs a number

\(^{7}\)A chart is often called a coordinate system by physicists.

<!-- FIGURE/IMAGE: image bbox=[690, 197, 955, 342] p.588 -->

Fig. C.10 A coordinate transformation.


<!-- PAGE 589 -->

<!-- FIGURE/IMAGE: image bbox=[42, 99, 307, 321] p.589 -->

Fig. C.11 A function as a composite map \( f \circ \phi^{-1} : \phi(U) \to \mathbb{R} \).

<!-- FIGURE/IMAGE: image bbox=[42, 373, 310, 540] p.589 -->

Fig. C.12 A function that maps between manifolds.

in \(\mathbb{R}\). The point \(\mathcal{P}\) lies in the subset of \(\mathcal{M}\). The que tell then is shgw to one tell how f assigns a re \(\mathcal{M}\), we to each point in \(\mathcal{M}\), while we only have \(\mathbb{R}^m\)s to co in \(\mathbb{R}^m\)

The answer is shown in Fig. C.11. The homeomorphism \(\phi\) takes \(\mathcal{P}\) to coordinate \(x^{\mu} = \phi (\mathcal{P})\) and \(U\) to coordinate neighbourhood \(\phi (U)\subset \mathbb{R}^m\). This means we can write a composition \(f\circ \phi^{-1}:\phi (U)\to \mathbb{R}\). In words, we input a coordinate \(x^{\mu}\) in the region of \(\mathbb{R}^m\) called \(\phi (U)\) and output a point \(y^{1}\) on real line \(\mathbb{R}\). This is all we ask of this function, which is a machine that takes multidimensional points and outputs a number. The message then is that what we usually call \(y = f(x^{1},x^{2},\dots,x^{m})\) should, when dealing with a function on a manifold that takes \(\mathcal{M}\) to \(\mathbb{R}\), be regarded as

\[y = f \circ \phi^{-1}(x^1, ..., x^m).\]

(C.7)

Another way of saying this is that \( f \circ \phi^{-1}(x^{\mu}) \) is the coordinate representation of the function.

Example C.7

Consider a function that maps between two different \(m\)-dimensional manifolds \(f: \mathcal{M} \to \mathcal{N}\) as shown in Fig. C.12. That is, it takes a point \(\mathcal{P}\) in the \(m\)-dimensional manifold \(\mathcal{M}\) to a point \(f(\mathcal{P})\) on the \(m\)-dimensional manifold \(\mathcal{N}\). Take a chart \((U, \phi)\) on \(\mathcal{M}\) and a chart \((V, \psi)\) on \(\mathcal{N}\). Take \(\mathcal{P}\) to be in \(U\) and \(f(\mathcal{P})\) to be in \(V\). The function has a coordinate representation

\[(y ^ {1}, \dots , y ^ {m}) = \psi \circ f \circ \phi^ {- 1} (x ^ {1}, \dots , x ^ {m}),\]

(C.8)

that is, it's an \(m\)-tuple-valued function \(y^{\mu} = f(x^{\mu})\) as shown in Fig. C.12.

## C.7 Differentiation on the manifold

Let's consider a \(m\)-dimensional manifold \(\mathcal{M}\) and a function \(f:\mathcal{M}\to R\). We differentiate functions by varying them with respect to coordinates \(x^{\mu}\). It might seem like defining differentiation on manifolds should just rely on identifying a function \(f\) and a chart \((U,\phi)\) to map onto \(\mathbb{R}^m\). This would allow us to vary \(f\circ \phi^{-1}\) with respect to coordinates \(x^{\mu}\) giving partial derivatives like \(\frac{\partial}{\partial x^{\nu}} (f\circ \phi^{-1})\). It is, unfortunately, not quite that simple. However, the fix we need provides the manifold with a rich structure that makes the extra effort involved in defining differentiation more than worth it.

First, the problem: it would seem reasonable that \( f \) should be differentiable if \( f \circ \phi^{-1} \) is differentiable, but this is not the case. If \( \psi \) is another homeomorphism such that \( \psi : V \to \mathbb{R}^m \) and \( U \cap V \neq 0 \) then it's not necessarily the case that \( f \circ \psi^{-1} \) is also differentiable. Since we can write that

\[f \circ \psi^ {- 1} = f \circ \phi^ {- 1} \circ (\phi \circ \psi^ {- 1}),\]

(C.9)

we need the coordinate transformation \(\phi \circ \psi^{-1}\) to be differentiable in order that \(f\circ \psi^{-1}\) is also differentiable.


<!-- PAGE 590 -->

Therefore, in order to define differentiate on a map, define with charts \((U_i, p_i)\), we see that if a power regions that \(U_i\) overlaps such that \(U_i \cap U_j \neq \emptyset\), then we do

\[\phi_ {i} \circ \phi_ {j} ^ {- 1}\]

(C.10)

should be infinitely differentiable (a property denoted \( C^\infty \)).\( ^{8} \) We call such homeomorphisms \( C^\infty \)-related. The idea of compatible charts allows us to construct a maximal atlas, which is the atlas that contains every compatible \( C^\infty \)-related chart. (This allows us to ensure that two equivalent spaces with different atlases aren't actually two different manifolds.) A differentiable manifold is then specified by the set \( \mathcal{M} \) and its (unique, maximal) atlas of \( C^\infty \)-related charts \( \{U\} \). Defined in this way, the differentiable manifold carries a significant amount of structure.

Example C.8

Let's consider the simplest possible differentiable manifold. Take a manifold \(\mathcal{N}\) to be \(\mathbb{R}\) and a homeomorphism \(\eta : \mathbb{R} \to \mathbb{R}\) to be the identity \(x \mapsto x\) (or, more simply, \(\eta(x) = x\)). The manifold \(\mathcal{N}\) taken with the maximal atlas that contains the identity is a differentiable manifold. This is because\(^9\) the identity \(\eta(x) = x\) is indeed \(C^\infty\).

Having fixed up differentiation on, we can fold in terms of its home-

able phism, we can charactencti a di between abo functori between

mani C.s. $^{10}$ (refer. o r g. C.12 agi).

A function that maps between manifold \(\mathcal{M} \to \mathcal{N}\) is differentiable if for every coordinate system \((U, V)\) in \(\mathcal{M}\) and map \(\psi \circ f\) are \(\mathbb{R}^m \to \mathbb{R}\) differentiable.

We now have a concept of a differentiable manifold and a differentiable map between manifolds. If we further insist that the map \(\psi \circ f \circ \phi^{-1}\) is invertible (i.e. that there exists a map \(\phi \circ f^{-1} \circ \psi^{-1}\)), and that both \(y = \psi \circ f \circ \phi^{-1}(x)\) and \(x = \phi \circ f^{-1} \circ \psi^{-1}(y)\) are \(C^\infty\), then \(\mathcal{M}\) is said to be diffeomorphic to \(\mathcal{N}\), and the map \(f\) is called a diffeomorphism. Because the map is invertible, the dimension of \(\mathcal{M}\) has to equal that of \(\mathcal{N}\), i.e. \(m = n\). Two diffeomorphic manifolds can be regarded as essentially the same manifold.\(^{11}\)

\( ^{8} \) If  \( f(x_{1},...,x_{n}) \)  is a function defined on an open region S of  \( R^{n} \), then it is differentiable of class  \( C^{k} \)  if all of the partial derivatives or order less than or equal to k exist and are continuous functions on S. A special case is the  \( C^{\infty} \)  (or smooth) function: a map is  \( C^{\infty} \)  if the coordinates of a point in N are infinitely differentiable functions of the coordinates of the inverse image of the point M. All polynomial functions are  \( C^{\infty} \). By contrast, a function like  \( x^{\frac{1}{3}} \)  has a first derivative that is not continuous at the origin (where it blows up), so it is not  \( C^{\infty} \).

\(^{9}\)The identity map \(x \mapsto x\), i.e. \(\eta(x) = x\), is continuous, its first derivative is unity, so is continuous. Subsequent derivatives are zero, which is continuous too.

The map \( f: \mathbb{R} \to \mathbb{R} \) given by \( f(x) = x \) is a diffeomorphism. However, the map \( g: \mathbb{R} \to \mathbb{R} \) given by \( g(x) = x^2 \) is not a diffeomorphism because it is not 1-1 (e.g., \( g(2) = 4 \), but also \( g(-2) = 4 \)). The map \( h: \mathbb{R} \to \mathbb{R} \) given by \( h(x) = x^3 \) is not a diffeomorphism either. Although \( h = 1 \)-1 map, its inverse \( h^{-1}(x) = x^{1/3} \) is not sufficiently smooth (i.e. \( C^\infty \)) at \( x = 0 \), since its first derivative is not defined. The map \( \phi: \mathbb{R}^2 \to \mathbb{R}^2 \) given by \( \phi(x,y) = (x + \frac{y}{2}, y - \frac{x}{2}) \) is a diffeomorphism; the determinant of the Jacobian of the map is non-zero everywhere\(^{12}\) and so the map is invertible.

Example C.9

\(^{10}\)We assume manifold \(\mathcal{M}\) is m-dimensional and manifold \(\mathcal{N}\) is n-dimensional.

\( ^{11} \) A diffeomorphism can only apply to manifolds. This is because of the local smoothness of a manifold that follows from it resembling  \( R^{n} \)  locally. In contrast, a homeomorphism can apply between things that aren't manifolds.

$^{12}$ The Jacobian matrix of the map is the matrix of partial derivatives  $\left(\partial\phi'/\partial x^j\right)$, where in this case  $\phi^i = x^1 + \frac{x^2}{2}$ and  $\phi^2 = x^2 - \frac{x^1}{2}$. The determinant of this matrix is called the Jacobian, and in this case it is equal to  $\frac{5}{4}$ which, crucially, is non-zero.


<!-- PAGE 591 -->

\( ^{13} \) Beyond general relativity, diffeomorphisms are useful in mechanics where they allow an insightful geometrical description of Hamiltonian mechanics. See Geroch's book Geometrical Quantum Mechanics for an introduction.

\(^{14}\)The very important Killing vector fields that tell us about conserve quantities are therefore also most generally given in terms of diffeomorphism.

\[\begin{array}{l} \left(\mathcal {L} _ {\boldsymbol {u}} \boldsymbol {g}\right) _ {\mu \nu} = u ^ {\sigma} g _ {\alpha \beta ; \sigma} + g _ {\alpha \sigma} u ^ {\sigma} _ {; \beta} \\ + g _ {\sigma \beta} u ^ {\sigma} _ {; \alpha}, \end{array}\]

\(^{15}\)Recall that we had

Note that a homeomorphism is basically a diffeomorphism without the differentiability requirement. One way to think about it is that calling a map between two spaces a homeomorphism means that you can deform one space to the other continuously. Calling a map between two spaces a diffeomorphism tells you something extra; it means that it is possible to deform one space to the other smoothly, and that smoothness of the coordinate transformations is independent of the coordinates chosen.

(C.12)

Why are diffeomorphisms so essential for general relativity? A diffeomorphism  \( \phi:M\to M \)  maps a point to another point in the same manifold. Such diffeomorphisms are analogous to active coordinate transformations that transform from one point to another point. If the physics is unaffected by this transformation then this tells us about points that are the same (or indistinguishable). Diffeomorphisms therefore reveal the gauge symmetries of general relativity. \( ^{13} \)  As a result, general relativity is sometimes called a diffeomorphism-invariant theory. Moreover, diffeomorphisms allow us to compare tensors defined at different points on a manifold and so the definition of the Lie derivative  \( \mathcal{L}_{u} \)  (Chapter 33) is most generally given in terms of diffeomorphisms. \( ^{14} \)  In this case, the flow along the integral curves is represented by a diffeomorphism, where the vector field u encoding this flow is referred to as the generator of the diffeomorphism. We use this in the next example.

\[\text { or } (\mathcal {L} _ {\boldsymbol {u}} \boldsymbol {g}) _ {\mu \nu} = 2 u _ {(\alpha ; \beta)}.\]

Example C.10

We can use invariance with respect to diffeomorphisms to justify one of the most fundamental equations in relativity: \(\nabla \cdot T = 0\). Let's use the machinery of Chapter 40 and examine the variation of the matter Lagrangian with the components of the metric

\[\delta S = \int \mathrm{d} ^ {4} x \frac {\delta (\sqrt {- g} \mathcal {L} _ {\mathrm{m}})}{\delta g _ {\mu \nu}} \delta g _ {\mu \nu}.\]

(C.11)

If the variations in the metric components are generated by diffeomorphisms, we have \( ^{15} \delta g_{\mu\nu} = (\mathcal{L}_{\boldsymbol{u}}\boldsymbol{g})_{\mu\nu} = 2u_{(\mu;\nu)} \). For a diffeomorphism-invariant theory we have \( \delta S = 0 \) and so, as a result, we write

\[0 = \int \mathrm{d} ^ {4} x \frac {\delta (\sqrt {- g} \mathcal {L} _ {\mathrm{m}})}{\delta g _ {\mu \nu}} u _ {\mu ; \nu},\]

(C.13)

where we drop the symmetrization of the covariant derivative of \(\pmb{u}\), as \(\delta (\sqrt{-g}\mathcal{L}_{\mathrm{m}}) / \delta g_{\mu \nu}\) is symmetric, and so the integral is unaffected by the presence of the symmetrization. Integrating by parts, we find

\[0 = - \int \mathrm{d} ^ {4} x \sqrt {- g} u _ {\nu} \pmb {\nabla} _ {\mu} \left[ \frac {1}{\sqrt {- g}} \frac {\delta (\sqrt {- g} \mathcal {L} _ {\mathrm{m}})}{\delta g _ {\mu \nu}} \right].\]

(C.14)

This must be true for diffeomorphisms generated by an arbitrary field \(\pmb{u}\) and so, using the definition of \(T\) in terms of the action from Chapter 40, i.e.

\[T ^ {\mu \nu} = \frac {2}{\sqrt {- g}} \frac {\delta (\sqrt {- g} \mathcal {L} _ {\mathrm{m}})}{\delta g _ {\mu \nu}},\]

(C.15)

we can see that the integrand is equivalent to \((\nabla_{\mu}T)^{\mu\nu}=T^{\mu\nu}_{;\mu}=0\) or \(\nabla\cdot T=0\).


<!-- PAGE 592 -->

## C.8 Compact regions

We have stated that a closed interval between points \(a\) and \(b\) on the real line \(\mathbb{R}\) is written \([a, b]\). It has the nice property that it encompasses a finite interval, doesn't have any holes in it, and includes its boundary. This notion can be generalized for a region of a manifold and the general term we will use is compact. If we say a region is compact, we mean that it doesn't do things like (i) go off to infinity; (ii) have bits removed; nor (iii) have bits of its boundary removed. One of the ways of achieving this is to insist that any sequence of points in our region must have a limit (or accumulation point) that also lies in the region.\(^{16}\)

Example C.11

A closed interval \([0,1]\) on \(\mathbb{R}\) is compact, as can be seen by considering the sequence of points defined by \(1 / n\) where \(n > 0\) is a positive integer, each of which lies within that interval, but crucially so does its limit (the point reached when \(n\to \infty\), which is 0 and is a member of the set of points defined by [0,1]). This would not work if we removed the point 0 on the boundary by considering \((0,1]\) instead of \([0,1]\). We conclude that \([0,1]\) is compact, but \((0,1]\) is not compact.

We have defined compactness as an 'upgrade' of the notion of a closed interval \([a,b]\) on \(\mathbb{R}\), so it is not surprising that such a closed interval is compact, but this statement is termed the Heine-Borel theorem.\(^{17}\) In fact, it is also possible to show that a subset of real numbers is compact if and only if it is closed and bounded.\(^{18}\) A compact space can therefore be thought of as a space which, if it has a boundary, includes the boundary as part of the space, and it has no missing parts. Some examples of spaces that are and aren't compact are given below.

Example C.12

- The closed unit disc is compact, as is the sphere \( S^2 \) and the torus \( T^2 \).

- The Euclidean plane is not compact (it contains points that run off to infinity). Neither is the open unit disc (points on its boundary are not included in the space). Nor is the closed disc with a hole in it (it has a missing region).

## C.9 Curves

A curve on a manifold can be described using a parametrization, with a real number \(\lambda\) telling us how far we are along the curve. Thus, if we take the map \(c:[a,b]\to \mathcal{M}\) as shown, the real number \(\lambda\) on the real line \(\mathbb{R}\) is mapped on to the point \(c(\lambda)\in \mathcal{M}\), producing a curve on \(\mathcal{M}\) as \(\lambda\) runs from \(a\) to \(b\). As usual, the homeomorphism \(\phi\) maps from

\(^{16}\)An alternative, and rather grand and formal, way of defining a compact region is to say that a region A is compact if every open cover O contains a finite sub-collection of open sets which also cover A.

\( ^{17} \) We state this theorem without proof here, but see e.g. Spivak's Calculus on Manifolds for the full story on this and other theorems about topological spaces. The theorem is named in honour of the German mathematician Eduard Heine (1821–1881) and the French mathematician Émile Borel (1871–1956).

\( ^{18} \) The term bounded means that the sense isn't run off to infinity but is ended within some finite region; to define a region of a manifold as bounded requires a notion of distance, i.e. it applies only to spaces endowed with a metric.


<!-- PAGE 593 -->

<!-- FIGURE/IMAGE: image bbox=[47, 104, 309, 273] p.593 -->

Fig. C.13 A curve \(c(\lambda)\), expressed in \(\mathbb{R}^m\) by a homeomorphism \(\phi\).

\(^{19}\)This is the idea of a fibre bundle, examined in more detail in the next section.

<!-- FIGURE/IMAGE: image bbox=[42, 450, 310, 613] p.593 -->

Fig. C.14 A vector field in terms of mappings.

\(\mathcal{M}\) to a chart in \(\mathbb{R}^m\). Therefore, the coordinate on the curve on \(\mathcal{M}\) corresponding to some value of \(\lambda\) is given by the composite map

\[x^{\mu} = \phi \circ c(\lambda).\]

(C.16)

In short, input at parameter \(\lambda\) and output a point on the curve \((x^{1},\ldots x^{m}) = \phi \circ c(\lambda)\) in \(\mathbb{R}^m\) (see Fig. C.13).

## C.10 Tangent spaces

Next, we build up to the notion of a vector. An arrow does not properly represent a vector on a manifold. There's no origin or concept of straightness, after all. The vectors we shall discuss are tangent vectors, that is, directional derivatives to curves that live in a manifold. A tangent vector does not live in the same manifold in which curves live, but instead lives in a manifold called a tangent space. There is not one tangent space but many: one, in fact, for each point on the manifold. The tangent spaces can be thought of as floating above the manifold.\(^{19}\)

We shall generalize the procedure of finding a tangent vector as the directional derivative along a curve by declaring:

The tangent vector at \( c(\lambda = 0) \) is defined as the directional derivative of a function \( f(c(\lambda)) \) along the curve \( c(\lambda) \), evaluated at \( \lambda = 0 \).

A curve \( c(\lambda) \) takes the parameter \( \lambda \) from \( \mathbb{R} \) and puts it on the manifold. To take it from the manifold back to \( \mathbb{R} \) we need a function \( f: \mathcal{M} \to \mathbb{R} \). Once we have this, we can evaluate the rate of change of the curve with the parameter \( \lambda \) as follows:

\[\left(\begin{array}{c} \text {Rate of change of } f(\lambda) \text { along } \\ \text { the curve, evaluated at } \lambda = 0 \end{array}\right) = \frac{\mathrm{d}f(c(\lambda))}{\mathrm{d}\lambda} \Bigg|_{\lambda=0} = \frac{\mathrm{d}(f \circ c)}{\mathrm{d}\lambda} \Bigg|_{\substack{\lambda=0 \\ (\lambda=0)}} ,\]

where, in the last part, we've written out the composition.

Using the homeomorphism \(\phi : \mathcal{M} \to \mathbb{R}^m\), we can map the point on the manifold into \(\mathbb{R}^m\), as shown in Fig. C.14, and then the combination \(f \circ c\) can be written as

\[f \circ c = (f \circ \phi^{-1}) \circ (\phi \circ c),\]

(C.18)

where the first bracket \((f\circ \phi^{-1})\) is a real-valued function of a point in \(\mathbb{R}^m\) [that is \(f\circ \phi^{-1} = f(x^{\mu})]\) and the second bracket \((\phi \circ c)\) takes a point \(\lambda\) from \(\mathbb{R}\) and returns a point in \(\mathbb{R}^m\) [that is, it maps out the curve in coordinate space and could therefore be written as \(x^{\mu}(c(\lambda))\)]. Since \(f\circ \phi^{-1}\) and \(\phi \circ c\) are coordinate representations of the function and curve respectively, we can write the derivative in terms of a Leibniz (or chain) rule

\[\begin{array}{r l} \frac {\mathrm{d} (f \circ c)}{\mathrm{d} \lambda} & = \frac {\partial}{\partial x ^ {\mu}} (f \circ \phi^ {- 1}) \frac {\mathrm{d}}{\mathrm{d} \lambda} (\phi \circ c (\lambda)) \\ & = \left. \frac {\partial f (x ^ {\mu})}{\partial x ^ {\mu}} \frac {\mathrm{d} x ^ {\mu} (c (\lambda))}{\mathrm{d} \lambda} \right| _ {\lambda = 0}. \end{array}\]

(C.19)


<!-- PAGE 594 -->

It is this expression that we use to define a vector \(\pmb{v}[f]\). It features the differential operator \(\frac{\partial}{\partial x^{\mu}}\), which supplies the basis vectors, acting on a function \(f\). It comes with a factor \(\left.\frac{\mathrm{d}x^{\mu}(c(\lambda))}{\mathrm{d}\lambda}\right|_{\lambda = 0}\), that we call the \(\mu\)th component and which tells us about the rate of change of the curve \(c\) with \(\lambda\), when it is projected into \(\mathbb{R}^m\). As a result, the tangent vector \(\pmb{v}\) is defined as

\[\boldsymbol {v} [ f ] = \frac {\mathrm{d} x ^ {\mu} (c (\lambda))}{\mathrm{d} \lambda} \Bigg | _ {\lambda = 0} \frac {\partial f}{\partial x ^ {\mu}},\]

(C.20)

where the order of the terms on the right-hand side has been swapped to conform to our usual convention of writing \(\boldsymbol{v} = v^{\mu} \boldsymbol{e}_{\mu}\).

Example C.13

The simplest example results if we let the function \( f \) be the coordinate function \( x^{\nu} = \phi^{\nu}\circ c(\lambda) \) or

\[\phi^ {\nu} \circ c (\lambda) = \phi^ {\nu} (c (\lambda)) = x ^ {\nu} (\lambda).\]

(C.21)

The action of the vector on \(x^{\nu}(\lambda)\) is

\[\boldsymbol {v} [ x ^ {\nu} ] = \frac {\mathrm{d} x ^ {\mu}}{\mathrm{d} \lambda} \frac {\partial x ^ {\nu} (\lambda)}{\partial x ^ {\mu}} = \left. \frac {\mathrm{d} x ^ {\nu} (\lambda)}{\mathrm{d} \lambda} \right| _ {\lambda = 0},\]

(C.22)

thereby measuring the rate of change of the coordinate component \(x^{\nu}\) with \(\lambda\).

We can generalize and say that a tangent vector works on a number of functions (e.g. \( f \) and \( g \)) taken from the set \( \mathcal{F} = C^{\infty}(\mathcal{M}) \) of all smooth functions from \( \mathcal{M} \) to \( \mathbb{R} \) (or \( f, g \in \mathcal{F} \)). We may then firm up the definition a little at this point and say that a tangent vector \( \pmb{v} \) at a point \( \mathcal{P} \in \mathcal{M} \) is a map \( \pmb{v}: \mathcal{F} \to R \), which is (i) linear and (ii) obeys the Leibniz rule, or

(i)

(ii)

\[\begin{array}{c} \boldsymbol {v} (\alpha f + \beta g) = \alpha \boldsymbol {v} (f) + \beta \boldsymbol {v} (g), \\ \boldsymbol {v} (f g) = f \boldsymbol {v} (g) + g \boldsymbol {v} (f), \end{array}\]

where \(\alpha\) and \(\beta\) are arbitrary numbers and the functions are evaluated at the point \(\mathcal{P}\). In this way of viewing tangent vectors, there is a one-to-one correspondence between vectors and derivatives. It is consistent, therefore, to adopt the view that instead of vectors, we can work with derivatives.

There is a class of curves that all pass through \(\mathcal{P}\). If they all have the same tangent vector, then we can identify them. If we have

\[c _ {1} (\lambda = 0) = c _ {2} (\lambda = 0) = \mathcal {P},\]

(C.23)

and

\[\left. \frac {\mathrm{d} x ^ {\mu} (c _ {1} (\lambda))}{\mathrm{d} \lambda} \right| _ {\lambda = 0} = \left. \frac {\mathrm{d} x ^ {\mu} (c _ {2} (\lambda))}{\mathrm{d} \lambda} \right| _ {\lambda = 0},\]

(C.24)

then these give the same vector component at \(\mathcal{P}\). We identify the tangent vector \(\pmb{v}\) with the equivalence class of curves, rather than a single curve.

Lots of curves passing through \(\mathcal{P}\) will have different tangent vectors. All of the tangent vectors at \(\mathcal{P}\), one for each class of curves, form a vector space called a tangent space of the manifold \(\mathcal{M}\) at point \(\mathcal{P}\), denoted \(\mathcal{T}_{\mathcal{P}}\mathcal{M}\). This is shown in Fig. C.15. We examine the generalization of the tangent space in the next section.

(a)

(b)

<!-- FIGURE/IMAGE: image bbox=[688, 698, 956, 790] p.594 -->

Fig. C.15 The tangent space contains the tangent vector of the (a) A set of points in the tangent space at view (b) The point of view earlier in the tangent plane to a surface of an embedded planar space.


<!-- PAGE 595 -->

(a)

<!-- FIGURE/IMAGE: image bbox=[44, 94, 311, 255] p.595 -->

Fig. C.16 (a) The one-dimensional manifold with some tangent vectors identified at each point. (b) The tangent vectors represented as vertical lines. These are the fibres we use to form a bundle.

<!-- FIGURE/IMAGE: image bbox=[45, 357, 308, 488] p.595 -->

Fig. C.17 A fibre bundle resisisting of base space and fibres \(\nu\). The projection \(\pi\) collapses a fibre down to a point

<!-- FIGURE/IMAGE: image bbox=[110, 570, 298, 783] p.595 -->

Fig. C.18 A fibre bundle and its projection \(\pi\).

## C.11 Fibre bundles

Consider a curve, which is itself a one-dimensional manifold \(\mathcal{M}\). Take tangents at each point along the curve [some examples are shown in Fig. C.16(a)]. Drawn in this way, neighbouring tangent vectors intersect each other creating a certain amount of confusion. To avoid this, we could instead draw them as in Fig. C.16(b), rotating them around so they no longer keep bumping into each other. Of course, in this new drawing they no longer so obviously resemble tangent vectors, but let's imagine that we could somehow still encode that information in them. Now lift the tangent vectors for each point off the line so that we have the state of affairs shown in Fig. C.17. This shows the one-dimensional manifold \(\mathcal{M}\). Above each and every point in \(\mathcal{M}\) there is one (one-dimensional) manifold \(\mathcal{V}\) floating above it. The particular tangent vector at a point in \(\mathcal{M}\) is represented by a point on the particular manifold \(\mathcal{V}\) (like beads on an abacus). We call the manifold \(\mathcal{V}\) a fibre. By combining the manifold \(\mathcal{M}\) (the points) and all of the \(\mathcal{V}\)s (the fibres or tangent spaces) we obtain a new, two-dimensional manifold \(\mathcal{VM}\) known as a fibre bundle \(\mathcal{B}\) or, in this special case of tangent spaces, a tangent bundle \(\mathcal{T}\mathcal{M}\).

More generally, then, a fibre bundle \(\mathcal{B}\) is a manifold defined in terms of two other manifolds \(\mathcal{M}\) and \(\mathcal{V}\). Manifold \(\mathcal{M}\) is called the base space and \(\mathcal{V}\) is called the fibre. The dimension of the fibre bundle \(\mathcal{B}\) is always the sum of the dimensions of \(\mathcal{M}\) and \(\mathcal{V}\). There are many copies of \(\mathcal{V}\) in \(\mathcal{B}\). One complete copy of \(\mathcal{V}\) stands above each point in \(\mathcal{M}\).

We can undo the previous construction if we define a continuous map from \(\mathcal{B}\) back down on to \(\mathcal{M}\). This is called the canonical projection \(\pi\) from \(\mathcal{B}\) to \(\mathcal{M}\). This map collapses each fibre down to the corresponding point in \(\mathcal{M}\). If you like, it forgets about the information stored in the fibre, remembering only the point on \(\mathcal{M}\) which the fibre was floating above.

The simplest example of a bundle is a product space of \(\mathcal{M}\) with \(\mathcal{V}\), which is written as \(\mathcal{M} \times \mathcal{V}\). The points in \(\mathcal{M} \times \mathcal{V}\) are pairs of elements \((a, b)\) where \(a\) belongs to \(\mathcal{M}\) and \(b\) belongs to \(\mathcal{V}\) (see Fig. C.18). This is often called a trivial bundle.

Example C.14

Perhaps the simplest of all tangent bundles is formed by taking the base manifold of the unit circle. We shall consider the tangent bundle of circle \(S^1\) tangent vectors to each bundle space \(S^1\) identical to the product space \(S^1 \times S^1\) shown by the cylinder in Fig. C.19 (and, of course trivial bundle). Moreover, \(TS^1\) is a two-dimensional manifold which we can cover with coordinates. In any point is written by a coordinate \(\theta\). A tangent vector \(\boldsymbol{v}\) at any point \(\boldsymbol{v}\) can be written as \(\boldsymbol{v} = y \frac{\partial \theta}{\partial y} \equiv y \boldsymbol{e}_y\), where \(y\) is a coordinate in \(\mathcal{T}_\theta\) (e.g. an amplitude taken from the tangent space floating above the particular angle \(\theta\)). The coordinates \((\theta, y)\) thus tell us about the position on the base space and the coordinate along the fibre.

Bundles are said to be locally trivial if they are formed from a product space. We can ask whether they're also globally trivial: whether the


<!-- PAGE 596 -->

whole bundle can be represented by a product \(\mathcal{M} \times \mathcal{V}\). The example in Fig. C.19, where the bundle resembles a cylinder, is indeed globally trivial. An interesting counterexample of a bundle that is not globally trivial is a twisted bundle. This resembles \(\mathcal{M} \times \mathcal{V}\) locally, but as we move around \(\mathcal{M}\), the fibres twist, so that globally \(\mathcal{B}\) is different from \(\mathcal{M} \times \mathcal{V}\).

Example C.15

Once again, take \(\mathcal{M}\) to be the circle \(S^1\) and \(\mathcal{V}\) to be the real line \(\mathbb{R}\). The trivial bundle simply resembles a two-dimensional cylinder. Now construct a twisted bundle, by forming the fibres into a Möbius strip\(^{20}\) (see Fig. C.20). Locally, this is the same as the cylinder; globally it is not. To see the local similarity, remove a point \(\mathcal{P}\) from the base space. We then have a segment \(S^1 - \mathcal{P}\) and the bundle above this segment can be deformed to look the same as the cylinder. It is only when we look at the whole of the base space that we notice the difference. To see this, consider two segments: \(S^1 - \mathcal{P}\) and \(S^1 - \mathcal{Q}\), where \(\mathcal{P}\) and \(\mathcal{Q}\) are different points. Each is locally trivial (i.e. each can be deformed to look like the cylinder). However, on gluing them together (with a twist) to make a whole we form the Möbius strip.

Formally, we characterize a bundle by looking at its cross section. The cross section of the bundle \(\mathcal{B}\) is a continuous image of the base space \(\mathcal{M}\) in \(\mathcal{B}\), which meets each fibre at a single point (Fig. C.21). This is called the lift of the base space into the bundle. So if we apply the lift via a continuous function \(s:\mathcal{M}\to \mathcal{B}\), followed by the projection \(\pi :\mathcal{B}\rightarrow \mathcal{M}\), we get the identity map from \(\mathcal{M}\) into itself

\[\pi \circ s = I.\]

(C.25)

For the trivial bundle \(\mathcal{M} \times \mathcal{V}\) the cross sections look like continuous functions on \(\mathcal{M}\) which take values in the space \(\mathcal{V}\). So a cross section of \(\mathcal{M} \times \mathcal{V}\) assigns in a continuous way, a point of \(\mathcal{V}\) to each point on \(\mathcal{M}\). This is like an extension of the ordinary idea of a graph of a function.

Example C.16

Consider the cylindrical product bundle \(\mathcal{M} \times \mathcal{V}\). The cross section looks like a curve intersecting each fibre once as it goes around the cylinder. We can also mark out the curve featuring at the zeros of the vectors, called the zero section. There's no guarantee that any old curve intersects this line of zeros. The Möbius bundle is more complicated, but one thing that can be said is that a curve has to cross the zero section. This gives us a way of characterizing the difference between the Möbius strip and trivial bundle.

<!-- FIGURE/IMAGE: image bbox=[705, 102, 953, 256] p.596 -->

<!-- FIGURE/IMAGE: image bbox=[707, 296, 944, 350] p.596 -->

Fig. C.19 The bundle  \( TS^{1} \)  floating above its base space.

20 August Ferdinand Möbied (1790-

sifcne. The Möbionstrip (a non-

dimensional surface that, when enbed

ded in three dimensions, has one

side, and discovered by Möbion and, in

dependently, by Joahe Seedict List

(a)

<!-- FIGURE/IMAGE: image bbox=[691, 518, 957, 825] p.596 -->

(b)

Fig. C.20 (a) The globally trivial bundle. (b) The bundle with a twist, forming a Möbius strip.


<!-- PAGE 597 -->

<!-- FIGURE/IMAGE: image bbox=[53, 143, 313, 375] p.597 -->

Chapter summary

Fig. C.21 The cross section of the bundle \(\mathcal{B}\), formed from the lift \(s\) of the base space \(\mathcal{M}\). This can be thought of as a way of graphing a function on \(\mathcal{M}\) in \(\mathcal{B}\).

- The set \(\mathcal{M}\) is a manifold if each which in \(\mathcal{M}\) has an open neighborhood open which has a continuous 1-1 map onto an open set of \(\mathbb{R}^n\) for some \(n\).

- Morphisms allow us to map between manifolds. A diffeomorphism relates two manifolds which are endowed with a (re)entiable structure (meaning that they are smooth) is the most useful morphism in general relativity. A diffeomorphism that maps a manifold to itself is equivalent to an active coordinate transformation.

- Compact regions don't go off to infinity, or have parts removed or on a boundary.

- Vectors can be defined in terms of derivatives using curves on the manifold and mappings using the expression

\[\boldsymbol {v} [ f ] = \frac {\mathrm{d} (f \circ c)}{\mathrm{d} \lambda}.\]

(C.26)

- A fibre bundle \(\mathcal{B}\) is the combination of a base space \(\mathcal{M}\) and a fibre space \(\mathcal{V}\), with a fibre defined at each point in the base space.
