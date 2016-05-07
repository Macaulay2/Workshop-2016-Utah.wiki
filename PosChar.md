A few suggested algorithms we might wish to try and implement:
* [**The support of local cohomology modules**](http://arxiv.org/pdf/1509.01519v1.pdf)
* [**An algorithm for producing F-pure ideals**](http://arxiv.org/abs/1307.6717)
* [**Annihilators of Artinian modules compatible with a Frobenius map**](http://arxiv.org/abs/1301.1468)
* [**Glassbrenner's Criterion for F-regularity**](http://www.ams.org/journals/proc/1996-124-02/S0002-9939-96-03030-4/S0002-9939-96-03030-4.pdf): If there exists an $t$ such that $S_t$ is regular, then $S$ is strongly $F$-regular if and only if $t(I^[p^e] : I)\not\subset m^[p^e]$ for some $e$. We would need to find some way to know which $t$ to pick and how far in $e$ we need to search.
* **Frobenius Powers:** Given $(R, I, t)$ we can get an ideal $\tau(R, I^t)$ generalizing the test ideal. There is another variant called the Frobenius power, given an ideal $I\subset R$ then $I^[p^e]=\langle f^{p^e} : f\in I\rangle$. In fact we can simply take the $p^e$th power for any generating set of $I$. We can then extend this definition to all real numbers. The steps to define such a thing are roughly:
1. Define $I^[n]$ for $n\in \mathbb{Z}$ by taking $n$ and writing it in base $p^e$ i.e. $k=k_0+k_1p+\cdots+k_ep^e$ and then setting $I^[n]=I^{k_0}(I^{k_1})^[p]\cdots(I^{k_e})^[p^e]$. (This was implemented in Boise15.)
2. Define for $I^{\left[\frac{k}{p^e}\right])$.
3. Define for any real number $\lambda\in \mathbb{R}_{>0}$ by approximating $\lambda$ by rational numbers of the form $k/p^e$ for $e\gg0$. (We will only actually do $\mathbb{Q}_{>0}$.)
There are probably special cases when we can modify existing code -- i.e. monomial ideals -- where we can make things more efficient.
* Speed up computing $I^[1/p^e]$ and $I^[n]$ when $I$ is a monomial ideal.