Currently, there is only one option in the config file:

maxThreadStackSize

This is related to [This issue](https://github.com/Keheck/Logicblox/issues/1), where the looping bug was primitively resolved by keeping track of the stack size. This feature will stay, unless a more comfortable and more relieable method is found. The number indicates the maximum size of the stack, and when it gets too big, the connection at the output will be removed by the block