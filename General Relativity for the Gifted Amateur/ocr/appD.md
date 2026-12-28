<!-- Chapter: appD | D Embedding | PDF p.598-603 -->


<!-- PAGE 598 -->

Embedding

When a blind beetle crawls over the surface of a curved branch, it doesn't notice that the track it has covered is indeed curved. I was lucky enough to notice what the beetle didn't notice.

Albert Einstein

In everyday life, if an object shows some degree of curvature (like the surface of a bowl, for example) we know about the curvature because the object is embedded in the three-dimensional Euclidean space of our everyday experience.\(^{1}\) Mathematically, we can describe the geometry of the two-dimensional surface of the bowl using the three coordinates of the Euclidean space. It might therefore seem that a natural way to describe curved spacetime would be to embed it in a higher dimensional Euclidean space. However, there is absolutely no evidence that this is how Nature works and so, to avoid introducing unnecessary structure to the geometry of spacetime, we seek a way to describe curved space using only the coordinates available to a geometer confined to that space. Our fate, as geometers of a spacetime that we cannot step outside of is, therefore, a little like that of a beetle walking on the curved surface of the bowl. If the beetle is unable to escape the surface, then the coordinates it uses to measure lengths between points on the bowl will be two-dimensional. Despite this, we can use the notion of embedding to (i) work out the metric of a curved space in terms of those coordinates that a trapped geometer would use, and (ii) given a metric in terms of the coordinates within the surface, to visualize the space by embedding it in a Euclidean space. In order to embed a space, you need more than one more dimension in the Euclidean space than are used in the object's metric.\(^{2}\)

In order to tackle embedding, we start by addressing a related problem. Say we already have an object in Euclidean space. We can then work out the metric on its surface in terms of the coordinates confined within that surface. We do this by relating the Euclidean coordinates to the internal, or object coordinates, and the expression for the metric we then obtain, in terms of the object's coordinates, is known as an induced metric.

Recall that the distance between points in Euclidean 3-space \(\mathbb{R}^3\) with coordinates \(X^{\alpha} = (X,Y,Z)\) is given by

\[\mathrm{d} s ^ {2} = \mathrm{d} X ^ {2} + \mathrm{d} Y ^ {2} + \mathrm{d} Z ^ {2}.\]

(D.1)

<!-- FIGURE/IMAGE: image bbox=[685, 123, 959, 231] p.598 -->

D

Chapter summary 585  

Exercises 586

\(^{1}\)Our discussion in this Appendix follows Zele, which can be consulted for further details.

2 John Nash (1928-2015) is perhaps most fanous for his Nobel Memorial Prize-winning work in Economics. His work in geometry includes the Nash Embedding theorem, which demonstrate that any Riemannian manifold can be embedded in Euclidean space. Silva Nasar's biography of Nash: A Beautiful Mind, comes highly recommended, but should not be confused with the film of the same name, with which he bears little resemblance.


<!-- PAGE 599 -->

This expression generalizes to

\[\mathrm{d} s ^ {2} = \sum_ {\alpha = 1} ^ {N} (\mathrm{d} X ^ {\alpha}) ^ {2}\]

(D.2)

for \(N\)-dimensional Euclidean space in \(\mathbb{R}\). What follows from shall be one objects from the dimensional set into \(\mathbb{R}\). There are two methods to consistently find the intended metrics.

Method I is suitable for when we have an equation for each of the Euclidean coordinates \(X^{\alpha}\) in terms of the coordinates of the D-dimensional object \(x^{\mu}\). We write the coordinates \(X^{\alpha}(x^{1}...x^{D})\), where \(\alpha = 1,...,N\). We start by saying

<!-- FIGURE/IMAGE: chart bbox=[61, 695, 287, 870] p.599 -->

<!-- FIGURE/IMAGE: image bbox=[61, 695, 287, 870] p.599 -->

Fig. D.1 Circle embedded in \(\mathbb{R}^2\).

