<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  }
};
</script> 
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>


<style>
details.literature {
  margin: 0 0 1.25rem 0;
}
</style>


# 2026 秋季, 泛函分析


- 课程时间地点：周一13:30-15:05 周三15:20-16:55 四教4304


- 助教: 李家琪

- Office hour: 鉴于固定的office hour时间段通常没有同学来，因此本课程不设置固定的office hour。欢迎单独约时间。
  
- 办公室: 清华大学求真书院 厚德斋 G044
  
- 给分方式: 40%作业 + 60%期末
  
- 作业格式: 中文和英文皆可。每次作业请把所有解答合并为一个**单独的pdf文件**之后上传到网络学堂-课程作业。为了便于助教批改作业，请不要上传多个文件，请字迹尽量清晰，我们鼓励用LaTeX写作业。网络上很容易找到把多个pdf文件合并为单个文件的网页，例如[这个](https://www.ilovepdf.com/merge_pdf)。



- 本课程假设大家了解基本的点集拓扑和测度论结论，这些结论会在课程讲义（见下）的第一章中回顾。这些结论的证明可以在常见的教材中（例如Munkres的拓扑书，Folland或者Rudin的实分析书中）找到。本课程讲义主要引用
[Qiuzhen Lectures on Analysis](https://binguimath.github.io/Pages/2023_Analysis.html)


- 可以通过讨论、网上查资料、AI等方式来帮助自己理解课程与作业内容。但作业请大家用自己的理解来独立完成写作。严禁抄袭和照搬他人的作业或者AI的解答。若有查出照搬现成解答或AI解答的作业，当次作业算作0分。




## 课程讲义


- [Qiuzhen Lectures on Functional Analysis](https://binguimath.github.io/Pages/2025_FA.html)

<!--注意：以下Schedule中提到的定义与定理编号皆参照2026.06.09版的讲义。之后的讲义版本可能有编号变动。  -->


<details class="literature" markdown="1">
<summary><strong>参考教材</strong></summary>

- Reed, Simon. Methods of Modern Mathematical Physics, I.

- Simon. Operator Theory, a Comprehensive Course in Analysis IV.

- Van Neerven. Functional Analysis.

- Lax. Functional Analysis.

</details>



## 历史文献（GPT英译）
<details class="literature" markdown="1">
<summary><strong>展开/折叠</strong></summary>

- 1894 Stieltjes. Recherches sur les fractions continues. (Researches on Continued Fractions.) [tex](https://binguimath.github.io/Pages/Classical/1894%20Stieltjes_Researches%20on%20Continued%20Fractions_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1894%20Stieltjes_Researches%20on%20Continued%20Fractions_GPT.pdf)

在这篇文章中，Stieltjes 通过引入 Stieltjes 积分来刻画连分数的积分表示。Stieltjes 积分（及其现代形式：关于有限 Borel 测度的积分）是描述谱分解和连续谱的关键语言。Stieltjes 的这篇文章展示了这个关键语言是如何出现的。对应讲义章节：4 


- 1906 Hilbert. Grundzüge einer allgemeinen Theorie der linearen Integralgleichungen, Vierte Mitteilung. (Fundamentals of a General Theory of Linear Integral Equations, Fourth Communication.) [tex](https://binguimath.github.io/Pages/Classical/1906%20Hilbert_Fundamentals%20of%20a%20General%20Theory%20of%20Linear%20Integral%20Equations%20IV_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1906%20Hilbert_Fundamentals%20of%20a%20General%20Theory%20of%20Linear%20Integral%20Equations%20IV_GPT.pdf)

在这篇文章中，Hilbert 引入了 Hilbert 空间 $l^2$，引入了有界双线性型和全连续双线性型（对应到现在的有界算子和紧算子）。Hilbert 对全连续对称双线性型证明了（离散的）谱分解定理，即现在所说的 Hilbert-Schmidt 定理。Hilbert 对有界对称双线性型证明了一般的谱定理。对应讲义章节：3，4，5，8


- 1913 F.Riesz. Les systèmes d'équations linéaires à une infinité d'inconnues. (Linear Systems of Equations
with Infinitely Many Unknowns.) [tex](https://binguimath.github.io/Pages/Classical/1913%20F.Riesz_Linear%20systems%20of%20equations%20with%20infinitely%20many%20unknowns_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1913%20F.Riesz_Linear%20systems%20of%20equations%20with%20infinitely%20many%20unknowns_GPT.pdf)


在第4和5章中，Riesz 利用函数演算和正线性泛函扩张，对 Hilbert 关于有界对称双线性型的谱定理进行了重新诠释和大大加强。现代教科书中对谱理论的处理更加接近 Riesz 的方法。这篇文章是历史上第一次，线性算子的视角被引入并且被发展成系统的理论，以取代双线性型的视角。对应讲义章节：3，5


- 1927 von Neumann. Mathematische Begründung der Quantenmechanik. (Mathematical Foundation of Quantum Mechanics.) [tex](https://binguimath.github.io/Pages/Classical/1927%20von%20Neumann_Mathematical%20Foundation%20of%20Quantum%20Mechanics_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1927%20von%20Neumann_Mathematical%20Foundation%20of%20Quantum%20Mechanics_GPT.pdf)

这是 von Neumann 尝试系统性地给出量子力学的严格数学理论的首篇文章，也是下面的 1929 年关于无界对称算子谱理论的论文的先声。在这篇文章中，von Neumann 已经展现了他对描述量子力学可观测量的无界对称算子的谱分解应该长什么样的想法。抽象的 Hilbert 空间概念也是在这篇文章里给出的（在此之前，Hilbert 空间指的是 $l^2$）。对应讲义章节：3，6

- 1929 von Neumann. Allgemeine Eigenwerttheorie Hermitescher Funktionaloperatoren. (General Eigenvalue Theory of Hermitian Functional Operators.) [tex](https://binguimath.github.io/Pages/Classical/1929%20von%20Neumann_General%20eigenvalue%20theory%20of%20Hermitian%20functional%20operators_GPT.zip)
[pdf](https://binguimath.github.io/Pages/Classical/1929%20von%20Neumann_General%20eigenvalue%20theory%20of%20Hermitian%20functional%20operators_GPT.pdf)

Von Neumann在这篇文章中建立了无界对称算子的谱理论。对应讲义章节：6

- 1932 von Neumann. Über adjungierte Funktionaloperatoren. (On adjoint functional operators.) 
[tex](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_On%20adjoint%20functional%20operators_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_On%20adjoint%20functional%20operators_GPT.pdf)

Von Neumann 在这篇文章中对（不一定对称的）无界算子引入了闭算子、闭包、可闭、伴随算子等概念及其基本性质。对于闭算子，von Neumann 证明了极分解定理。对应讲义章节：6，7


- 1932 von Neumann. Mathematische Grundlagen der Quantenmechanik. (Mathematical Foundations of Quantum Mechanics.) [tex](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_Mathematical%20Foundations%20of%20Quantum%20Mechanics_GPT.tex)
[pdf](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_Mathematical%20Foundations%20of%20Quantum%20Mechanics_GPT.pdf)
（中译文 [tex](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_量子力学的数学原理_GPT.tex) [pdf](https://binguimath.github.io/Pages/Classical/1932%20von%20Neumann_量子力学的数学原理_GPT.pdf)）

Von Neumann 关于量子力学的数学理解的系统诠释。注意本书和 1927 年的论文不是同一个文献，德语名和英译名都有细微差别。对应讲义章节：3，6

</details>

## Schedule

<!---  课程安排与26年春季的泛函分析课程大致相当。想要提前了解计划进度的同学可查看该课的[课程主页](https://binguimath.github.io/Courses/Course_2026S_FA.html)。  --->

注意：以下Schedule中提到的定义与定理编号皆参照2026.12.30版的讲义。之后的讲义版本可能有编号变动。


1) 9/14 课程的两大主题（谱理论与矩问题），矩问题与刻画对偶空间的关联，（多重）线性映射的有界性、连续性、算子范数，赋范空间的稠密性与其单位闭球的稠密性的关系，有界（多重）线性映射由其在稠密线性子空间上的取值决定

讲义章节：2.2.1，2.3，2.4（Prop. 2.4.5 之前）

2) 9/16 赋范空间的稠密性与其单位闭球的稠密性的关系，一致有界的（多重）线性映射的逐点收敛性由其在稠密子空间上的收敛决定，弱星收敛与逐点收敛的联系，$L^p$ 空间弱星收敛的概念，$l^p$ 的对偶空间刻画以及弱星收敛的等价描述，有界线性泛函被基本函数弱星逼近，从有限逼近到线性扩张的转换

2.2.2，2.2.3，2.4（讲完 Thm. 2.4.6），2.7（2.7.1 节之前的部分），2.8，2.2.4

3) 9/21 对偶空间的完备性，完备性在线性算子视角中自然出现，对偶结构的优点（单位闭球的弱星紧性，实现双线性型与有界算子之间的等价转换），对角线方法推出 l^p空间里的弱星紧性，Stieltjes积分，分布函数在稠密子集上的逐点收敛推出Stieltjes积分的弱星收敛，对角线方法推出分布函数空间的弱*紧性，序列收敛无法决定非第一可数的拓扑，序列收敛的拓扑化的意义（拓扑空间公理可以保证逼近的传递性，即闭包的闭包仍然是闭包），preordered set 和 direct set。

讲义章节：2.4（Thm. 2.4.8 和 Cor. 2.4.9），2.5，1.9.1，2.9.2（主要是定理2.9.6的(a)推(b)），1.2.1（刚讲完定义1.2.2）

注：关于分布函数和Stieltjes积分的讨论，在课上我们仅限于紧区间的情形。一般无界区间情形的严格理论不做要求，有兴趣的读者可参考讲义。

4) 9/23 网的定义与基本例子，网收敛，eventually和frequently，Cauchy网，拓扑空间的Hausdorff性、闭包、连续映射、同胚的网刻画，乘积拓扑的网收敛刻画，子网，网的聚点（cluster point）的三种等价刻画方式（没讲完）

讲义章节：1.2.1，1.2.2，1.4.3（乘积拓扑定义，以及 Thm. 1.4.14），1.2.3（Thm. 1.2.29 的证明里除了(2)推(1)以外已讲完）

5) 9/28 网的聚点（cluster point）的三种等价刻画方式，第一可数空间里序列聚点的刻画方式，紧拓扑空间的网刻画，第二可数与可分的关系，网的上下极限，紧空间内网收敛等价于聚点唯一，弱星拓扑，弱星收敛的Fatou引理，可分赋范空间的对偶空间的单位闭球在弱*拓扑下是第二可数以及可度量的，Banach-Alaoglu定理（可分以及不可分的情况），sesquilinear form的基本性质

讲义章节：1.2.3，1.3.1（从 Prop. 1.3.5 开始的部分课上没细讲，请自行阅读），1.3.2（Prop. 1.3.12 可跳过），2.6（可分情形的讨论用到了 Prop. 1.4.16），3.1.1（讲完 Def. 3.1.4）

6) 9/30 Hermitian form，positive sesquilinear form，内积空间，线性与反线性的等距映射，酉算子与反酉算子，共轭内积空间，sesquilinear form转化为双线性型，sesquilinear form的算子范数被其二次型的算子范数控制，（标准）正交向量，毕达哥拉斯等式与不等式，Bessel不等式，正交分解，投影算子，关于有限维子空间的投影算子表达式，标准正交基，正交直和，投影算子的标准型，子集的正交补，$E^\perp=(\mathrm{Span}E)^\perp=\overline{(\mathrm{Span}E)}^\perp$

讲义章节：3.1.1，3.1.2，3.2，3.3.1-3.3.4，3.3.4（讲到 Thm. 3.3.24 之前），1.2.5（局限于正函数的情形，刻画了 $\sum f$ 的等价描述，讲了 Prop. 1.2.45）

7) 10/12 向量被标准正交基的线性组合逼近，无序和的定义与Cauchy判别法，Parseval等式，Hilbert空间的等价刻画，Hilbert空间关于闭线性子空间存在投影算子，线性子空间的二次正交补等于闭包，Riesz-Frechet定理，有界线性算子与有界sesquilinear form等价，伴随算子，$\Vert TS\Vert\leq\Vert T\Vert\cdot\Vert S\Vert$，条件 $\vert T\vert<\vert z\vert$ 推出 $(z-T)^{-1}$ 存在，有界sesquilinear form的乘法，乘法结合律涉及的极限交换问题，无限矩阵及其算子范数的定义

讲义章节：3.3.4，3.4，1.2.5（就讲了 Def. 1.2.40 和 Rem. 1.2.41），3.5，3.6（就讲了定义 3.6.1）

8) 10/14 有界矩阵与有界sesquilinear form的等价性，有界矩阵的乘法，乘法结合律涉及到的极限交换问题，内积空间的弱收敛，SOT和WOT，SOT收敛与算子乘法的匹配，Stieltjes用连分数研究发散级数并定义出Stieltjes积分的历史，多项式矩问题来源于发散级数，Pade逼近，Hankel矩阵，刻画Hankel矩阵所对应的sesquilinear form

讲义章节：3.6，3.7，4.1，4.4（只提到 Thm. 4.4.1 中的连分数），4.2.3（讲完公式(4.9)）

9) 10/19 矩阵$H'$给出了乘法算子M_x的矩阵表示，Hankel矩阵的sesquilinear form约化到空间内积V，V有限维的情形利用有限矩阵对角化解矩问题，V无限维的情形利用Hermitian operator的有限逼近来给出原矩问题的有有限项解，通过取子列找到原本矩问题的解、以及给出原发散级数的Pade逼近，连分数通过Jacobi矩阵与多项式据联系起来。

讲义章节：4.2.3-4.2.8，4.3.4（只提了Def.4.3.7里J的构造，Thm. 4.3.8的陈述），4.4（只提到 Thm. 4.4.1 中的连分数与J里的a_n,b_n相同）

注：讲义里 Pade approximation 是第 0~2n+1 项和原本系数相同。我们课上出于简化讨论（以及简化 Rem. 4.2.16 的证明）的目的，只讲了第 0~n 项和原本系数相同。这对于理解本章主题已经足够。

10) 10/21 正线性泛函的有界性，稠密子代数上的正线性泛函的唯一扩张，Riesz表示定理的有限逼近证明，Hilbert谱定理，投影算子的代数刻画与几何刻画的等价性，投影算子与闭子空间在偏序关系、正交性、加法和减法方面的等价性，normal positive linear functional，Riesz-Markov表示定理（测度版本与线性扩张版本）

讲义章节：4.5，5.1，5.2，5.3.1，5.3.2（讲完Thm . 5.3.4）

注：我们课上只讲了第二可数LCH空间上的finite Borel测度。如果拿掉第二可数条件，并且不要求测度是有限的，相应的概念是所谓的Radon measure。课程讲义出于完备考虑，很多命题是对于LCH空间上的Radon measure讨论的。大家阅读的时候可以都假设是第二可数LCH空间上的finite Borel测度。

注：讲义出于完备性，允许field $\mathbb F$ 或 $\mathbb K$ 取复数域和实数域。大家阅读讲义的时候可以把 $\mathbb F$ 和 $\mathbb K$ 都当作复数域 $\mathbb C$。


11) 10/26 抽象Hausdorff矩定理，Stone-Weierstrass定理的表述，Riesz谱定理的表述，星代数的酉表示，正酉表示，normal酉表示，universal L^2 topology，有界Borel函数代数里的universal L^2-稠密星子代数

