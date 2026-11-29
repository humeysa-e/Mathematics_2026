## Question

Given the point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

## Solution

The closest point on the line is the projection of $\overrightarrow{OP}=(4,1)$ onto $v$. We have $P\cdot v=4+2=6$ and $v\cdot v=5$, so

$$Q=\mathrm{proj}_v\,P=\frac65(1,2)=\left(\frac65,\frac{12}{5}\right).$$

The vector from $Q$ to $P$ is

$$\overrightarrow{QP}=P-Q=\left(4-\frac65,\ 1-\frac{12}{5}\right)=\left(\frac{14}{5},-\frac75\right).$$

The distance from $P$ to the line is its length:

$$d=\|\overrightarrow{QP}\|=\sqrt{\frac{196}{25}+\frac{49}{25}}=\sqrt{\frac{245}{25}}=\frac{7\sqrt5}{5}.$$

Check of perpendicularity:

$$\overrightarrow{QP}\cdot v=\frac{14}{5}\cdot1+\left(-\frac75\right)\cdot2=\frac{14}{5}-\frac{14}{5}=0.$$

The shortest segment from a point to a line is the perpendicular one, which confirms that $Q$ is the closest point.