Every [Input Source](Input-Sources) has a [CoordinatesRemapper](https://github.com/TouchScript/TouchScript/blob/develop/TouchScript/InputSources/IInputSource.cs) property which allows you to add an object implementing [ICoordinatesRemapper](https://github.com/TouchScript/TouchScript/blob/develop/TouchScript/InputSources/ICoordinatesRemapper.cs) interface to change touch positions before they go into the system.

A Coordinates Remapper must define one method: ```Vector2 Remap(Vector2 input)```, which remaps incoming coordinates to whatever you feel necessary.

This way you will be able to change coordinates on the fly if your input device and display device are not aligned properly. This happens from time to time when you work with projection walls and touch frames or foils.