讲义章节：1.5（定理1.5.14不讲），5.3，5.4，5.5.1，5.5.2，5.5.3（刚介绍完定理5.5.13的陈述）

12) 10/28 算子值抽象Hausdorff矩问题，函数的universal L2收敛推出算子的SOT收敛，函数的一致收敛推出算子的算子范数收敛，有界自伴算子的函数演算，Riesz谱定理证明完成，正规算子，酉算子是正规算子，多个可交换有界自伴算子的函数演算（讲到证明之前）

讲义章节：5.5.3（我们课上对命题 5.5.1 5和 5.5.16 的讲法更接近 5.8.1 节里命题 5.8.4 和 5.8.5 的讲法），5.5.4，5.5.5（就讲了 $E(\lambda)$ 的构造和验证是投影）5.7 开头，5.7.1（讲完引理 5.7.3）

13) 11/2 多个可交换有界自伴算子的函数演算，有界算子的adjoint commutativity，测度的support，表示的support，酉算子可交换推出伴随交换，Borel函数演算限制在support上不丢失信息，伴随交换的有界正规算子的Borel函数演算，联合谱上函数的收敛性推出算子的收敛性，有界自伴算子的联合谱在 $\mathbb R^N$ 内（由可交换的自伴算子的函数演算定理立即得到），Borel函数演算的复合法则，哑变量规则（没讲证明）

