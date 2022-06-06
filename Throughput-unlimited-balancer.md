To construct a TU n-n balancer, connect an n-n balancer to another n-n balancer.  To construct a TU n-m balancer, connect an n-m balancer to an m-m balancer, where m>n.  Reverse a TU n-m to make a TU m-n balancer.

When connecting balancers you can optionally remove a layer of redundant splitters where the balancers connect.

![TU n-n balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-n%20balancer.png)
![TU n-m balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-m%20balancer.png)

* 2x n-n in series
    * 4-4
    * proof
    * loopback choice
* n-m
    * 1-n
    * n-m and m-m in series
    * upsize then balance
* priority
    * single belt
    * multi belt
* balancer + throughput unlimiter
    * general
    * ???
        * 3-3
        * 2-4
* sub-balancer substitution (Benes)
* throughput of regular balancers
    * actual calculation of min throughput of 2^n balancers?
* does not maintain balance
* item timing