\[X ^ {\alpha} + \mathrm{d} X ^ {\alpha} = X ^ {\alpha} + \frac {\partial X ^ {\alpha}}{\partial x ^ {\mu}} \mathrm{d} x ^ {\mu}.\]

(D.3)

Then we use eqn D.1 to say

(D.4)

\[\begin{array}{l} \mathrm{d} s ^ {2} = \sum_ {\alpha} (\mathrm{d} X ^ {\alpha}) ^ {2} \\ = \sum_ {\alpha} \frac {\partial}{\partial x ^ {\mu}} \mathrm{d} x ^ {\mu} \frac {\partial}{\partial x ^ {\nu}} \mathrm{d} x ^ {\nu} \\ = g _ {\mu \nu} \mathrm{d} x ^ {\mu} \mathrm{d} x ^ {\nu}, \end{array}\]

where, in the final line, we've noted the general rule that  $d x^{2} = g_{\mu\nu} d x^{\mu} d x^{\nu}$  introduce that the relations between the embedding in the object are  $g_{\mu\nu}$  is equal to the embedding coordinates via

\[g _ {\mu \nu} = \sum_ {\alpha} \frac {\partial X ^ {\alpha}}{\partial x ^ {\mu}} \frac {\partial X ^ {\alpha}}{\partial x ^ {\nu}}.\]

(D.5)

Method II is suitable for use when you can express the shape of the object you're trying to represent in Euclidean coordinates. Again we start with the metric line element in Euclidean space \(\mathrm{d}s^2 = \mathrm{d}X^2 + \mathrm{d}Y^2 + \mathrm{d}Z^2\). We then write an equation describing the object \(Z = f(X, Y)\) in terms of the embedding coordinates, which allows us to eliminate a coordinate \(Z\). We then require an educated guess at some good object-space coordinates \(x^\mu\) to reduce the metric to something convenient.

Example D.1

(a) Consider a circle. If we confine ourselves to the surface of the circle it is a one-dimensional space, so \( D = 1 \). The coordinate of particular points on the circle can be specified by giving an object coordinate \( \theta \).

Start with method I. We can mount a circle in Euclidean \((N = 2)\)-space (see Fig. D.1) by writing

\[X = a \cos \theta \quad \text { and } \quad Y = a \sin \theta ,\]

(D.6)

where \(a\) is the radius of the circle in the Euclidean space. We have therefore written a relationship between the circle's coordinate \(\theta\) and the embedding coordinates \(X^{\alpha}\). Differentiating, we have

\[\frac {\partial X}{\partial \theta} = - a \sin \theta \quad \text { and } \quad \frac {\partial Y}{\partial \theta} = a \cos \theta .\]

(D.7)


<!-- PAGE 600 -->

This enables us to read out the metric component using eqn D.5 as

\[g _ {\theta \theta} = a ^ {2} \sin^ {2} \theta + a ^ {2} \cos^ {2} \theta = a ^ {2},\]

(D.8)

and we have the result

\[\mathrm{d} s ^ {2} = g _ {\theta \theta} \mathrm{d} \theta \mathrm{d} \theta = a ^ {2} \mathrm{d} \theta^ {2}.\]

(D.9)

Now try method II. We write

\[\mathrm{d} s ^ {2} = \mathrm{d} X ^ {2} + \mathrm{d} Y ^ {2} = \mathrm{d} X ^ {2} \left[ 1 + \left(\frac {\partial Y}{\partial X}\right) ^ {2} \right].\]

(D.10)

The equation for the circle in embedding coordinates is \( Y = (a^2 - X^2)^{\frac{1}{2}} \), so we have

\[\frac {\partial Y}{\partial X} = \frac {- X}{(a ^ {2} - X ^ {2}) ^ {\frac {1}{2}}},\]

(D.11)

leading to

\[\mathrm{d} s ^ {2} = \mathrm{d} X ^ {2} \left(1 + \frac {X ^ {2}}{\left(a ^ {2} - X ^ {2}\right)}\right).\]

