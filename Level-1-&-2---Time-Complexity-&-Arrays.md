## Level 1 - Time Complexity

### How to analyze Time Complexity
* Running time depends on
 1. Single vs. Multiprocessor
 2. Read / write speed to memory
 3. 32 bit vs. 64 bit
 4. ***Input***

#### Input
* rate of growth of time
* Define a model machine
 * single processor
 * 32 bit
 * sequential execution
 * 1 unit time for arithmetical & logical operations
 * 1 unit of time for assignment of variable and return

* time with respect to input
* Big O - asymptotic notation

![](http://s6.postimg.org/s6rznauoh/Screen_Shot_2015_10_11_at_19_41_13.png)

### Asymptotic Notations
* analyze for large input sizes
 * n -> infinity
* no constants

### Big Oh Notation
```
O(g(n)) = {
            f(n) : there exist constants C and n_0, 
            f(n) <= cg(n), for n >= n_0
          }
```

* upper bound of rate of growth of time

### Ω Omega
* lower bound
* time taken grows at least by the rate of growth of this particular function g(n) = n^2

### θ Theta notation
* best describes - rate of growth of function
* tight bound unliek big O and omega (upper bound, lower bound)
* as close to rate of growth of f(n)
* f(n) bound by functions
![](http://s6.postimg.org/pdys39uc1/Screen_Shot_2015_10_11_at_19_59_44.png)

```
        int a = 0, i = N;
        while (i > 0) {
            a += i;
            i /= 2;
        }
```

* Space complexity is a measure of how efficient your code is in terms of memory used.
* Notice that in every iteration, i goes to i / 2
* after x iterations, i will be N / 2^x

```
return searchNumOccurrence(V, k, start, mid - 1) + 1 + searchNumOccurrence(V, k, mid + 1, end);
```

```
T(N) = 2 * T(N/2) + constant
     = 4 * T(N/4) + constant     ( 2 * constant = another constant ) 
     = 8 * T(N/8) + constant 
     ...
     = N * T(N/N) + constant 
     = N + constant 
     = O(N)
```

## Level 2 - Arrays
![](http://s6.postimg.org/b8sz1glap/Screen_Shot_2015_10_11_at_20_39_18.png)
![](http://s6.postimg.org/6bfegcjbl/Screen_Shot_2015_10_11_at_20_43_10.png)
![](http://s6.postimg.org/6bfegcjbl/Screen_Shot_2015_10_11_at_20_43_10.png)
![](http://s6.postimg.org/aoijcihg1/Screen_Shot_2015_10_11_at_21_28_21.png)
![](http://s6.postimg.org/c2a67tgpd/Screen_Shot_2015_10_11_at_21_25_15.png)
![](http://s6.postimg.org/y77rks4pd/image.png)
![](http://s6.postimg.org/veek0r4cx/image.png)
![](http://s6.postimg.org/jrufzmh1t/image.png)
![](http://s6.postimg.org/a8kr65tjl/image.png)
![](http://s6.postimg.org/4ulyym3td/image.png)
![](http://s6.postimg.org/xljprf7ip/10_14.png)
![](http://s6.postimg.org/yccfx79w1/Screen_Shot_2015_10_16_at_17_53_43.png)
![](http://s6.postimg.org/gigxvwqtt/Screen_Shot_2015_10_16_at_17_57_34.png)
![](http://s6.postimg.org/k3ctf4vdd/Screen_Shot_2015_10_16_at_17_58_13.png)