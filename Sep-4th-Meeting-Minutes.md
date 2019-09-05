1. Divide the problem into small sub-problems and discuss the solutions in each sub-problem:
    1. Find edges to find the board
    2. Rectify the screen (could be a little bit difficult if want to do all other at the same time at real time)
    3. Multi-frames Super-Resolution (openCV/ML)
    4. Remove person
        * Need to consider the situation where presenter intends to use his/her hand to point somewhere 
        * The presenter is right-handed or left-handed
        * How to deal with the situation where the presenter intend to show up in the camera? (Manually/Auto remove person?)
    5. Adjust contrast/white balance, etc.
2. For camera control: 
    * Android? 
    * MBP: X
    * OpenCV camera interface?
    * For our project, we decide to use computer camera as it is the most common case
3. Questions to consider:
    * What to do when only part of the board could be seen: Just fix that.
4. Bonus features: 
    * Add mark to cover something if presenter does not want other people on the teleconferencing to see
    * Record only in the boundary and blur rest of the board
    * People can snapshot (more consideration from UI view for better usability)
5. Other options
    * OCR - machine translation
    * Capture newly written pen strokes
6. Todo this week: 
    * Evaluation the different solutions for each sub-problem and make ranking by difficulty
    * Consider about the features of our project 
    * Draft Statement of Work