讲义章节：5.7.2，5.7.3，1.6.1（就讲了定义 1.6.4），5.8 开头，5.8.1（讲完推论 5.8.7 的陈述）

14) 11/4 哑变量规则，联合谱是每个算子的谱的乘积的子集，Borel函数演算刻画特征子空间的投影算子，谱等价于近似特征值，酉算子的谱，Hilbert空间的（无穷）直和，有界算子的直和，Hilbert空间及其有界算子的直和分解，酉表示的直和分解

讲义章节：5.8，5.10.1，5.10.2，5.10.3（讲完 Example 5.10.14）

15) 11/9 循环表示，每个酉表示都是循环表示的直和，循环表示酉等价于L^2表示，乘法算子形式的谱定理，乘法算子形式中的Borel函数演算和谱的刻画，计算乘法算子的谱与特征值的例子，量子力学的基本数学图景，可观测量谱分解的严格数学形式

讲义章节：5.10，6.1

16) 11/11 无界算子的四则运算，Hermite算子的基本例子，乘法算子，无界算子的逆算子，处处可定义的有界逆，Cayley变换

讲义章节：6.2，6.3.1，6.3.2（讲完定理 Lemma 6.3.4）

注：结论 $(AB)^{-1}=B^{-1}A^{-1}$ 和 $(M_f)^{-1}=M_{1/f}$ 我们没有在课上验证，请大家自行验证或阅读讲义。

