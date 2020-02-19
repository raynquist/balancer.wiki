## Just give me the blueprints

## What is a balancer

## n-n balancer
(Main page: [[n-n balancer]])

The simplest and most common way to construct an n-n balancer is to use these 3 construction methods recursively:

![n-n balancer](https://github.com/raynquist/balancer/blob/master/images/n-n%20balancer.png)

## n-m balancer
(Main page: [[n-m balancer]])

To construct an n-m balancer, connect an n-n balancer to an m-m balancer.  Optionally remove any unused parts and any redundant balancing in the larger balancer.

![n-m balancer](https://github.com/raynquist/balancer/blob/master/images/n-m%20balancer.png)

## Throughput-unlimited balancer
(Main page: [[Throughput-unlimited balancer]])

* 2x n-n in series
    * 4-4
    * proof
    * loopback choice
* n-m
    * n-m and m-m in series
    * upsize then balance
* throughput of regular balancers
    * actual calculation of min throughput of 2^n balancers?
* does not maintain balance
* item timing

![TU n-n balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-n%20balancer.png)
![TU n-m balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-m%20balancer.png)

## Universal Balancer
[[Universal balancer]]
* wrong construction method

## Lane balancer
[[Lane balancer]]
* not that different from belt balancers
* sideload onto underground
* sideload onto belt
    * is in fact throughput unlimited
    * output lane balancer
    * input lane balancer

## Optimization techniques
[[Optimization techniques]]

## Actual math?
[[Graph Theory]]
* benes
* butterfly

[[Geometric Sum]]

## Throughput-unlimiters
[[Throughput-unlimiters]]
* sorting network
    * odd-even
    * other
* benes

## Ratio splitter
* belt speed limiter
    * using lower tier belts

## Uncategorized
* balancers are reversible
* must use all input or all output
* sushi
* command-line analyzer
    * does not support lane or priority
    * false positives
* balancer generator?