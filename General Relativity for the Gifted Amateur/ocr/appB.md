<!-- Chapter: appB | B Conventions and notation | PDF p.579-581 -->


<!-- PAGE 579 -->

B

B. 1 Electromagnetic units 562

B. 2 Vectors, 1-forms and tensors 562

B. 3 Covariant derivatives 564

\(^{1}\)Almost all books on classical and quantum field theories use Heaviside-Lorentz units, though the famous textbooks on electrodynamics by Landau and Lifshitz and by Jackson do not.

\(^{2}\)These units are named after the English electrical engineer O. Heaviside (1850–1925) and the Dutch physicist H. A. Lorentz (1853–1928).

3 We use passive transformations in this subject. That is to say, our transformations change the coordinates describing the position of an event, rather than changing the position of the event itself: the latter being an active transformation. Sidney Coleman notes that, in criminal circles, a passive transformation is analogous to an alias (the criminal is an event, after the transformation they remain at the position of the crime in spacetime, but they look different owing to the transformation), while the active transformation is like an alibi (the criminal/event is transformed to a different position in spacetime to the position of the crime).

## Conventions and notation

This appendix contains a summary of some of the choices of conventions and notation we have made in the book.

## B.1 Electromagnetic units

In SI units, Maxwell's equations in free space can be written as

(B.1)

\[\begin{array}{l l} \vec {\nabla} \cdot \vec {E} = \frac {\rho}{\epsilon_ {0}}, & \vec {\nabla} \times \vec {E} = - \frac {\partial \vec {B}}{\partial t}, \\ \vec {\nabla} \cdot \vec {B} = 0, & \vec {\nabla} \times \vec {B} = \mu_ {0} \vec {J} + \frac {1}{c ^ {2}} \frac {\partial \vec {E}}{\partial t}. \end{array}\]

Although SI units are preferable for many applications in physics, the desire to make our (admittedly often complicated) equations as simple as possible motivates a different choice of units for the discussion of electromagnetism in field theory.\(^{1}\) We therefore choose the Heaviside–Lorentz\(^{2}\) system of units (also known as the ‘rationalized Gaussian CGS’ system) which can be obtained from SI by setting \(\epsilon_{0} = \mu_{0} = 1\). Thus, the electrostatic potential \(V(\vec{x}) = q/4\pi\epsilon_{0}|\vec{x}|\) of SI becomes \(V(\vec{x}) = q/4\pi|\vec{x}|\) in Heaviside–Lorentz units, and Maxwell's equations can be written as

\(^{4}\)Upstairs components are sometimes called covariant components. We mostly avoid this terminology.

\[\begin{array}{lll}\vec{\nabla}\cdot\vec{E}=\rho,&\quad&\vec{\nabla}\times\vec{E}=-\frac{1}{c}\frac{\partial\vec{B}}{\partial t},\\\vec{\nabla}\cdot\vec{B}=0,&\quad&\vec{\nabla}\times\vec{B}=\frac{1}{c}(\vec{J}+\frac{\partial\vec{E}}{\partial t}).\end{array}\]

(B.2)

Using our other choice of \( c = 1 \) obviously removes the factors of \( c \) too.

## B.2 Vectors, 1-forms and tensors

In a particular basis, a vector is described by a set of components. If the basis is rotated, then the components will change, but the length of the vector will be unchanged.\(^{3}\) Three-vectors (or 3-vectors) have three spatial components [such as \((A^{x}, A^{y}, A^{z})\) in a Cartesian coordinate system] and denoted by a letter with an arrow on top, such as \(\vec{A}\) or \(\vec{p}\). The components of 3-vectors are listed with a Roman index taken from the middle of the alphabet: e.g. \(A^{i}\), with \(i = 1,2,3\) so that we can write components \(A^{i} = (A^{1}, A^{2}, A^{3})\). We sometimes use the names of coordinates for the components: e.g. \(A^{i} = (A^{x}, A^{y}, A^{z})\). Component labels for vectors are always written in the upstairs position\(^{4}\) (e.g. \(A^{i}\)) and never downstairs (\(A_{i}\)).


