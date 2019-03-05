# Implementation-related tasks

## Odds & ends (clean up original model)
1. Remove dead agents from graph entirely
2. Permit more than two agents per proto

## Model features to implement
1. Proto resource pooling (insurance)
2. Proto resource pooling (investment)
3. Proto dissolution (under what conditions?)
4. Limited window of opportunity to join protos (inspired by Handbook ch.6)
5. Other [network models](https://github.com/WheezePuppet/specnet/wiki/Network)
6. Some agents inherently do, some do not, form protos

## Analysis features to implement
1. Wealth distro
    1. Histogram of agent wealth (snapshot at end of simulation)
    2. Plot of Gini coefficient over time
    3. Graph assortativity by wealth attribute
    4. ???
2. Proto membership
    1. Plot of number-of-protos over time
    2. Histogram of proto size (snapshot at end of simulation)
    3. ???
3. Parameter sweeps
    1. Erdos-Renyi λ parameter
