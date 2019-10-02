All touch input handling in TouchScript is done by an internal object implementing [ITouchManager](https://github.com/TouchScript/TouchScript/blob/develop/TouchScript/ITouchManager.cs) interface.  
Your code can get this instance via [TouchManager](https://github.com/TouchScript/TouchScript/blob/develop/TouchScript/TouchManager.cs)'s static property ```TouchManager.Instance```.

## Configuring touch input in your scene
**TouchManager** is a **MonoBehaviour**, so you can place it in your scene.  
It is a serializable container for touch options you want to use in a particular scene.  
Using TouchManager you can configure [Touch Layers](Layers) and Display Device.