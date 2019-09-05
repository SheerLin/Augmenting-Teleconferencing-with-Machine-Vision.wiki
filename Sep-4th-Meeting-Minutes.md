	1. Divide the problem into small sub-problems and discuss the solutions in each sub-problem:
		a. Find edges
		b. Rectify the screen(could be a little bit difficult if want to do all other at the same time at real time)
		c. Multi-frames Super-Resolution(openCV/ML)
		d. Remove person
			§ Need to consider the situation where presenter intends to use his/her hand to point somewhere 
			§ The presenter is right-handed or left-handed
			§ How to deal with the situation where the presentation intend to show up in the camera?
				○ Manually enable the function of remove person?
				○ Auto remove person?
		e. Adjust contract/white balance, etc.
	2. For camera control: 
		○ Android? 
		○ MBP: X
		○ openCV camera interface?
		○ For our project, we decide to use computer camera as it is the most common case
	3. Questions to consider:
		○ What to do when only part of the board could be seen
	4. Bonus features: 
		○ Add mark to cover something if presenter does not want other people on the teleconferencing to see,
		○ People can snapshot(more consideration from UI view for better usability)
	5. Other options
		○ OCR - machine translation
		○ Capture newly written pen strokes
	6. Todo this week: 
		○ Evaluation the different solutions for each sub-problem and make ranking
		○ Consider about the features of our project 
		○ Draft Statement of Work