<!-- PAGE 580 -->

In most applications, we deal with  $(3+1)$-dimensional spacetime. A four-vector (or 4-vector) that lives in this spacetime is a vector-valued object with a single timelike component and three spacelike components, which themselves form a three-vector. Four vectors are displayed in bold script (e.g. v). All bold-script quantities are coordinate free, existing independently of a specific basis. When referred to basis, four-vector components are given a Greek index: for example,  $v^\mu$ where  $\mu = 0, 1, 2, 3$. We write  $v^\mu = (v^0, v^1, v^2, v^3)$ or  $(v^0, v^i)$ or  $(v^0, v^i)$. The zeroth component,  $v^0$, is the timelike part. Basis vectors are written as  $e_\mu$ (and sometimes  $\partial/\partial v^\mu$), so we can write a vector in terms of its components as  $v = v^\mu e_\mu$ with a bold part on both sides of the equality. $^5$

The vector's natural partner is the 1-form. These are written in frame-independent form using bold type with a tilde, e.g. \(\tilde{\boldsymbol{A}}\). Like vectors they can be split into components and basis 1-forms, the latter written as \(\omega^{\mu}\) (and sometimes \(dx^{\mu}\)). In terms of components and basis 1-forms, we write \(\tilde{\boldsymbol{A}} = A_{\mu} \omega^{\mu}\). Components of 1-forms always have the index written in the down position.\(^6\) An example of a familiar 1-form is the gradient of a function \(f(x^{\mu})\), whose components are the derivatives \(\frac{\partial f}{\partial x^{\mu}}\), which is sometimes written as \(\partial_{\mu} f\) and sometimes written using the comma notation such that \(\frac{\partial f}{\partial \tau^{\mu}} = f_{,\mu}\).

We use the Einstein convention that all indices repeated in both an up and down Innner are summed. Innner \(\overline{A}\) denotes even lower and tensors with scalar products \(\langle \overline{A}, v \rangle = g_{\mu\nu} v^{\mu}\). Do not produce \(\langle s, r \rangle\) as equivalent products. Even tensor products are \(g_{\mu\nu} v^{\mu} u^{\nu}\) which the \(g_{\mu\nu}\) are the components of the metric.

Tensors are treated as slot machines and given bold symbols like  \( \boldsymbol{T}(, ) \) . Their valence is specified separately in the form  \( (n,m) \) , meaning n slots for 1-forms and m slots for vectors. \( ^{7} \)  When the slots are filled, the tensor outputs a number. Components can be extracted using the basis vectors  \( e_{\mu} \)  and basis 1-forms  \( \omega^{\nu} \)  via equations such as the following for a  \( (2,2) \)  tensor:  \( S(\omega^{\mu},\omega^{\nu},e_{\alpha},e_{\beta}) = S^{\mu\nu}_{\alpha\beta} \) . Tensors can be combined using outer products denoted  \( \otimes \) , or wedge products denoted  \( \wedge \) , with the relationship  \( v \wedge u = v \otimes u - u \otimes v \) . Tensors can also be written in terms of their components using this notation

\[\boldsymbol {S} = S _ {\alpha \beta} ^ {\mu \nu} \left(\boldsymbol {e} _ {\mu} \otimes \boldsymbol {e} _ {\mu} \otimes \boldsymbol {\omega} ^ {\alpha} \otimes \boldsymbol {\omega} ^ {\beta}\right).\]

(B.3)

Symmetrization of components is denoted with a round bracket, such as

\[T ^ {(\alpha \beta)} = \frac {1}{2} (T ^ {\alpha \beta} + T ^ {\beta \alpha}).\]

(B.4)

Antisymmetrization of components is denoted with a square bracket, such as

\[T ^ {[ \alpha \beta ]} = \frac {1}{2} (T ^ {\alpha \beta} - T ^ {\beta \alpha}).\]

