Christoffel Symbols describe how spacetime basis vectors change along coordinates (i.e. the covariant derivative of basis vectors).

![image](https://user-images.githubusercontent.com/56345030/183400092-364670e5-42c3-4ae4-97b1-55b82f308352.png)
![image](https://user-images.githubusercontent.com/56345030/183401563-27736246-de28-4613-9254-379943dbe596.png)

This change is useful in order to correct for non-straight coordinates in spacetime, either due to coordinate curvature, or spatio-temporal curvature.

Such a change can also be expressed in terms of derivatives of the [Metric Tensor](https://github.com/HyperFunOriginal/GeneralRelativityMadness/wiki/The-Spacetime-Metric) in this equation below: 

![image](https://user-images.githubusercontent.com/56345030/183397231-4ccd93c8-22e7-4c40-a5ff-d91141828d01.png)

### Within G.R.M, the Christoffel struct contains:
- 4x4x4 float array of components in the pseudo tensor corresponding to christoffel[alpha direction, mu vector, nu direction]
- Christoffel(Metric[] neighbours, Metric curr, float del) => `neighbours` = neighbouring values of the metric tensor around a position, inching by dx (`del`) in t, x, y, and z direction. `curr` = the current metric at position. `del` = your dx.

### Constructor Example:
```cs
Metric currentMetric = spacetime.GetMetric(position);
Metric[] derivatives = new Metric[4];
derivatives[0] = spacetime.GetMetric(position + new Vector4(0,0,0,0.01f)); // dW = 0.01;
derivatives[1] = spacetime.GetMetric(position + new Vector4(0.01f,0,0,0)); // dX = 0.01;
derivatives[2] = spacetime.GetMetric(position + new Vector4(0,0.01f,0,0)); // dY = 0.01;
derivatives[3] = spacetime.GetMetric(position + new Vector4(0,0,0.01f,0)); // dZ = 0.01;
Christoffel symbols = new Christoffel(derivatives, currentMetric, 0.01f); // Instantiation.```