17) 11/16 逆Cayley变换把等距映射打到Hermite算子，Hermite算子与等距映射之间的对应关系，无界算子闭包=逆Cayley变换(有界算子在定义域闭包上的延拓)，算子图，闭算子，可闭算子，算子的核，图的Cayley变换，闭算子的扩张


讲义章节：6.3.2，6.3.3，6.4，6.5（讲完定理 6.5.1）


18) 11/18 亏指标刻画Hermite算子的扩张，无界算子的伴随，图的伴随，闭包=二次伴随，图稠定=伴随图单值，算子可闭=伴随算子稠定，算子取逆与取伴随交换，Sobolev空间H^1_0与H^1，图内积，自伴算子

讲义章节：6.5，6.6，6.7.1

注：6.6.3节提到了任意阶的Sobolev空间。实际上本课程只会用到1阶Sobolev空间。

19) 11/23 刻画Hermite算子的伴随，自伴算子，本质自伴算子的闭Hermite扩张唯一，有界开区间上-id/dx的伴随与 $H^1_0,H^1$ 的刻画（只讲结论，证明请大家阅读讲义），自伴算子的强交换，实值函数的乘法算子是自伴且强交换的，测度的推出和拉回

讲义章节：6.7.2，6.8，6.9.2（讲完 Example 6.9.2），1.6.1（定义 1.6.6 开始的部分）