(D.12)

Now, if we let \( X = a\cos \theta \) and \( \mathrm{d}X = -a\sin \theta \mathrm{d}\theta \), we find (as before)

\[\mathrm{d} s ^ {2} = a ^ {2} \mathrm{d} \theta^ {2}.\]

(D.13)

(b) Let's now go up a dimension and embed the unit \(D = 2\) sphere in \(\mathbb{R}^3\) (see Fig. D.2). We need two object-space coordinates \((x^{1}, x^{2}) = (\theta, \phi)\). We know a parametrization in \(\mathbb{R}^3\) using spherical coordinates with \(r = 1\) we write \((X, Y, Z) = (\sin \theta \cos \phi, \sin \theta \sin \phi, \cos \theta)\). We plug in to find the metric induced by the embedding

\[g_{\theta \theta} = \left(\frac{\partial X}{\partial \theta}\right)^2 + \left(\frac{\partial Y}{\partial \theta}\right)^2 + \left(\frac{\partial Z}{\partial \theta}\right)^2\]

\[= \cos^ {2} \theta \cos^ {2} \phi + \cos^ {2} \theta \sin^ {2} \phi + \sin^ {2} \theta = 1,\]

(D.14)

\[\begin{array}{r c l} g _ {\phi \phi} & = & \left(\frac {\partial X}{\partial \phi}\right) ^ {2} + \left(\frac {\partial Y}{\partial \phi}\right) ^ {2} + \left(\frac {\partial Z}{\partial \phi}\right) ^ {2} = \sin^ {2} \theta \\ & = & \sin^ {2} \theta \sin^ {2} \phi + \sin^ {2} \theta \cos^ {2} \phi = \sin^ {2} \theta , \end{array}\]

(D.15)

and find \( g_{\phi \theta} = 0 \). Wribedcluthe int the \( D = 2 \) sphere is described by the induced line element

\[\mathrm{d} s ^ {2} = \mathrm{d} \theta^ {2} + \sin^ {2} \theta \mathrm{d} \phi^ {2}.\]

(D.16)

Let's now try method II. The equation of the spherical surface in \(\mathbb{R}^3\) is \(X^{2} + Y^{2} + Z^{2} = 1\). Eliminating \(Z\) we have

\[\mathrm{d} s ^ {2} = \mathrm{d} X ^ {2} + \mathrm{d} Y ^ {2} + \frac {(X \mathrm{d} X + Y \mathrm{d} Y) ^ {2}}{1 - X ^ {2} - Y ^ {2}}.\]

(D.17)

Now to check for consistency with some well-chosen coordinates. The metric looks cylindrically symmetric, so we replace \((X,Y)\) with cylindrical coordinates. Use \(X = r\cos \theta\), \(Y = r\sin \theta\), \(X^2 + Y^2 = r^2\) and \(X\mathrm{d}X + Y\mathrm{d}Y = r\mathrm{d}r\). We find

\[\mathrm{d} s ^ {2} = \frac {\mathrm{d} r ^ {2}}{1 - r ^ {2}} + r ^ {2} \mathrm{d} \phi^ {2}.\]

(D.18)

This looks different to the method-I answer, until we realize we can write \( r = \sin \theta \), then \( \mathrm{d}r^2 = \cos^2\theta \mathrm{d}\theta^2 \) and so \( \mathrm{d}s^2 = \mathrm{d}\theta^2 +\sin^2\theta \mathrm{d}\phi^2 \) as we had before.

Let's now turn to the problem of visualizing metrics. Often we are faced with the situation where we are presented with a line element and we want to know what the surface looks like when it's embedded in a higher dimensional Euclidean space. The next example shows an example of how to do this for the Einstein-Rosen bridge.

<!-- FIGURE/IMAGE: image bbox=[707, 359, 932, 574] p.600 -->

Fig. D.2 The 2-sphere, embedded in \(\mathbb{R}^3\).


<!-- PAGE 601 -->

\(Z(r)\)

