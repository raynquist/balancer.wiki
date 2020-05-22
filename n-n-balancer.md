The simplest and most common way to construct an n-n balancer is to use these three construction methods recursively:

1. 2-2 balancer is a splitter.
2. if n is even, create two n/2 balancers, then balance each output from one balancer with one of the outputs from the other balancer.
3. if n is odd, create an n+1 balancer, then loopback one output to one input.

![n-n balancer](https://github.com/raynquist/balancer/blob/master/images/n-n%20balancer.png)

For example, suppose we want to create an 11-11 balancer, it can be deconstructed like this:

![11-11_decon](https://github.com/raynquist/balancer/blob/master/images/11-11_decon.png)

Put it all together and this is what the resulting 11-11 balancer looks like:

![11-11](https://github.com/raynquist/balancer/blob/master/images/11-11.png)

## sub-balancer
* why it works
* divide by other numbers

## loopback
* why it works
* multiple loopbacks