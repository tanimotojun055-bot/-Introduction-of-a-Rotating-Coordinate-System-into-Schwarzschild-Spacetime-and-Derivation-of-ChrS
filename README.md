# -Introduction-of-a-Rotating-Coordinate-System-into-Schwarzschild-Spacetime-and-Derivation-of-ChrS
Introduction of a Rotating Coordinate System into Schwarzschild Spacetime and Derivation of Christoffel Symbols


シュワルツシルト時空における回転座標系の導入とクリストッフェル記号の導出

Introduction of a Rotating Coordinate System into Schwarzschild Spacetime and Derivation of Christoffel Symbols

著者：谷本淳
所属：(私設)重力時空研究所
2026年12月14日

---

1．研究目的

本研究では、重力場が存在する空間に回転座標系を導入し、一般相対性理論における計量テンソル及びクリストッフェル記号がどのように変化するかを考察する。

特に、重力、遠心力、コリオリ力に対応する項を、一般相対論の数理体系の中で統一的に取り扱うことを目的とする。

今回は基礎的な考察として、非回転の球対称重力源によって形成されるシュワルツシルト時空に、一定の角速度を持つ回転座標系を導入する。

2．シュワルツシルト計量

重力源の質量をM、万有引力定数をG、光速度をcとする。

ここで、

$$
f(r)=1-\frac{2GM}{c^2r}
$$

と定義する。

シュワルツシルト計量は、

$$
ds^2=-c^2f(r)dt^2+\frac{dr^2}{f(r)}
+r^2d\theta^2+r^2\sin^2\theta,d\phi^2
$$

で表される。

3．回転座標系の導入

角速度をωとし、新たな方位角をϕとする。

$$
\phi=\varphi+\omega t
$$

一定角速度を仮定すると、

$$
d\phi=d\varphi+\omega dt
$$

となる。

これをシュワルツシルト計量に代入する。

$$
\begin{aligned}
ds^2={}&
-\left(c^2f-r^2\omega^2\sin^2\theta\right)dt^2\
&+2r^2\omega\sin^2\theta,dt,d\varphi\
&+\frac{dr^2}{f}
+r^2d\theta^2\
&+r^2\sin^2\theta,d\varphi^2
\end{aligned}
$$

ここで重要なのは、回転座標系の導入によって、時間成分と空間成分との間に交差項が発生することである。

4．回転座標系における計量テンソル

座標の順序を、

$$
x^\mu=(t,r,\theta,\varphi)
$$

とすると、計量テンソルは、

$$
g_{\mu\nu}=
\begin{pmatrix}
-c^2f+r^2\omega^2\sin^2\theta
&0&0&r^2\omega\sin^2\theta\
0&f^{-1}&0&0\
0&0&r^2&0\
r^2\omega\sin^2\theta&0&0&r^2\sin^2\theta
\end{pmatrix}
$$

となる。

非対角成分として、

$$
g_{t\varphi}=g_{\varphi t}
=r^2\omega\sin^2\theta
$$

が発生する。

この成分は、回転座標系における時間座標と方位角座標との結合を表している。

5．クリストッフェル記号の導出

第2種クリストッフェル記号は、

$$
\Gamma^\lambda_{\mu\nu}

\frac12g^{\lambda\sigma}
\left(
\frac{\partial g_{\sigma\nu}}{\partial x^\mu}
+
\frac{\partial g_{\sigma\mu}}{\partial x^\nu}

\frac{\partial g_{\mu\nu}}{\partial x^\sigma}
\right)
$$

によって定義される。

回転系の計量テンソルを代入し、半径方向の成分を求める。

まず、

$$
\Gamma^r_{tt}
=-\frac12g^{rr}\partial_r g_{tt}
$$

である。

これを展開すると、

$$
\boxed{
\Gamma^r_{tt}

f(r)
\left(
\frac{GM}{r^2}
-r\omega^2\sin^2\theta
\right)
}
$$

となる。

この式には、重力に対応する成分と、遠心力に対応する成分が含まれている。

さらに、時間と方位角の交差成分は、

$$
\boxed{
\Gamma^r_{t\varphi}

-f(r)r\omega\sin^2\theta
}
$$

となる。

また、

$$
\Gamma^r_{\varphi\varphi}

-f(r)r\sin^2\theta
$$

である。

6．測地線方程式への適用

一般相対論における自由粒子の運動は、測地線方程式によって表される。

$$
\frac{d^2x^\lambda}{d\tau^2}
+
\Gamma^\lambda_{\mu\nu}
\frac{dx^\mu}{d\tau}
\frac{dx^\nu}{d\tau}
=0
$$

半径方向の運動については、次の項が含まれる。

$$
\begin{aligned}
\frac{d^2r}{d\tau^2}
={}&
-\Gamma^r_{tt}
\left(\frac{dt}{d\tau}\right)^2\
&-2\Gamma^r_{t\varphi}
\frac{dt}{d\tau}
\frac{d\varphi}{d\tau}\
&-\Gamma^r_{\varphi\varphi}
\left(\frac{d\varphi}{d\tau}\right)^2\
&-\Gamma^r_{rr}
\left(\frac{dr}{d\tau}\right)^2\
&-\Gamma^r_{\theta\theta}
\left(\frac{d\theta}{d\tau}\right)^2
\end{aligned}
$$

これにより、重力の影響と回転座標系における慣性力に対応する成分を、同一の運動方程式の中で考察できる。

7．アインシュタイン方程式との関係

アインシュタイン方程式は、

$$
R_{\mu\nu}-\frac12Rg_{\mu\nu}
+\Lambda g_{\mu\nu}

\frac{8\pi G}{c^4}T_{\mu\nu}
$$

である。

今後、今回導出した計量テンソルから、

$$
g_{\mu\nu}
\longrightarrow
\Gamma^\lambda_{\mu\nu}
\longrightarrow
R^\rho{}{\sigma\mu\nu}
\longrightarrow
R{\mu\nu}
\longrightarrow
R
$$

という一連の計算を行う。

ただし、今回の回転座標系の導入は座標変換であるため、それ自体によって物理的な時空曲率が新たに発生するわけではない。

宇宙定数をゼロとした場合、重力源外部の真空領域では、回転座標系に変換した後も、

$$
R_{\mu\nu}=0
$$

が成立する。

重力源そのものが回転する場合の時空構造については、カー計量との比較が必要である。

8．今後の研究

今回は一定角速度を持つ回転座標系について考察した。

今後は、以下の条件を追加する。

- 角速度の時間変化
- 回転軸の方向変化
- 回転半径の時間変化
- 回転系における時間方向と空間方向の結合
- 重力場と非慣性系の相互関係

特に、

$$
\omega=\omega(t)
$$

とした場合の計量テンソル及びクリストッフェル記号を導出し、遠心力、コリオリ力、オイラー力に対応する項と比較する。

さらに、著者が研究している回転系の力の数理構造についても、一般相対論の測地線方程式との比較検証を進める。

9．結論

シュワルツシルト時空に回転座標系を導入することにより、重力場と回転系の影響を同一の計量テンソル及びクリストッフェル記号によって表現できる。

本研究は、重力場が存在する非慣性系における運動方程式を考察するための基礎的研究である。

今後、時間的に変化する回転系へ拡張し、各接続係数及び曲率テンソルの具体的な導出と検証を行う。

---

著者：谷本淳
所属：(私設)重力時空研究所

キーワード：一般相対性理論、シュワルツシルト計量、回転座標系、クリストッフェル記号、計量テンソル、測地線方程式、アインシュタイン方程式


