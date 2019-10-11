1. Detection and extraction
    * Demo
    * Take advantage of color information:
        1. Min shift
        2. Sigmoid
    * Combine different algorithms
    * Train our model? collect data?
2. Undistorted 
    * Wide angle camera might be one of the major use cases in this project
    * Need to investigate in open cv solution
3. Super resolution
    1. Multi-frame:
        * Difference between frames : big enough for multi-frame?
        * Open cv super resolution - C++ : need to look into this next week
    2. Single frame:(vgg19)
        * 30s for CPU
        * No improvement on high resolution
        * Downsampleing: good
        * Prediction will be more complex than integrate multiple frames
        * TODO:
            * Will consider +wrap, +blur, +noise to lower the resolution
            * Train a model for whiteboard symbols
    *  Suggestions:
        *  If the frame has good enough resolution, should we still apply the algorithm to improve it even the benefit is small while the performance could reduce?
           * Hard to determine if good enough
           * Can apply to key frame
        *  Try existing mobile net
4. Will start investigate post-processing next week
