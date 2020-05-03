## Just give me the blueprints

[pictures](https://imgur.com/a/Y6sesVL)

## What is a balancer

A balancer is like a splitter that handles more than two belts.  A balancer can be used to balance inputs, so that all the input belts are consumed evenly, or to balanced outputs, so that all output belts have the same amount of items.

## [[n-n balancer]]
The simplest and most common way to construct an n-n balancer is to use these three construction methods recursively:

![n-n balancer](https://github.com/raynquist/balancer/blob/master/images/n-n%20balancer.png)

## [[n-m balancer]]
To construct an n-m balancer, connect an n-n balancer to an m-m balancer.  Optionally remove any unused parts and any redundant balancing in the larger sub-balancer.

![n-m balancer](https://github.com/raynquist/balancer/blob/master/images/n-m%20balancer.png)

## [[Throughput-unlimited balancer]]
To construct a TU n-n balancer, connect an n-n balancer to another n-n balancer.  To construct a TU n-m balancer, connect an n-m balancer to an m-m balancer, where m>n.  Reverse a TU n-m to make a TU m-n balancer.

When connecting balancers you can optionally remove a layer of redundant splitters where the balancers connect.

![TU n-n balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-n%20balancer.png)
![TU n-m balancer](https://github.com/raynquist/balancer/blob/master/images/TU%20n-m%20balancer.png)

## [[Lane balancer]]
A lane balancer balances all belts as well as both lanes of each belt.  Lane balancers use sideloading to manipulate lanes, but otherwise follow the same principles as belt balancing.  The graph of a lane balancer with n lanes is the same as the graph of a belt balancer with n belts.

## [[Universal balancer]]
A universal balancer is a balancer that maintains balance even when neither all inputs nor all outputs are being utilized.  It accomplishes this by using priority splitters to dynamically loopback unused outputs to unused inputs.

(picture of universal balancer)

## Actual math?
[[Multistage interconnection networks]]
* benes
    * rearrangeable non-blocking
* butterfly/omega/delta
* bitonic merger?
* FFT?
* dissimilarities
    * switches
        * arbitrary benes
            * optimized arbitrary benes
        * crossbar network
        * routing
    * no loopback
    * n-m
    * double omega


[[Sum of geometric series]]

## Other constructs
[[Throughput-unlimiters]]
* sorting network
    * triangle?
    * odd-even
    * other
* benes

[[Ratio splitter]]

[[belt speed limiter]]
* ratio splitter
* using lower tier belts

[[Sushi mixer]]
* n-1 balancer
* belt speed limiter

## Uncategorized
* [[Optimization techniques]]
* balancers are reversible
* must use all input or all output
    * either balancing input or balancing output, not both
* command-line analyzer
    * does not support lane or priority
    * false positives
* balancer generator?