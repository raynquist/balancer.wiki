# Balancer graph variations

When creating balancers, it's good to be able to choose from different variations of balancer graphs.  The more variations one considers, the more likely it is for one of the variations to result in a more compact layout.  Some of the main graph variations are covered in their respective balancer pages.  This section discusses the more advanced methods of creating graph variations.

## Emergent sub-balancer substitution

Constructing a balancer involves using sub-balancers.  These are sub-balancers that are explicitly called for by the construction method.  However oftentimes one can find a sub-section in the balancer graph that forms a valid balancer, but is not a sub-balancer called for by the construction method.  Once you've identified such a sub-balancer, you have the option of substituting it with an equivalent sub-balancer.

For example, consider a 6-6 that is made with two 3-3s. The top layer of splitters can be connected two different ways.

![emergent sub-balancer 1](https://github.com/raynquist/balancer/blob/master/images/emergent%20sub-balancer%201.png)

If you look closely at the second graph, you will find that there exists a sub-graph that is equivalent to a 4-4.  This 4-4 is not one of the sub-balancers used by the construction method, but it nevertheless functions as a 4-4.  With this 4-4 identified we can substitute it with a different 4-4, modifying the overall balancer graph.  Because the new 4-4 is equivalent in function as the old 4-4, the overall 6-6 remains a valid balancer.

![emergent sub-balancer 2](https://github.com/raynquist/balancer/blob/master/images/emergent%20sub-balancer%202.png)

## Loopback substitution

If a balancer uses multiple sub-balancers that have loopbacks, instead of looping the sub-balancer back into itself, you can also loopback into one of the other sub-balancers.

For example, consider a 6-6 that is made with two 3-3s.  The 3-3s each contain a loopback.  The 6-6 as a whole has 8 balanced "inputs" when we include the loopbacks.

![loopback substitution 1](https://github.com/raynquist/balancer/blob/master/images/loopback_sub_1.png)

Because the 8 inputs are balanced, the loopbacks can connect to any of the 8.

![loopback substitution 2](https://github.com/raynquist/balancer/blob/master/images/loopback_sub_2.png)

Another example, consider a 12-12 that is made with two 6-6s.  The 3-3s within the 6-6s have loopbacks.  The 12-12 as a whole has 16 balanced "outputs" when we include the loopbacks.

![loopback substitution 3](https://github.com/raynquist/balancer/blob/master/images/loopback_sub_3.png)

Same concept here, the loopbacks can come from any of the 16 outputs.  In fact you can arrange it so that all outputs of one sub-balancer are used as loopback.

![loopback substitution 4](https://github.com/raynquist/balancer/blob/master/images/loopback_sub_4.png)

## Sub-graph substitution

* 1-9
* 3-3 non-example

## Complete the square

## Mixing belt tiers
* yellow loop
* incorrect usage

# Layout tricks
* avoiding splitter connection
    * more splitters
    * splitter filter
    * underground
* braiding

# Common layout patterns
* layer of splitters at beginning and end
* shortest splitter to splitter connection
    * double layer
    * "triple" layer
* loopback
    * common loopback patterns
        * shortest loopback
    * loop forward
* underground through splitter layer
* lane switch
    * double lane switch
    * quadruple lane switch