20) 11/25 强交换自伴算子的谱理论（乘法算子形式），强交换自伴算子的Borel函数演算，乘法算子的Borel函数演算，Borel函数演算的复合法则和去变量法则，有界自伴算子的交换=强交换、两种函数演算相等，联合谱

讲义章节：6.9.2，6.10.1，6.10.2（除了命题 6.10.7 和定理 6.10.8），6.10.3（还差定理 6.10.10 和 Rem. 6.10.13 没讲）

21) 11/30 $M_x$ 的谱（更一般的 $M_f$ 的谱请大家自己看讲义），$\chi_{\{\lambda\}}$ 是到 $\mathrm{Ker}(\lambda-T)$ 的投影，Sp(T) 与 $(\lambda-T)^{-1}\in\mathfrak L(\mathcal H)$ 的关系，$T^n=x^n(T)$，$T^{-1}=x^{-1}(T)$，正算子和下有界算子，正自伴算子的等价条件，$\sqrt T\cdot \sqrt T=T$，$T^\star T$ 是正自伴算子，Dirichlet Laplacian与Neumann Laplacian

讲义章节：6.10.1（Exercise 6.10.3），6.10.3，7.1.1，7.1.2（讲完定理 7.1.7，证明部分除了 $\mathscr D(T^\star T)$ 是 $T$ 的core之外已讲完），7.1.4

