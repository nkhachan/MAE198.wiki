## Ideas for the Future
### Communication between Pixhawk and Raspberry Pi
### Integration with ROS
### Better Image Processing
## Reflections
### Noopur Khachane

The beginning of the quarter moved pretty quickly. We were able to put together the car without issues. The difficulty began when the everyone became busy with other classes and things, and it became more and more important to meet outside of class in order to keep up. The track was very challenging to work with because often times your model would only work for 1 hour and after that it would no longer work correctly. Naturally light would cause issues but the library had a great amount of shadows, and I would have hoped that we could try it indoors first, and then move to a more difficult location. The GPS system was also pretty easy to accomplish but I hoped that we could have integrated the two systems. Our project was perhaps the least successful part of the quarter. It got overlooked while we tried to finish putting together the other parts of the system. Overall I learned a lot, since I came into the class knowing very little about most of the equipment and software that we used. I will certainly continue to learn more on my own. 

### Christopher Yin

Overall this course was a good introduction to autonomous vehicles. I'd never thought about how machine learning could be applied to self-driving cars; though I was aware of CNNs, it was interesting to learn how they could be applied to steering and input controls. It was useful to gain experience working with the raspberry pi, keras, and opencv for the image processing aspect of our project. It was disappointing that we weren't able to achieve full autonomy with our vehicle, though we came close with one of our nets (it just messed up at a couple curves in the track). In retrospect, striving for more consistent lighting conditions between training and testing sessions may have been useful, though also somewhat biased since the car theoretically should be able to operate under different lighting conditions in the real world. Simply just collecting more training data would definitely have helped as well, and may have been sufficient. Additionally, in retrospect it seems that our specific project goal may have been somewhat misguided. CNNs theoretically should perform line/edge detection in the filters that are learned, and thus a manual implementation of these filters theoretically doesn't add anything to the net. That being said, I see no reason why a well-functioning image processing algorithm for yellow and white lane detection shouldn't be able to function well with a CNN, and in the case of a small training set could be helpful in reducing extraneous data. Regardless, I think it may be useful for future groups to look into mean image subtraction. I know this is a technique used in Caffe-based networks that normalizes the images and helps remove background. I think this could be useful in mitigating the effects of glare on the concrete surface of the track.

### Aamir Rasheed

Initially in the quarter, I think I started out with a lot of enthusiasm for the class. I was
extremely optimistic about how much we could achieve, and I felt like I was going to take this
class to the next level.
We accomplished a lot. We overcame a lot of mechanical hurdles. I learned how to set up
the donkeycar system, and how to develop code for the Raspberry Pi that added to the donkeycar
library. We also got the car to follow some curves of the track, though we were ultimately unable
to get the car to do a full lap autonomously. We also got the GPS waypoint navigation to work as
well.
I think the biggest thing we were unable to do was get the full lap around the track
autonomously. I wish we had spent more time debugging that issue specifically. One of the
biggest issues was the consistent lighting of the track. In hindsight, we could have been more
consistent in how often consistently we were bringing the car to the track to test, but we
sometimes were unable to coordinate training the car at a certain time, then testing it at the same
time the next day.
Personally, I felt like my motivation for the class waned during the middle of the quarter
when this issue arose. I think bringing up the inconsistent lighting as the biggest issue for the
next class can help focus their attention on this sticking point.

### Alec Schardein

	To summarize things briefly, I think this class has proved to be a good introduction to the world of autonomous vehicles. I really enjoyed how we were introduced to multiple methods of navigation instead of focusing on just one method. This does come with a downside however. When we were introduced to the second method of navigation, the GPS, our resources had to be split so that we could attempt to get both the GPS based navigation and the camera filtering for the vision based navigation working. Additionally, with only a limited amount of usable time for the lighting conditions to be right on the track, it was difficult to find times when we could meet outside of class to test new filtering methods. This was probably the biggest contributing factor to our camera filtering being unsuccessful. I think it would be better for future classes if there could be a consistently lit course so the new teams can see more success in their projects. Furthermore, I would like to see future teams figure out a way to network both the GPS and camera based navigation systems together for a more advanced navigation system. Even with these problems, I thoroughly enjoyed this course and I hope these improvements can make the course even better for the next class.