<!-- FIGURE/IMAGE: image bbox=[42, 183, 257, 314] p.601 -->

Fig. D.3 The function \( Z(r) = \pm [4r_{\mathrm{S}}(r - r_{\mathrm{S}})]^{\frac{1}{2}} \).

<!-- FIGURE/IMAGE: image bbox=[56, 382, 301, 563] p.601 -->

Fig. D.4 The wormhole embedded in \(\mathbb{R}^3\).

\(^{3}\)These regions are called asymptotically flat: they are flat at large distances away from the throat.

(a)

(b)

<!-- FIGURE/IMAGE: image bbox=[44, 684, 309, 770] p.601 -->

Fig. D.5 (a) The wormhole embedded in \(\mathbb{R}^3\) showing a possible spacetime topology. (b) A topologically identical spacetime, showing the wormhole linking two distant points in spacetime.

\(^{4}\)Like the Alcubierre warp drive from Chapter 5, the creation of a wormhole requires negative energies.

Example D.2

The Einstein-Rosen bridge (also known as a wormhole) is described by a \(D = 2\) metric

\[\mathrm{d} s ^ {2} = \frac {r \mathrm{d} r ^ {2}}{r - r _ {\mathrm{S}}} + r ^ {2} \mathrm{d} \phi^ {2},\]

(D.19)

where \(r_{\mathrm{S}}\) is a constant length. Let's embed this into \(\mathbb{R}^3\) using method I. We require

\[\begin{array}{l l l} \left(\frac {\partial X ^ {1}}{\partial r}\right) ^ {2} + \left(\frac {\partial X ^ {2}}{\partial r}\right) ^ {2} + \left(\frac {\partial X ^ {3}}{\partial r}\right) ^ {2} & = & g _ {r r} = \frac {r}{r - r _ {\mathrm{S}}}, \\ \left(\frac {\partial X ^ {1}}{\partial \theta}\right) ^ {2} + \left(\frac {\partial X ^ {2}}{\partial \theta}\right) ^ {2} + \left(\frac {\partial X ^ {3}}{\partial \theta}\right) ^ {2} & = & g _ {\phi \phi} = r ^ {2}. \end{array}\]

(D.20)

We try a set of coordinates \((X\mathrm{L}_{2}X^{2},X^{3}) = (r\cos \theta ,r\sin \theta ,Z(r))\) , which solve the second equation, as can be easily seen. The first equation then becomes

\[1 + \left(\frac{\partial Z(r)}{\partial r}\right)^2 = \frac{r}{r - r_{\mathrm{S}}},\]

(D.21)

which is solved if we set \(Z(r)^2 = 4r_S(r - r_S)\). The function \(Z(r)\) is graphed in Fig. D.3. If it is rotated about the z-axis it generates the spacetime shown in Fig. D.4. The wormhole metric, embedded in \(\mathbb{R}^3\) appears to show two regions of flat\(^3\) spacetime joined by a throat. (The narrow hole down the middle explains the name wormhole, of course.) The metric tells us about the detailed geometry of spacetime, but tells us nothing about the topology of the spacetime, that is, the large scale shape and connectivity of the space. As a result, the wormhole might link two completely different parts of a spacetime. One possibility is shown in Fig. D.5(a), where the wormhole links two distant points in a spacetime. A topologically identical diagram is shown in Fig. D.5(b), revealing that two distant patches of flat spacetime are linked by the wormhole. If the distance between the two regions via the flat space is greater than the distance through the throat, then we potentially have a shortcut between very distant points in spacetime. It has also been suggested that the wormhole might joint two disconnected parts of spacetime, allowing an explorer to visit a different Universe entirely.\(^4\)

There are some surfaces that cannot be embedded in Euclidean space. The most important example for us is hyperbolic space.

Example D.3

Consider a space described by a metric

\[\mathrm{d} s ^ {2} = \mathrm{d} \chi^ {2} + \sinh^ {2} \chi \mathrm{d} \phi^ {2}.\]

