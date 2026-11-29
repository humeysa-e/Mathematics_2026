## Question

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check $u=u_\parallel+u_\perp$ and $u_\perp\cdot v=0$. Explain why these are two independent checks.

## Solution

We have $u\cdot v=3+8=11$ and $v\cdot v=1+4=5$. The parallel component is the projection:

$$u_\parallel=\frac{u\cdot v}{v\cdot v}\,v=\frac{11}{5}(1,2)=\left(\frac{11}{5},\frac{22}{5}\right).$$

The perpendicular component is what remains:

$$u_\perp=u-u_\parallel=\left(\frac{15}{5}-\frac{11}{5},\ \frac{20}{5}-\frac{22}{5}\right)=\left(\frac45,-\frac25\right).$$

Check 1 (sum):

$$u_\parallel+u_\perp=\left(\frac{11}{5}+\frac45,\ \frac{22}{5}-\frac25\right)=(3,4)=u.$$

Check 2 (perpendicularity):

$$u_\perp\cdot v=\frac45\cdot1+\left(-\frac25\right)\cdot2=\frac45-\frac45=0.$$

These checks are independent: the first only confirms that the two pieces add up to $u$ (it would hold for any wrong choice of $u_\parallel$, because $u_\perp$ was defined as $u-u_\parallel$). The second confirms that the coefficient $\frac{11}{5}$ was chosen correctly, since only the true projection leaves a remainder perpendicular to $v$.