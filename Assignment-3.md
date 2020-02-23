For all of the ideas below, consider making a GIF "loop" of your sketch. In other words, render out a number of frames where the last frame matches the first. Using `sin()` / `cos()` with a range between `0` and some multiple of `TWO_PI` is a particularly effective way of doing this. [Golan Levin's loop templates](https://github.com/golanlevin/LoopTemplates) will help. Here's a simplified [p5.js loop template in the web editor](http://editor.p5js.org/natureofcode/sketches/rkX-iLDUz).

![Looping GiF](https://github.com/golanlevin/LoopTemplates/raw/master/nickname_processing_loop.gif)

For more inspiration, [read about the history of loops in art and cinema](https://github.com/golanlevin/lectures/tree/master/lecture_loops). Check out the work of [Saskia Freeke](http://sasj.tumblr.com/), [beesandbombs](https://beesandbombs.tumblr.com/), [Etienne Jacob](https://necessary-disorder.tumblr.com/)and [Golan Levin's students](http://cmuems.com/2018/60212f/deliverables/2-due-9-14/gif-loop-gallery/).

## Assignment:

The idea for this week is to use trigonometric functions and/or oscillating motion in a code sketch. This is barely a constraint and you should feel free to design your own exercise or pick from below. Don't hesitate to sketch your idea out on paper first and document in a blog post.

### Oscillation
* Design a creature with oscillating parts (legs, wings, antennae, etc.)  Consider tying the speed of oscillation to the speed of the creature's linear motion.  Can you make it appear that the creature's internal mechanics (oscillation) drive its locomotion? [Example solution](https://editor.p5js.org/natureofcode/sketches/Sk2k_J5IM).

### Polar Coordinate Designs
* You can use polar coordinates a variety of patterns derived from the points along the contours of a circle. Visualize your own pattern. Feel free to [start from any of these examples](https://github.com/nature-of-code/noc-syllabus-S19/blob/master/week03-oscillation/README.md#polar-coordinates).
* You might also google "parametric equations" to find one not in the examples above like this [heart GIF](https://twitter.com/shiffman/status/1095764239665512453).

### The Fourier Transform and Epicycles
* [A fourier transform](https://github.com/nature-of-code/noc-syllabus-S19/tree/master/week03-oscillation#fourier-transforms) decomposes a "signal" into a series of wave patterns. Try applying the fourier transform to your own data and visualize the wave patterns.

### Angles and Forces
* Create a simulation where objects are shot out of a cannon.  Each object should experience a sudden force when shot (just once) as well as gravity (always present). Add rotation to the object to model its spin as its shot from the cannon. How realistic can you make it look? [example solution](https://editor.p5js.org/natureofcode/sketches/H1E3qk5Lz)
* Create a simulation of a vehicle that you can drive around the screen using the arrow keys: left arrow accelerates the car to the left, right to the right. The car should point in the direction it is currently moving.
* Simulate the spaceship in the game Asteroids.   In case you aren't familiar with Asteroids, here is a brief description. A spaceship (represented as a triangle) floats in two dimensional space.   The left arrow keys turns the spaceship counter-clockwise, the right clock-wise.  The space bar applies a “thrust“ force in the direction the spaceship is pointing. [example solution](https://github.com/CodingTrain/website/blob/master/CodingChallenges/CC_046_Asteroids/P5/ship.js).
* Use trigonometry to model a box sliding down an incline with friction.  Note that the magnitude of the friction force is equal to the normal force. 


### Pendulums and Springs
* String together a series of pendulums so that the endpoint of one is the origin point of another.
* Using the Spring example as a basis, create a system of multiple bobs and spring connections.  How would you have a Bob connected to a Bob with no fixed anchor? ([Sample Answer 1](http://editor.p5js.org/natureofcode/sketches/ryzhT15UG), [Sample Answer 2](http://editor.p5js.org/natureofcode/sketches/rk80Rk9IG))
* Apply other forces (liquid drag, wind) to the spring or pendulum simulations.
* Visualize a double pendulum! [video + code](https://thecodingtrain.com/CodingChallenges/093-double-pendulum.html)

### Oscillation in other mediums
* Oscillating colors? sizes? number of elements on the screen?
* Use oscillation to control the timing of events on the screen: sounds, the appearance and disappearance of elements.
* Create polyrhythms with different oscillating patterns that come in and out of phase with each other.
* Create oscillating pitch patterns in sound.
* Oscillate playback position or speed of a video.

### Directions
* Document your work on the web with a blog post link below.  
* Try to post by 5pm the day before class if at all possible.
* Add a question below!

### Questions
* your question, your name
* What's the difference between "PVector.sub(mouse, location);" and "mouse.sub(location);", bora

### Post your work
* Themis Garcia -- [blog](https://medium.com/nature-of-code/assignment-3-noc-58861fdcdee1), [code](https://editor.p5js.org/themis/sketches/S8QBcZw2)
* Elena Glazkova -- [blog](https://medium.com/@elenaglazkova/nature-of-code-trigonometry-and-a-lot-of-sparkles-for-the-presidents-day-2d2a91316e1f), [code](https://editor.p5js.org/eglazkova/sketches/H5WiiSm3), [code](https://editor.p5js.org/eglazkova/sketches/5ddlYDsa), [code](https://editor.p5js.org/eglazkova/sketches/YUKumWF8)
* Abby Lee -- [blog](https://abbylee321.wordpress.com/2020/02/17/nature-of-code_week-3/), [code](https://editor.p5js.org/abbylee321/sketches/H71NH0oP)
* Nikhil Kumar -- [Blog](https://nikhilkumar.media/blog/2020/2/17/fun-with-polar-roses), [code 1](https://editor.p5js.org/nkumar23/sketches/qAMGPui6), [code 2](https://editor.p5js.org/nkumar23/sketches/t6seWM6u)
* Tündi Szász -- [blog](http://www.tundiszasz.com/itp/category/Nature+of+Code), [code](https://editor.p5js.org/tundiszasz/sketches/Wx4V0gQy)
* Siyuan Zan -- [blog](https://www.siyuanzan.com/week-3-1), [code](https://editor.p5js.org/sz2971/sketches/9Dpuo5HO)
* Christina Dacanay -- [blog](http://cdacanay.com/itp-blog), [code](https://editor.p5js.org/cdacanay/sketches/3DoP4h7w)
* Elizabeth Perez -- [Blog](https://wordpress.com/block-editor/post/brujatech.wordpress.com/717), [Code](https://editor.p5js.org/blatinegra/sketches/4X8r6MuP), [Code](https://editor.p5js.org/blatinegra/sketches/Y6Jb5JbA)
* Jan -- [blog](http://www.jayspaper.com/blog/2020/2/20/noc-week3-trigonometry-and-oscillation), [code](https://editor.p5js.org/Jay_a_n/sketches/_xgvEnE_), [code](https://editor.p5js.org/Jay_a_n/sketches/3Tcg5bjA)
* Ruixuan Li -- [blog](), [code](https://editor.p5js.org/sirhcnep/sketches/ZFueODE-)
* Jason Xu -- [blog](https://wp.nyu.edu/jiaxinxu/2020/02/18/week-3-oscillation-using-trigonometry/), [code](https://editor.p5js.org/jiaxinxu/sketches/ZgRuKpTy)
* Fernando -- [blog](), [code](https://editor.p5js.org/fernandogregor-io/sketches/Jxntrf3B), [code](https://editor.p5js.org/fernandogregor-io/sketches/eI95td9D)
* Ruiqi -- [blog](https://www.ruiqi.design/noc3), [code](https://editor.p5js.org/rw1693/sketches/fmSLw7pv)
* Kevin Lee -- [blog](https://www.wawastudio.design/computational-media/2020/2/18/acceleration-amp-physics), [code](https://editor.p5js.org/kevinhb92/sketches/utncYrp9), [code2](https://editor.p5js.org/kevinhb92/sketches/JtfA3e2f)
* Zach Kobrinsky -- [blog](http://zachariahkobrinsky.com/nature-of-code/2020/2/23/week-3-exploring-forces), [code](https://editor.p5js.org/Jaesar/sketches/auJj_G5J), [code2](https://editor.p5js.org/Jaesar/sketches/81OKMQYI)
* Bora -- [blog](https://github.com/aydintugbora/nature_of_code_assignments/wiki/Nature_of_Code_Assignment_3), [code](https://github.com/aydintugbora/nature_of_code_assignments/blob/master/attraction_repulsion_updated)