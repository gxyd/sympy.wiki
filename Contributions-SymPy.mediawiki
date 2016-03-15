== About Me ==

=== Name and Contact Info ===

Name: Gaurav Dhingra

University: [http://www.iitr.ac.in Indian Institute of Technology, Roorkee]

Major: Applied Mathematics

email: axyd0000@gmail.com

IRC Handle: gxyd at freenode.net

github username: [https://github.com/gxyd gxyd]

=== Personal Background ===

Hello, I am Gaurav Dhingra a third year undergraduate student at IIT Roorkee, India. I am pursuing a degree in Applied Mathematics. I work on Elementary OS Freya 0.3 (based on Ubuntu 14.04 LTS) with vim as my primary text editor. I do my work with vim since it allows me work quickly with the code. I am proficient in Python, C++. I love Python since i am a math major and Python allows me to convert mathematical ideas into code without much langauge barriers.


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

In the previous semester i had a basic course on Abstract Algebra, in which we were taught beginning with generalized groups and then introduced to Permutation Groups from Topics in Algebra by I. N. Herstien. I somehow came across FreeGroups and started reading about it and i could relate it to some of the topics in Automata Theory. Looking at the FreeGroups led me to FpGroups. I looked at the GAP software (which is open source) but i didn't like it since it is not as fast as it can be (may be since it was written a while back in 1990's, when memory was less available). I realised the computations in even the "small" (i.e small order) FpGroup is difficult to do manually. Also i have been using SymPy for almost 1 year now, so i think adding its functionality to it would be good to SymPy and Python world in general.
On the way i came across Magma software, i enjoyed its documentation (i haven't used it). Alas! it's proprietary software.