== About Me ==

=== Name and Contact Info ===

Name: Gaurav Dhingra

University: [http://www.iitr.ac.in Indian Institute of Technology, Roorkee]

Major: Applied Mathematics

email: axyd0000@gmail.com

IRC Handle: gxyd at freenode.net

github username: [https://github.com/gxyd gxyd]

Time Zone: IST (UTC +5:30)

=== Personal Background ===

Hello, I am Gaurav Dhingra a third year undergraduate student at IIT Roorkee, India. I am pursuing a degree in Applied Mathematics. I work on Elementary OS Freya 0.3 (based on Ubuntu 14.04 LTS) with vim as my primary text editor. I do my work with vim since it allows me work quickly with the code when added with vim-extensions using Vundle. I have programming for 2 years now, i am proficient in Python, C++. I started using Python in parallel with contributing to SymPy. Python's list comprehension is a cool feature missing in other programming language. I contributed to [Pi-Producing Program](https://github.com/fredrik-johansson/314) which uses SymPy to generated "PI" in different ways. I like Python since as a math major Python allows me to convert mathematical ideas into code without much programming langauge barriers.

My favourite feature of SymPy is its printing, and also i don't need to write LaTex manually to convert mathematical expressions to corresponding LaTex expressions.

```
>>> print(latex(Integral(x**2/(1 + x**4), (x, 0, oo))))
\int_{0}^{\infty} \frac{x^2}{1 + x^4} dx$$
```

I know Mercurial and Git, after contributing to SymPy for almost 1 year, i am now very much familiar with git.


=== Contributions to SymPy ===

I first started contributing to SymPy in January 2015 on issue [https://github.com/sympy/sympy/issues/8746 #8746] but stalled since of the lack of motivation and confidence.

Then i started contributing to SymPy again in June 2015 and here is list of all of my Contributions in chronological order:

* ('''Merged''') <code>M.row_del(index) and M.col_del(index) now raise IndexError for out of bound Index</code> [https://github.com/sympy/sympy/pull/9468 #9468]

* ('''Unmerged''') <code>M.row_insert() and M.col_insert() now act in-place for all indices</code> [https://github.com/sympy/sympy/pull/9477 #9477]

* ('''Merged''') <code>y*(x*M) != x*(y*M) for non-commutative symbols x and y</code> [https://github.com/sympy/sympy/pull/9520 #9520]

* ('''Unmerged''') <code>transpose(MatMul(<Symbol>, Matrix)) now works properly</code> [https://github.com/sympy/sympy/pull/9507 #9507]

* ('''Merged''') <code>Mod(zoo, 0) now returns nan and fixed one typo</code> [https://github.com/sympy/sympy/pull/9528 #9528]

* ('''Merged''') <code>splitting simplify.py</code> [https://github.com/sympy/sympy/pull/9553 #9553]

* ('''Merged''') <code>solveset(Abs(x) + 1, x) now returns EmptySet() typo fixed</code> [https://github.com/sympy/sympy/pull/9570 #9570]

* ('''Merged''') <code>redudant declaration removed fixes issue #9573</code> [https://github.com/sympy/sympy/pull/9574 #9574]

* ('''Unmerged''') <code>Union of set containing UniversalSet with non-intersecting Interval</code> [https://github.com/sympy/sympy/pull/9578 #9578]

* ('''Closed''') <code>Complement of UniversalSet with Union of Sets works</code> [https://github.com/sympy/sympy/pull/9579 #9579]

* ('''Merged''') <code>Limit(x, x, a).free_symbols now returns set([a])</code> [https://github.com/sympy/sympy/pull/9581 #9581]

* ('''Merged''') <code>invert_real for sin and cos now operates correctly</code> [https://github.com/sympy/sympy/pull/9591 #9591]

* ('''Unmerged''') <code>invert_complex added for trigonometric func.</code> [https://github.com/sympy/sympy/pull/9604 #9604]

* ('''Merged''') <code>Interval - FiniteSet(x) is now returned unevaluated</code> [https://github.com/sympy/sympy/pull/9682 #9682]

* ('''Closed''') <code>Intersection(Interval, FiniteSet(m, n), FiniteSet(n)) now works correct</code> [https://github.com/sympy/sympy/pull/9683 #9683]

* ('''Merged''') <code>solveset_real(Eq(x, 1), x) fixed</code> [https://github.com/sympy/sympy/pull/9688 #9688]

* ('''Merged''') <code>combsimp for work on factorials</code> [https://github.com/sympy/sympy/pull/9711 #9711]

* ('''Merged''') <code>Range Function for rational functions</code> [https://github.com/sympy/sympy/pull/9719 #9719]

* ('''Merged''') <code>imageset for Piecewise under Interval added</code> [https://github.com/sympy/sympy/pull/9763 #9763]

* ('''Closed''') <code>solveset_real(abs(f1/f2), x) for f1,f2 polynomials in x</code> [https://github.com/sympy/sympy/pull/9772 #9772]

* ('''Merged''') <code>not_empty_in added to codomain.py</code> [https://github.com/sympy/sympy/pull/9779 #9779]

* ('''Merged''') <code>soleveset title_doc changed</code> [https://github.com/sympy/sympy/pull/9781 #9781]

* ('''Closed''') <code>ImageSet(Lambda(n, nan), any_set) now returns EmptySet</code> [https://github.com/sympy/sympy/pull/9734 #9734]

* ('''Merged''') <code>reference to sphinx docs for normalize_theta_set</code> [https://github.com/sympy/sympy/pull/9735 #9735]

* ('''Merged''') <code>solveset(1/exp(x), x) returns S.EmptySet</code> [https://github.com/sympy/sympy/pull/9736 #9735]

* ('''Closed''') <code>singularities((x**2 - 1)/(x**3 - 1), x) returns (1,)</code> [https://github.com/sympy/sympy/pull/9741 #9741]

* ('''Closed''') <code>solveset_complex(sinh(x), x) returns ImageSet(Lambda(n, n*I*pi), Integers)</code> [https://github.com/sympy/sympy/pull/9750 #9750]

* ('''Merged''') <code>soleveset title_doc changed</code> [https://github.com/sympy/sympy/pull/9781 #9781]

* ('''Closed''') <code>[WIP] matrix.rank() with unkown .is_zero raise NotImplementedError</code> [https://github.com/sympy/sympy/pull/9793 #9793]

* ('''Merged''') <code>solveset_real(x**3+1, x) returns FiniteSet(-1)</code> [https://github.com/sympy/sympy/pull/9804 #9804]

* ('''Merged''') <code>Complements of FiniteSet with Symbols returned unevaluated</code> [https://github.com/sympy/sympy/pull/9814 #9814]

* ('''Merged''') <code>test for solveset(Piecewise(((x - 2)**2, x >= 0), (0, True)), x, S.Reals)</code> [https://github.com/sympy/sympy/pull/9851 #9851]

* ('''Unmerged''') <code>[WIP] Implementation of arbitrarily indexed Unions and Intersecions</code> [https://github.com/sympy/sympy/pull/9853 #9853]

* ('''Merged''') <code>solveset(Abs(sin(x)) + 1, x, S.Reals) returns EmptySet</code> [https://github.com/sympy/sympy/pull/9857 #9857]

* ('''Merged''') <code>ConditionSet API changed</code> [https://github.com/sympy/sympy/pull/9864 #9864]

* ('''Merged''') `symbols -> Dummy_symbols in ComplexPlane` [https://github.com/sympy/sympy/pull/9867 #9867]

* ('''Merged''') <code>ComplexPlane->ComplexRegion name changed</code> [https://github.com/sympy/sympy/pull/9873 #9873]

* ('''Closed''') <code>Parenthesize printing of Unions having Complement</code> [https://github.com/sympy/sympy/pull/9878 #9878]

* ('''Closed''') <code>[WIP] fuzzy_set implementation</code> [https://github.com/sympy/sympy/pull/9897 #9897]

* ('''Merged''') <code>is_convergent method implementation for Sum</code> [https://github.com/sympy/sympy/pull/9906 #9906]

* ('''Closed''') <code>real_bound added to Function class</code> [https://github.com/sympy/sympy/pull/9911 #9911]

* ('''Merged''') `solveset(2*x + 1/(x - 10)**2, x, S.Reals) works` [https://github.com/sympy/sympy/pull/9930 #9930]

* ('''Merged''') `Docstring Python escaping backslash in latex strings added` [https://github.com/sympy/sympy/pull/9938 #9938]

* ('''Merged''') <code>is_increasing(), is_decreasing() signature changed</code> [https://github.com/sympy/sympy/pull/9951 #9951]

* ('''Merged''') <code>Union(Interval(-oo, oo), FiniteSet(1)) returns Interval(-oo, oo)</code> [https://github.com/sympy/sympy/pull/9958 #9958]

* ('''Closed''') <code>solve_univariate_inequality(x**2>=0, x) returns (-oo, oo)</code> [https://github.com/sympy/sympy/pull/9960 #9960]

* ('''Merged''') <code>is_convergent() for Product</code> [https://github.com/sympy/sympy/pull/9982 #9982]

* ('''Merged''') <code>Probability for empty set returns S.Zero</code> [https://github.com/sympy/sympy/pull/10004 #10004]

* ('''Merged''') <code>oo**e for non-real complex e handling</code> [https://github.com/sympy/sympy/pull/10029 #10029]

* ('''Merged''') <code>docs changes in rv.py</code> [https://github.com/sympy/sympy/pull/10039 #10039]

* ('''Merged''') <code>Implementation of Limits (different from Limit) in SymPy</code> [https://github.com/sympy/sympy/pull/10051 #10051]

* ('''Merged''') <code>P(X < oo) and P(X > oo) for True, False probability</code> [https://github.com/sympy/sympy/pull/10053 #10053]

* ('''Merged''') <code>Intersection of sets containing common symbols handled</code> [https://github.com/sympy/sympy/pull/10079 #10079]

* ('''Merged''') <code>X.pdf(x) for invalid x in DieDistribution raises ValueError</code> [https://github.com/sympy/sympy/pull/10083 #10083]

* ('''Merged''') <code>imageset of first interval of singularities included</code> [https://github.com/sympy/sympy/pull/10115 #10115]

* ('''Merged''') <code>pretty printing of Cycle works</code> [https://github.com/sympy/sympy/pull/10183 #10183]

* ('''Merged''') <code>docs and code fixes for Combinatorics module</code> [https://github.com/sympy/sympy/pull/10229 #10229]

* ('''Merged''') <code>.is_group for PermutationGroup now returns True</code> [https://github.com/sympy/sympy/pull/10230 #10230]

* ('''Merged''') <code>latex printing of Cycle, Permutation</code> [https://github.com/sympy/sympy/pull/10261 #10261]

* ('''Closed''') <code>[WIP] FiniteGroup in SymPy</code> [https://github.com/sympy/sympy/pull/10263 #10263]

* ('''Unmerged''') <code>[WIP] FreeGroup implementation in SymPy</code> [https://github.com/sympy/sympy/pull/10350 #10350]

* ('''Unmerged''') <code>[WIP] SymmetricGroup is now a class not function</code> [https://github.com/sympy/sympy/pull/10350 #10363]

* ('''Merged''') <code>Simplification of an expression with exponent containing assumption symbol</code> [https://github.com/sympy/sympy/pull/10378 #10378]

* ('''Merged''') <code> normalizing an open Interval now works</code> [https://github.com/sympy/sympy/pull/10421 #10421]

* ('''Merged''') <code>ComplexRegion satisfies the Key Invariant property</code> [https://github.com/sympy/sympy/pull/10470 #10470]

* ('''Closed''') <code>zeta(x) for (Re(x) - 1) nonzero is Finite</code> [https://github.com/sympy/sympy/pull/10479 #10479]

* ('''Unmerged''') <code>[WIP] singularities functions returns exp, log singularities</code> [https://github.com/sympy/sympy/pull/10495 #10495]

== My Motivation ==

In the previous semester i had a basic course on Abstract Algebra, in which we were taught beginning with generalized groups and then introduced to Permutation Groups from Topics in Algebra by I. N. Herstien. I somehow came across FreeGroups and started reading about it and i could relate it to some of the topics in Finite Automata. Looking at the FreeGroups led me to FpGroups. I looked at the GAP software, which is open source and written in C, but i didn't like it since of it is not as fast as it can be (may be since it was written a while back in 1990's, when memory was an expensive resource). I realised the computations in even the "small" (i.e small order) FpGroup is difficult to do manually. Also i have been using SymPy for almost 1 year now, so i think adding its functionality to it would be good to SymPy and Python world in general.
On the way i came across Magma software, i enjoyed reading its documentation (i haven't used it). Alas! it's a proprietary software.

=== Notes ===

I have no major plans for summer and i will contribute full time for 40 - 50 hours a week. My college restart in mid July but I will still be able to contribute full time since there will be no exams or tests.

== The Project ==

=== The Problem and Motivations ===

It would be awesome to have a Group Theory module. Presently only Combinatorics module has been implemented in Sympy, which is fairly well developed(though some changes can still be made). I also looked at the [[GAP software|http://gap-system.org/]] for some inspiration. They have the most powerful group theory software. My intention is to create a module for computation with Finite and Finitely Presented Groups.

Though all Finite Groups are isomporphic to the permutation groups, but the there are also other presentations of groups which we can make use of to represent infinite groups. Most computational questions about finitely presented groups are semi-decidable.


=== Implementation Details ===

The project can be divided into 3 parts:

1. Implementation of classes like Group, GroupElm, Identity, FreeGroup, FreeGroupElm, FpGroup, FpGroupElm, Monoid, Semigroup and classes for elements of these groups.

2. Implementation of algorithms: Todd Coxeter for Coset Enumeration, Reducing words of FreeGroups.

3. Rewriting Systems and Knuth Bendix Completion procedure for strings, Reidemeister-Schreier algorithm.

"Bottom up" or "parallel" approach will be used for the implementation of classes of different groups. Like the implementation of `FreeGroup` and `Group` classs would not effect other.

We will approach the implementation of group elements in a "bottom up" manner instead of trying to find a common API to begin with. Elements of different types of groups may require quite different methods. Elements of permutation groups are permutations with their own methods. Elements of free groups (perhaps of class FreeGroupElm) are best described as "words" (tuples) in an alphabet consisting of the generators and their inverses (and possibly other integer powers). Elements of matrix groups again have their own multiplication and inversion. There will be a common abstract class <code>GroupElm</code> but its contents would remain rather meagre.

For the first part:

1. The construction of fp-groups in terms of generators and relations.

FreeGroup: Class `FreeGroup` will be used to have create a Free Group. The input API of the FreeGroup will be only either a positive integer or `infinity`. Since the FreeGroup can also have infinite order. Though <code>GAP</code> also uses string based API's like `FreeGroup( "a", "b" )` though that should not be used in SymPy since, it's better to create a GroupSymbol object, than to use strings. Otherwise there will always have annoying indirection, since we can't actually multiply strings together. For the output:

```
>>> f = FreeGroup( 4 )
>>> f
<free group on the generators [ f0, f1, f2, f3 ]>
```

There will also be a `FreeGroupElm` class that will represent elements internally using the data structure as `[ ( generator[0] , exp_0 ), ( generator[1] , exp_1 ) .... , ( generator[n-1] , exp_{n-1} ) ]` will be internal representation of a `word` generated by a `FreeGroup` (this will be called the "letter represenation of assosciative words"). Not all the mathematically equal elements are printed in the same way.

One of the key aspects of our implementation will that since GAP was written at a time when memory was an expensive resource, so some good improvements are possible. Some work regarding the implementation of `FreeGroup` and `FreeGroupElm` classes is already done by us(@jksuom helped out) here https://github.com/sympy/sympy/pull/10350 . Though one change is necessary in that PR: The connection between FreeGroup and FreeGroupElm could also be different. The situation is similar to that in `sympy.polys.rings`. The class `PolyRing` has the attribute `dtype` that points to the corresponding `PolyElement` and also methods for constructing such elements. There is no `__new__` in `PolyElement`. The trick is in the use of `type(...)` for defining `dtype`. `Equality` of `FreeGroups`: a definition saying that two free groups are equal if they have the same generator set. But then, of course, we have to decide what we mean by a set of generators. For example, would any finite set of objects be acceptable. To see for this, let's see this example from GAP:


```
gap> f := FreeGroup(2);;
gap> g := FreeGroup(2);;
gap> h := Group(f.1, g.1);
Error
```

Even this seems reasonable the new group `h` was made to contain generator of `f` and `g` which can't be operated on each other. So the question seems answered.

2. The construction of particular types of quotient groups: abelian quotient, p-quotient, nilpotent quotient and soluble quotient.


Q1. Why do you want this behavior to work this way? The whole idea behind Basic.__eq__ is that <code>==</code> works as structural (not mathematical) equality, which tends to be the most useful thing when dealing with symbolic objects.

=== Free Group ===

=== Words of Free Groups ===

Comparing elements of an FpGroup may run into problems: There exist finitely presented groups for which no algorithm exists (it is known that no such algorithm can exist). Comparison of Elements of Finitely Presented Groups: Two elements of FpGroup are equal if they are equal in the group. Because of the fundamental problems (in algorithm) such a test may take very long and cannot be guaranteed to finish.

Though mathematically `Free Group` is just a type of Finitely Presented Groups i.e Free Group is a Finitely Presented Group with no relators, i.e `R = ∅` .
But from implementation point of view `Finitely Presnted Groups` API will look like `g = FpGroup( f, r )` here `f` denotes a `FreeGroup` like `f = FreeGroup( 4 )` and `r` being a set of relators used for making the Finitely Presnted Group `g`.

```
>>> f = FreeGroup(2)
>>> g = f / set([f[0]**2, f[1]**3, (f[0]*f[1])**2)
>>> g
<fp Group on generators >
>>> f.is_FpGroup   # even the FreeGroup is a Finitely Presnted Group
True
```

The Group Class: This will be a central class for all groups from which all the objects like mathematical groups, cosets will be derived from.
```
>>> f = FreeGroup( 2 )
>>> f.is_Group
True
>>> h = LeftCoset(Permutation(1,2), PermutationGroup((1,3,2),(1,4))
>>> h.is_group
False
```

=== Reduced Words ===

Equality checking of any elements of FpGroup? How to do this?

Normal form ??

Algorithms that are used in this regard include:
If the FpGroup is known to be of finite order then use the faithful permutation representation by a bounded Todd-Coxeter. If this fails, a Knuth-Bendix[3] is attempted and the words are compared via their normal form. <------ what is normal form here?

==== Notation used for checking the equality ====

It can be sort of a debate if we want to use `==` for checking `structural equality` or `mathematical equality`
my opinion: We should go with `==` refering to `mathematical equality` since checking the structural equality if not much of a use
in the case of `Groups`. Since defining `mathematical equality` is to be done anyway since that is a fundamental operation in Group Theory
Now if we don not define the `mathematical equality` using `==` then other methods like `.equals` will have to be used that don not seem
to be good from the user point of view.

Consider this:
```
>>> f = FreeGroup( 2 )
>>> g = FpGroup( f, [ f.1**2, f.2**4, (f.1*f.2)**6] )
>>> g.1**2*g.2**4 == g.1**04---- 1
True

>>> (g.1**2*g.2**4).equals(g.1**0)        ---- 2
True
```
API 1 seems way more intuitive that API 2

Now for equality of `FpGroup`s since the `Groups` are abstract objects even if they are constructed from same `FreeGroup` and `relators`
they should be different the same is true for `FreeGroup`

Example
-------

```

>>> f:=FreeGroup(2);
>>> g1:=f/[f[0]**2, f[1]**3, (f[0]*f[1])**5];
>>> g2:=f/[f[0]**2, f[1]**3, (f[0]*f[1])**5];
>>> g1 == g2;
False

```


Here though `g1` and `g2` have the same `FreeGroup` and `relators` from which they are constructed the groups `g1` and `g2` are different.


== Methods and functions ==


* Centralizer


* Center


* Assosciative words


These words are used to represent elements of `FreeGroup`, it will be a sequence of elements of A = X U X^-1 (union of generator set and inverse). These words can be multiplied (operated) together.

Examples
--------

```
>>> f = FreeGroup(2)
>>> f[0]*f[1]**2*f[1]**-1
f[0]*f[1]
```

There will be no relation between words of different family.

```
>>> g = FreeGroup(2)
>>> g[0] == f[0]
False
```

There are some things which work slow (unknown reason). I believe that better implementations are possible in Python. For example

```
gap> f:=FreeGroup(2)
gap> f.1^1000;
f1^1000      # this takes about 4 seconds to complete
```


These type of improvements are possible in Python.


=== Todd Coxeter Algorithm ===

(Detailed treatment of both theoretical and practical aspects of coset enumeration is there in Sim94)

Even the simplest versions of coset enumeration seem rather complicated. Basic questions like "is G finite?" or "is G trivial?" can be semi-decidably answered by this algorithm i.e the algorithm terminates only when we know that group `G` is actually having `Finite index` under the subgroup `H`. Though the algorithm may also take large amount time since of relatively "large" group.

==== CosetTable ====

Input API: CosetTable( G, H, limit=4096000 ) where <code>G</code> is a group and <code>H</code> a subgroup of G. Can be used with an alias `as_permutation_group`, having an optional argument `limit`. Limit – integer (default: 4096000). The maximal number of cosets before the computation is aborted.

This method will return the coset table of the finitely presented group G on the cosets of the subgroup H. Basically a coset table is the permutation representation of the finitely presented group on the cosets of a subgroup.


== Knuth Bendix ==

Return the rewriting system corresponding to the finitely presented group. This rewriting system can be used to reduce words with respect to the relations.

== Testing ==

The GAP software provides powerful tools for analyzing groups, so it won't be very hard to verify the correctness of the code with some fairly sophisticated examples. Also documentation of Magma can be helpful in seeing the functionality.


=== Proposed Timeline ===

Community Bonding Period (22 April - 22 May). My vacations will start from 9th May and i can start coding right away.

===== Week 1, 2 [May 23rd - June 6th] =====

* First complete the [[Pull Request on FreeGroup|https://github.com/sympy/sympy/pull/10350]], by taking into consideration some of the discussions in the private channel https://gitter.im/gxyd/group_theory_implementation . It includes things like changing the connection between `FreeGroup` and `FreeGroupElm` classes by something similar to the relation between `Poly` and `PolyElement` in `sympy.polys.rings`.

* Implement Magma
* Implement Semigroup


===== Week 3, 4, 5, 6, 7 [June 6th - July 11th] =====

The implementation of Todd-Coxeter would be a substantial task and a good basis for other operations. Probably that could be a large part of a GSoC job.

Testing

===== Week 8, 9, 10 [July 11th - August 1st] =====

===== Week 11, 12 [August 1st - August 15th] =====

===== Week 13 [August 15th - August 23rd] =====



== How do i fit in ==

I have been working with SymPy for quite sometime now (almost a year now). I'm very much familiar with the things that require my attention and to what extent in SymPy. I feel i have the mathematical background for the project, since i have already taken a basic course in Abstract Algebra (we were taught using Herstien). Also after that i started reading the `Rotman JJ` book (which is a little more advanced). More positive point being i already have spent quite sometime trying to implement the some of the OOP classes for FpGroup in SymPy though they have not been merged since i could not get enough time during my ongoing semester and i want to take GSoC as an opportunity to get all that work done in the coming summers.

Though there may be some loose ends, it may be hard to explain the ideas without getting too deeply involved in the implementation. since getting very strictly to the point implementation of complicated algorithms like Todd Coxeter Algorithm is not easy. Though these gaps can be filled in since i can use the community boding period to look deeply into the implementation of the algorithm.


=== Work on Semigroups and Monoids ===




== Relevant Issues/ Discussions and References ==

1. [[Hulpke Notes|http://www.math.colostate.edu/~hulpke/talks/tala.pdf]]

2. [[Wiki article|https://en.wikipedia.org/wiki/Presentation_of_a_group]]

3. [[Knuth Bendix Algorithm|http://homepage.cs.uiowa.edu/~astump/papers/thesis-wehrman.pdf]]

4. [[2012 Google Groups Alexandar Makelov Proposal Discussion|https://groups.google.com/forum/#!topic/sympy/mZ8K013YWZQ]]

5. [[why this? -- Since the project initially stated that he would implement Finite and Finitely Presented Groups, though later diverged towards only Permutation Groups and it's algorithms|https://github.com/sympy/sympy/wiki/GSoC-2012-Application-Aleksandar-Makelov:-Group-theory]]

6. [[GAP FGA Manual|http://www.gap-system.org/Manuals/pkg/fga/doc/manual.pdf]]

7. [[Magma Handbook|http://magma.maths.usyd.edu.au/magma/handbook/text]]

8. [[SageMath Documentation|http://doc.sagemath.org/]]
