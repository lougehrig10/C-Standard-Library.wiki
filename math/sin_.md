#  Sin(θ)


Sine is the y position on the unit circle for a given angle.



![](assets/c20da775688b32ddfa220ae9ce2d19100.png?0.3450885637860055)  

We need some way of calculating sine. Trig functions are extremely difficult to calculate individually, but they all relate to each other in some way. Luckily, sine is cosine shifted to the right a quarter of a circle.


![](assets/c20da775688b32ddfa220ae9ce2d19101.png?0.9109224037379049)  

This is super easy. Mathematically,

<p align="center"><img src="https://latex.codecogs.com/gif.latex?&#x5C;sin(&#x5C;theta)=&#x5C;cos(&#x5C;theta-&#x5C;frac{&#x5C;pi}{2})"/></p>  


In C:
```c
return cos(x-M_PI/2);
```