(B.5)

The trace of a tensor is denoted by an italic letter, $^{8}$ e.g. $T = T^{\mu}_{\mu}$ Tensor components are sometimes denoted with the coordinates (e.g. $\mu = t, r, \theta, \phi$) and sometimes, equivalently, numbers (e.g. $\mu = 1...4$). Using the latter, ordered indices $|\mu\nu|$ are arranged such that $\mu < \nu$.

$^{5}$ Also in  $(3+1)$ dimensions we generally denote a 4-volume and a volume volume. The invariant volume is also given by the variable constant 3 is the derivative of  $\Sigma$ for other texts are for invariant 4-volume but we reserve  $\mathrm{d}\Omega^{2} \mathrm{dy}^{2} + \sin^{2}\theta^{2}$ for the angular element. The spherical line element.

\(^{6}\)These are sometimes called contravariant components.

\(^{7}\)On the few occasions we want to make an argument about a general matrix, rather than about a tensor, we denote the matrix \(\underline{X}\).

8 The most important tensor is the subject is the metric. This is a (0,2) tensor $g(\mu,\nu)$ with components $g_{\mu\nu} = g(\mu,\epsilon,\nu) = \epsilon_\mu \cdot \epsilon_\nu$. In an exception to our rules, the trace is denoted metric (not the trace) and is used to sign the tensor $(- + +)$ and specify the components diagonal matrix saying, for example, that the components of the tensor are $\gamma_{\mu\nu} = \text{diag}(-1, 1, 1)$. Indices are raised and lowered with the components of the metric.


<!-- PAGE 581 -->

\(^9\)If, as in Chapter 30, we do write points on the world line in terms of a set of displacement vectors \(\boldsymbol{X} = X^\mu e_\mu\) then we could write the tangent as

\[\begin{array}{l} \boldsymbol {u} = \frac {\mathrm{d} \boldsymbol {X} (\tau)}{\mathrm{d} \tau} \\ = \frac {\mathrm{d} x ^ {\mu}}{\mathrm{d} \tau} \frac {\partial \boldsymbol {X} (\tau)}{\partial x ^ {\mu}}, \end{array}\]

(B.6)

so that the components are \( u^{\mu} = \frac{\partial x^{\mu}}{\partial\tau} \) and the basis vectors on the curve are \( e_{\mu} = \frac{\partial X(\tau)}{\partial x^{\mu}} \). However, the displacement vector does not transform according to the tensor transformation law, so is not useful for general relativity. The modern way of looking at vectors (Chapter 31) is not to invoke the displacement vectors and instead specify the tangent field as

\[\boldsymbol {u} (x) = \frac {\mathrm{d} x ^ {\mu}}{\mathrm{d} \tau} \frac {\partial}{\partial x ^ {\mu}},\]

(B.7)

so that the basis vectors are written as \(\boldsymbol{e}_{\mu} = \frac{\partial}{\partial x^{\mu}}\).

10 The logic behind these definitions is that one has a vector written in coordinate notation, a coordinate of this vector is in the notation of its coordinates. The notation of the notation is the notation of the notation. The notation is used in different ways. It is used in different ways. It is used in different ways.

Tensor fields are functions of position. We write a vector field \(\pmb{v}(x)\) meaning that at a point \(x\) we output a vector \(\pmb{v}\). The point here could be an abstract point in a manifold \(\mathcal{P}\) or the coordinates of this point \(x^{\mu}(\mathcal{P})\). This is intended to prevent any confusion with the slots carried by the tensor (e.g. the single slot of a vector field that takes a 1-form).

Position vectors, interpreted as pointing between points in spacetime, are not very useful in curved spacetime. Instead, we usually specify a general point in spacetime \(\mathcal{P}\) or its coordinate \(x^\mu(\mathcal{P})\), which are not treated as the components of a vector.\(^9\) The most important vector field in relativity is the velocity, which provides the tangents to a world line \(x^\mu(\tau)\), which is a curve parametrized by an affine parameter such as the proper time \(\tau\). The velocity field is given by \(\boldsymbol{u}(x) = \left( \frac{\mathrm{d}x^\mu(\tau)}{\mathrm{d}\tau} \right) \boldsymbol{e}_\mu\), with the property \(\boldsymbol{u} \cdot \boldsymbol{u} = -1\).

