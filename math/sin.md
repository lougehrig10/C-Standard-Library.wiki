# Sin(θ)

Sine is the y position on the unit circle for a given angle.


```vega-lite
{
  "width": 200,
  "height": 200,
  "data": {
    "sequence": {
      "start": 0,
      "stop": 6.28,
      "step": 0.01,
      "as": "theta"
    }
  },
  "transform": [
    {
      "calculate": "cos(datum.theta)",
      "as": "x"
    },
    {
      "calculate": "sin(datum.theta)",
      "as": "y"
    }
  ],
  "mark": "line",
  "encoding": {
    "x": {
      "type": "quantitative",
      "field": "x"
    },
    "y": {
      "field": "y",
      "type": "quantitative"
    }
  }
}
```

We need some way of calculating sine. Trig functions are extremely difficult to calculate individually, but they all relate to each other in some way. Luckily, sine is cosine shifted to the right a quarter of a circle.

```vega-lite
  {
    "width": 300,
    "height": 150,
    "data": {
      "sequence": {
        "start": -4.1,
        "stop": 4.2,
        "step": 0.1,
        "as": "θ"
      }
    },
    "transform": [
      {
        "calculate": "cos(datum.θ)",
        "as": "cos(θ)"
      },
      {
        "calculate": "sin(datum.θ)",
        "as": "sin(θ)"
      },
      {
        "fold": ["cos(θ)","sin(θ)"]
      }
    ],
    "mark": "line",
    "encoding": {
      "x": {
        "type": "quantitative",
        "field": "θ"
      },
      "y": {
        "field": "value",
        "type": "quantitative",
        "scale": {
          "domain": [-1,1]
        }
      },
      "color": {
        "field": "key",
        "type": "nominal",
        "title": null
      }
    }
  }
```

This is super easy. Mathematically,

$$\sin(\theta)=\cos(\theta-\frac{\pi}{2})$$

In C:
```c
return cos(x-M_PI/2);
```
