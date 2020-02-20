The simplest and most common way to construct an n-n balancer is to use these three construction methods recursively:

1. 2-2 balancer is a splitter.
2. if n is even, create two n/2 balancers, then balance each output from one balancer with one of the outputs from the other balancer.
3. if n is odd, create an n+1 balancer, then loopback one output to one input.

![n-n balancer](https://github.com/raynquist/balancer/blob/master/images/n-n%20balancer.png)

* 11-11 example

## sub-balancer
* why it works
* divide by other numbers

## loopback
* why it works
* multiple loopbacks