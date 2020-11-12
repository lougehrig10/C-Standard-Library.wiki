#  Cos(θ)
  
  
Cosine is the x position on the unit circle for a given angle.
  
  

![](../assets/903afd002999c7a97792b71e37408a5b0.png?0.4158421066490936)  
  
We need some way of calculating cosine. There really isn't a formula for cosine, but we do know how to estimate it. In calculus, there is something called a Taylor Series. It gives an estimate of the function at a given point based on how quickly that point changes. However, this estimate gets less accurate the further from the point you get.
  
  
<p align="center"><img src="https://latex.codecogs.com/gif.latex?Taylor%20Series%20=%20&#x5C;sum_{n=0}^{&#x5C;infty}-1^n*&#x5C;frac{x^n}{n!}"/></p>  
  
  

![](../assets/903afd002999c7a97792b71e37408a5b1.png?0.24622849344352327)  
  
So we need to keep our input values close to 0 so our estimate is close to cosine.
  
Whats nice about angles is that eventually, they circle back on themselves. For instance, 0 radians is the same as 2π radians. This then means that cosine will repeat its pattern every 2π radians.
  

![](../assets/903afd002999c7a97792b71e37408a5b2.png?0.5496389999480851)  
  
This is useful! Because cosine repeats itself every 2π, we just have to calculate from 0 to 2π and repeat the same pattern over and over again.
  

![](../assets/903afd002999c7a97792b71e37408a5b3.png?0.3176738904031018)  
  
However, like we said in the beginning, our estimate works best the closer we are to 0. With this in mind, we should probably center our input around zero. So, instead of θ going from 0 to 2π, it will go from -π to π.
  

![](../assets/903afd002999c7a97792b71e37408a5b4.png?0.30274201360225717)  
Much better! But we still got a problem. Near the end of our graph, our estimate is extremely bad. Can we do better? Of course we can! Another useful thing about circles is the fact that they are horizontally symmetrical. This means that we really only need half of cosine, and we can flip it upside down to get the other half.
  

![](../assets/903afd002999c7a97792b71e37408a5b5.png?0.6629276302810156)  
  
So now we only have θ from -π/2 to π/2. And looking at the graph, we are pretty spot on!
  

![](../assets/903afd002999c7a97792b71e37408a5b6.png?0.1292611970276063)  
  
So first, we have to figure out if we need to flip our estimation or not. It seems like we need to flip our estimation every π intervals, but starting at π/2. Mathematically, that would be
  
 <p align="center"><img src="https://latex.codecogs.com/gif.latex?-1^{&#x5C;left%20&#x5C;lfloor%20&#x5C;frac{&#x5C;theta+&#x5C;frac{&#x5C;pi%20}{2}}{&#x5C;pi%20}%20&#x5C;right%20&#x5C;rfloor}"/></p>  
  
  
-1 will flip our graph for us, but only when it is raised to an odd number. The floor rounding makes sure we only deal with whole numbers. Then, we want to make sure that we start flipping at π/2, so we add that to θ. Then, we want to flip every π intervals, so we divide everything by π.
  
Now all we have to do is make sure that θ is within -pi/2 and pi/2. We can do that with remainders.
  
<p align="center"><img src="https://latex.codecogs.com/gif.latex?mod(&#x5C;theta+&#x5C;frac{&#x5C;pi}{2},&#x5C;pi)-&#x5C;frac{&#x5C;pi}{2}"/></p>  
  
  
Remainders will tell us how far past a given number we went. In this case, we want to know how far past π we went. But since we want to be centered arount π, we first add π/2, figure out how far past π we went, and then subtract π/2.
  
All in all, this leaves us with
  
<p align="center"><img src="https://latex.codecogs.com/gif.latex?&#x5C;cos(&#x5C;theta)=-1^{&#x5C;left%20&#x5C;lfloor%20&#x5C;frac{&#x5C;theta+&#x5C;frac{&#x5C;pi}{2}}{&#x5C;pi%20}%20&#x5C;right%20&#x5C;rfloor}*TaylorSeries(mod(&#x5C;theta+&#x5C;frac{&#x5C;pi}{2},&#x5C;pi)-&#x5C;frac{&#x5C;pi}{2})"/></p>  
  
  
Written into C
  
```c
  
// Same as -1^(floor(x+pi/2)/pi)
int mul = (((int)((x+M_PI/2)/M_PI))%2 ? -1 : 1);
  
x=fmod(x+M_PI/2,M_PI)-M_PI/2;
  
// Performance gain
double xx = x*x;
  
// Same as mul * TaylorSeries(x)
return mul*(1-(xx/2)+((xx*xx)/24)-((xx*xx*xx)/720)+
  ((xx*xx*xx*xx)/40320)-((xx*xx*xx*xx*xx)/3628800));
  
```
  