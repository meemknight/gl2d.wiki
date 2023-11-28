The repo has a main function with examples. There are many of them, inside an 'if(0)' block each. Comment out the if for the one that you want to see!
I will also add the examples here:

## Initialization

Every frame I do this:

```cpp
int w = 0; int h = 0;
glfwGetWindowSize(wind, &w, &h);
renderer.updateWindowMetrics(w, h);
renderer.clearScreen({0.1,0.2,0.6,1});
```


## Shapes and Outlines

```cpp
renderer.renderRectangle({100,350, 100, 100}, texture, {1,1,1,1}, {}, r);
renderer.renderRectangleOutline({100,350, 100, 100}, {1,1,1,0.5}, 10, {}, r);
			
renderer.renderRectangle({200,150, 100, 100}, texture, {1,1,1,1}, {}, r);
renderer.renderRectangleOutline({200,150, 100, 100}, {1,1,1,0.5}, 10, {}, r);

renderer.renderRectangle({250,450, 100, 100}, Colors_Orange, {}, r);

renderer.renderCircleOutline({500,200}, Colors_Orange, 100);
```

![](https://github.com/meemknight/photos/blob/master/example5.jpg)



