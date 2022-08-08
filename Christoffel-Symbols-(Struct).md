Christoffel Symbols describe how spacetime basis vectors change along coordinates (i.e. the covariant derivative of basis vectors).

![image](https://user-images.githubusercontent.com/56345030/183398766-c544e5fe-0588-4cab-b5df-ab60f45f3634.png)

Such a change can also be expressed in terms of derivatives of the [Metric Tensor](https://github.com/HyperFunOriginal/GeneralRelativityMadness/wiki/The-Spacetime-Metric) in this equation below: 

![image](https://user-images.githubusercontent.com/56345030/183397231-4ccd93c8-22e7-4c40-a5ff-d91141828d01.png)

### Within G.R.M, the Christoffel struct contains:
- 4x4x4 float array of components in the pseudo tensor corresponding to christoffel[alpha direction, mu vector, nu direction]
- Christoffel(Metric[] neighbours, Metric curr, float del) => neighbours = neighbouring values of the metric tensor around a position, inching by dx in t, x, y, and z direction. curr = the current metric at position. del = your dx.