In the orthonormal frame, we write components with a hat. So a vector is written as \(\boldsymbol{A} = A^{\hat{\alpha}} e_{\hat{\alpha}}\). Indices in an orthonormal frame are raised and lowered with the Minkowski metric with components \(\eta_{\mu\nu} = \mathrm{diag}(-1,1,1,1)\). To translate between the orthonormal frame and a coordinate frame, we use the components of a vielbein, written using brackets in expressions such as

\[\begin{array}{l l} A ^ {\hat {\alpha}} = (\boldsymbol {e} _ {\mu}) ^ {\hat {\alpha}} A ^ {\mu}, & A ^ {\mu} = (\boldsymbol {e} _ {\hat {\alpha}}) ^ {\mu} A ^ {\hat {\alpha}}, \\ Z _ {\mu} = (\boldsymbol {e} _ {\mu}) ^ {\hat {\alpha}} Z _ {\hat {\alpha}}, & Z _ {\hat {\alpha}} = (\boldsymbol {e} _ {\hat {\alpha}}) ^ {\mu} Z _ {\mu}. \end{array}\]

(B.8)

For a diagonal metric, with non-zero components \( g_{\mu \mu} \), we have the useful square-root rule \( (\pmb{e}_{\mu})^{\hat{\mu}} = \sqrt{|g_{\mu\mu}|} \), where no summation is implied.

## B.3 Covariant derivatives

The most useful derivative in relativity is the covariant derivative, which is written in frame-independent form as \(\nabla_{\pmb{u}}\), which is equivalent to \(\nabla_{\pmb{u}} \cdot \pmb{u} \cdot \nabla_{\pmb{e}_{\mu}}\), where \(\pmb{u}\) is a vector. This is a directional derivative, taken along the direction of the vector \(\pmb{u}\). When the direction is given in terms of a basis vector we write \(\nabla_{\pmb{e}_{\mu}} = \nabla_{\mu}\). Confusingly, this is not a component expression: the \(\mu\) subscript is short for \(\pmb{e}_{\mu}\), where \(\mu\) labels the direction along which the derivative is taken. In terms of components and a basis, the covariant derivative can be written as

\[\boldsymbol {\nabla} _ {\mu} \boldsymbol {v} = (\boldsymbol {\nabla} _ {\mu} \boldsymbol {v}) ^ {\alpha} \boldsymbol {e} _ {\alpha} = v _ {; \mu} ^ {\alpha} \boldsymbol {e} _ {\alpha},\]

(B.9)

where the final expression uses semicolon notation. The latter is a component notation defined as

\[v^{\alpha}{}_{;\mu} = \frac{\partial v^{\alpha}}{\partial x^{\mu}} + \Gamma^{\alpha}{}_{\mu\nu} v^{\nu}.\]

(B.10)

We also use a further notation for the covariant derivative made along a curve \( x^{\mu}(\tau) \) with tangent \( \pmb{u}(x) \), which we write as \( \mathrm{D}\pmb{v} / \mathrm{d}\tau = \nabla_{\pmb{u}}\pmb{v} \) and

\[\left(\frac {\mathrm{D} \boldsymbol {v}}{\mathrm{d} \tau}\right) ^ {\alpha} = u ^ {\mu} \left(\frac {\partial v ^ {\alpha}}{\partial x ^ {\mu}} + \Gamma_ {\mu \nu} ^ {\alpha} v ^ {\nu}\right) = u ^ {\mu} v _ {; \mu} ^ {\alpha},\]

(B.11)

where the velocity \(\pmb{u}\) is tangent to the curve parametrized by \(\tau\).\(^{10}\)