(D.22)

Using the method-I rule, we need

\[\begin{array}{r c l} 1 & = & \left(\frac {\partial X}{\partial \chi}\right) ^ {2} + \left(\frac {\partial Y}{\partial \chi}\right) ^ {2} + \left(\frac {\partial Z}{\partial \chi}\right) ^ {2}, \\ \sinh^ {2} \chi & = & \left(\frac {\partial X}{\partial \phi}\right) ^ {2} + \left(\frac {\partial Y}{\partial \phi}\right) ^ {2} + \left(\frac {\partial Z}{\partial \phi}\right) ^ {2}. \end{array}\]

(D.23)

We can try some coordinates for \( X \) and \( Y \) that retain the cylindrical symmetry of this space, and determine the \( Z \) coordinate. We try

\[X = \sinh \chi \cos \phi , \quad Y = \sinh \chi \sin \phi .\]

(D.24)

Plugging in to the sec2nd equad cylind see tha sym $\partial\phi = \mathrm{ind}$ the Z is indea cylindri- cally symmetric. The first equa tells us that

\[\frac {\partial Z}{\partial \chi} = (1 - \cosh^ {2} \chi) ^ {\frac {1}{2}} = (- \sinh^ {2} \chi) ^ {\frac {1}{2}}.\]

(D.25)

This equation has no real solutions. The embedding has failed.


<!-- PAGE 602 -->

This embedding is indeed impossible. There are two options, the first is simply to embed part of the surface. \( ^{5} \)  Perhaps a more satisfactory solution is not to mount the space in Euclidean space, but rather in some other space. For hyperbolic spaces, the natural higher dimensional space is known as pseudo-Euclidean space which has a metric

\[\mathrm{d} s ^ {2} = \mathrm{d} X ^ {2} + \mathrm{d} Y ^ {2} - \mathrm{d} W ^ {2}.\]

(D.26)

Example D.4

(a) Consider a surface  \( X^{2} + Y^{2} - W^{2} = -1 \) , known as a 2-sheet hyperboloid. This can be embedded in pseudo-Euclidean space. \( ^{6} \)  Use the coordinates

\[X = \sinh \chi \cos \theta, \quad Y = \sinh \chi \sin \theta, \quad W = \cosh \chi ,\]

(D.27)

which are consistent with the equation for the surface. Differentiating, we find that

\[\begin{array}{r c l} \mathrm{d} s ^ {2} & = & \mathrm{d} X ^ {2} + \mathrm{d} Y ^ {2} - \mathrm{d} W ^ {2} \\ & = & \mathrm{d} \chi^ {2} + \sinh^ {2} \chi \mathrm{d} \theta^ {2}. \end{array}\]

(D.28)

This is the metric we considered before. We conclude that the embedding is possible in the pseudo-Euclidean metric. The surface defined by these coordinates is shown in the Fig. D.6.

(b) Now try the surface \( X^{2} + Y^{2} - W^{2} = 1 \), known as the one-sheet hyperboloid. This one is solved for the coordinate choice

\[X = \cosh \chi \cos \theta, \quad Y = \cosh \chi \sin \theta, \quad W = \sinh \chi,\]

(D.29)

resulting in the metric

\[\mathrm{d} s ^ {2} = - \mathrm{d} \chi^ {2} + \cosh^ {2} \chi \mathrm{d} \theta^ {2}.\]

(D.30)

Interestingly, we can turn this into something more familiar by setting \(\cosh \chi = r\), from which we find

\[\mathrm{d} s ^ {2} = \frac {\mathrm{d} r ^ {2}}{1 - r ^ {2}} + r ^ {2} \mathrm{d} \theta^ {2},\]

(D.31)

which is simply the metric for the 2-sphere we had before. In fact, we could have generated this metric directly with the choice of coordinates

\[X = r \cos \theta , \quad Y = r \sin \theta , \quad W = \left(r ^ {2} - 1\right) ^ {\frac {1}{2}}.\]

(D.32)

