1. Status sync up
    1. Mengmeng: 
        1. Camera
        2. Video:Accessmath: great data source
    2. Nan Lin: For whiteboard detection
        1. Accessmath: Not good reference - It is content extraction instead of whiteboard extraction
        2. Object detection: Too much for this feature - It is actually object detection and recognition
        3. Move object detection: Might be useful for presenter removal but not whiteboard detection because whiteboard is not moving.
        4. Hough transform: need to investigate this option even though it is the algorithm used in an ancient paper.
        5. Whiteboard detector:
            * Can detect the whiteboard when the background color is not white
            * Need to improve the algorithm by change the parameters?(Proposed by Zifan)
        6. Opencv square detector: not work well on whiteboard detection
     3.  Arpit:
         1. Investigations but some options are not practical
         2. Webcamoid: 
            * Work on all OS
            * Will look into this one and compile it can run it.
2. Todo - same as our plan
3. Questions discussed
    1.  Incomplete whiteboard: take the edge of the screen as the edge of the whiteboard.(bonus)
    2.  Audio and video synchronization: audio comes via a different channel and device. It should be fine if it's less than 1 second off. We should fix by adding some delay if it's not reasonably off.