22) 12/2 $\scr D(T^\star T)$ 是T的核，闭算子的极分解，抽象梯度算子，Friedrichs扩张，$\mathbb R^N$ 的强连续酉表示，平移表示，Stone 定理（证明讲完了强交换自伴算子$\rightarrow$酉表示）

讲义章节：7.1.2，7.1.3，7.2.1，7.2.2（定义7.2.6，例子7.2.8），7.3开头，7.3.1，7.3.2（讲完引理 7.3.9 的陈述）

注：关于Friedrichs扩张，我们只提了如何用抽象梯度算子构造。唯一性（例如Prop. 7.2.4，以及Thm. 7.2.5中的唯一性部分）以及更多的基本性质（7.2.2小节里从Thm. 7.2.9开始的部分）不做要求。

23) 12/7  Stone定理及其证明，向量值紧支集连续函数的黎曼积分，酉算子与自伴算子交换=酉算子与Cayley变换交换=酉算子与单参数酉群交换（Prop. 6.10.7, 7.3.12），自伴算子 Cayley 变换的交换性与单参数酉群的交换性等价（Theorem 7.3.13，最核心的是(1)和(4)等价）

讲义章节：7.3.2，7.A.1，7.3.3，6.10.2（主要是Prop. 6.10.7；定理 6.10.8 不需要），7.3.4

注：讲义7.A中对于向量值函数积分的处理比较一般，实际上这门课会遇到的积分都是紧支集连续函数的积分，因此可以用黎曼积分来理解。所以只需要看7.A.1中的内容就行了。

24) 12/9 $\mathbb R^N$ 的强连续酉表示转化为卷积代数$C_c(\mathbb R^N)$的酉表示，Fourier变换的L1理论，$\mathbb R^N$卷积代数酉表示=Fourier变换的Borel函数演算（即$\int f(t)e^{-i T_\bullet}dt=\widehat f(T_\bullet)$），$R^N$ 酉表示的子表示=函数演算的子表示

讲义章节：7.4.1，7.4.3，7.4.4，7.5

25) 12/14 三角函数在有限Borel测度的L^2空间中的稠密性，core的判定，以C_c^\infty(R^N)为定义域的微分算子的本质自伴性，保测度流行上的flow的例子

讲义章节：7.7.1，7.6

26) 12/26 可对角化Hermitian算子的本质自伴性与Borel函数演算，从Dirichlet问题到积分方程，Fredholm alternative在积分方程中的意义，全连续sesquilinear form的定义

讲义章节：7.7.3（只讲了Prop. 7.7.9），8.1，8.2.1（讲完定义8.2.1）

27) 12/21 全连续sesquilinear form的基本性质，L^2 kernel定义全连续sesquilinear form，Hilbert-Schmidt定理及其证明（form方法）

讲义章节：8.2（除8.2.3），8.3，8.4.1（讲完 Prop. 8.4.3 的陈述）

28) 12/23 全连续型、全连续算子、紧算子的等价性，有限秩算子是紧算子，有限维赋范空间的范数等价，紧算子范数收敛到紧算子（证明还没讲）

讲义章节：8.4（讲完 Thm. 8.4.15 的陈述），8.2.3（就讲了Lem. 8.2.11），1.4.4（就讲了Prop. 1.4.22）

29) 12/28  紧算子范数收敛到紧算子，紧算子的非零近似特征值与非零特征值等价，三角矩阵型的紧算子对角元收敛到零，Riesz引理

讲义章节：8.4.4（讲完 Thm. 8.4.15 的证明），8.5.2，8.6.1-8.6.3

30) 12/30 Fredholm alternative的证明，紧算子的任意非零特征值对应的特征子空间是有限维的，紧算子特征值没有0以外的聚点，紧图投影的无界算子，紧图投影的基本判定方法，有紧预解式的无界算子，紧图投影和紧预解式的等价性，无界算子的Hilbert-Schmidt定理，闭算子 $T$ 有紧图投影当且仅当 $|T|$ 有紧预解式，有界开集上Dirichlet Laplacian有紧预解式

讲义章节：8.7，8.8（没讲无界算子版本的 Fredholm Alternative），8.9.1