The spherical line element that represents the one-sheet hyperboloid should not be misinterpreted to mean that the shape of the space is a sphere. We have eliminated \( W \) leaving a set of concentric circles behind, with distances encoded in the difference between the circles. (Put another way, we have sliced the spacetime leaving circular cross sections.) If we set \( r = \sin \theta \) as we did for the 2-sphere then we would not be able to solve the equation that defines the surface: \( r^2 - W^2 = 1 \). Setting \( r = \cosh \chi \) does not cause this problem. See Chapter 18 for more details on this space which is very useful in cosmology.

Chapter summary

- Embedding allows us to visualize a metric space by mounting it in a higher dimensional Euclidean space.

\(^{5}\)See Exercise D.4.

\(^{6}\)See exercise D.5 for a generalization of method I to this case.

<!-- FIGURE/IMAGE: image bbox=[709, 318, 937, 454] p.602 -->

Fig. D.6 The 2-sheet hyperboloid embedded in pseudo-Euclidean space.


<!-- PAGE 603 -->

Exercises

(D.1) A parabolic 2-surface in Euclidean 3-space (see Fig. D.7) is described by

\[Z = \frac {a}{2} (X ^ {2} + Y ^ {2}).\]

(D.33)

Using method II, show that this leads to the metric

\[\mathrm{d} s ^ {2} = (1 + a ^ {2} r ^ {2}) \mathrm{d} r ^ {2} + r ^ {2} \mathrm{d} \theta^ {2}.\]

(D.34)

(D.4)

<!-- FIGURE/IMAGE: image bbox=[197, 346, 366, 487] p.603 -->

Fig. D.7 A parabolic 2-surface embedded in \(\mathbb{R}^3\).

(D.2) Embed the \(D = 3\) sphere in \(\mathbb{R}^4\) using method II.

<!-- FIGURE/IMAGE: image bbox=[191, 595, 367, 730] p.603 -->

Fig. D.8 The torus embedded in \(\mathbb{R}^3\)

(D.3) The \(D = 2\) torus may be embedded in \(\mathbb{R}^3\) (Fig. D.8) using the equation for its surface

\[\left[ c + \left(X ^ {2} + Y ^ {2}\right) ^ {\frac {1}{2}} \right] ^ {2} + Z ^ {2} = a ^ {2}.\]

(D.35)

Use method I to determine its induced metric.

We saw in Example D.3 flow embeds a fails for a hyperbolic surface. However an an embeds on this alternate consider a alternative string for a hyperbolic surface

\[\mathrm{d} s ^ {2} = \mathrm{d} \chi^ {2} + \cosh^ {2} \chi \mathrm{d} \phi^ {2}.\]

Using method I show that we have

(D.36)

\[\frac {\partial Z}{\partial \chi} = \left(1 - \sinh^ {2} \chi\right) ^ {\frac {1}{2}}.\]

(D.37)

This equation does enjoy real solutions for \(\sinh \chi \leq 1\), corresponding to the range \(0 \leq \chi \leq \sinh^{-1} 1\). So a partial embedding of this surface is possible. This wasn't the hyperbolic line element we started with, but like that line element, it does have a constant negative curvature. Minding's theorem [named after Ferdinand Minding (1806-1885)] says that all constant-curvature surfaces have the same local geometry, and so the geometry of this line element is representative of the hyperbolic spacetime.

(D.5) Consider the Rindler coordinate system \((x^{1}, x^{2}) = (t, x)\), embedded in a two-dimensional Minkowski space \((T, Y)\) via

\[T = x \sinh t, \quad X = x \cosh t.\]

(D.38)

Compute the components of the induced metric.

Hint: Since we want to work in Minkowski space, rather than Euclidean space, we must use

\[g _ {\mu \nu} = \eta_ {\alpha \beta} \frac {\partial x ^ {\alpha}}{\partial x ^ {\mu}} \frac {\partial x ^ {\beta}}{\partial x ^ {\nu}}.\]

(D.39)
