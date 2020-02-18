## Reminders

1. Review [week 1 materials](https://github.com/nature-of-code/noc-syllabus-S20/tree/master/week01-intro)
1. Accept the invite to the class mailing list. If you prefer a different e-mail, let me know.

## Assignment - The Random Walk

Using the random walker as a model, develop a program that experiments with motion. Some ideas we talked about in class (and more).
* Use a random walker to "paint" colors.
* Try a walk in 3D, see [Quantum Cloud](http://en.wikipedia.org/wiki/Quantum_Cloud) for an example.
* Create a random walker with dynamic probabilities. For example, can you give it a 50% chance of moving in the direction of the mouse?
* Try using `p5.Vector` or `PVector` to create a random "velocity" for the walker. What happens if you vary the length of each step in addition to the direction?
* Gaussian random walk is defined as one in which the step size (how far the object moves in a given direction) is generated with a [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution). Implement this variation of our random walk. Take a peek at the [`randomGaussian()` function in p5](https://p5js.org/reference/#/p5/randomGaussian)!
* Try implementing a [self-avoiding walk](http://en.wikipedia.org/wiki/Self-avoiding_walk). This one is really hard!
* Create a variation on the [a Levy Flight](http://en.wikipedia.org/wiki/L%C3%A9vy_flight).
* Create an array of `Walker` objects. Try adding a new object when you click the mouse.
* Use the random walker as a template to simulate some real-world "natural" motion. Can you develop a set of rules for simulating that behavior? Ideas: nervous fly, hopping bunny, slithering snake, etc.  Consider the challenge of using minimal visual design, i.e. black and white primitive shapes.  Can you give your "being" a personality?  Can it express emotions -- happiness, sadness, fear?  

Another way of thinking about the assignment is to apply the rules of motion to another medium of expression: sound, color, number, scale...
* Walk through RGB or HSB space (as opposed to XYZ)
* Walk through Pan, Amplitude, Pitch (as opposed to XYZ)
* Plot an "orchestra" of instruments on an XY plane and move a melody through it like.
* Create a constantly morphing creature shape using `createShape()` and `vertex()`. Play with how you change the number of vertices, anchor points.

## Instructions
* Document your work on the web with a short blog post. Here are some guiding questions if you are not sure what to write about:
    * What did you originally intend to create?
    * Narrate the process of creating your sketch.
    * What resources and examples did you draw on to create your sketch? What was most helpful / least helpful from this week’s materials.
    * What problems/discoveries did you encounter along the way?
* Link to your source code (e.g. p5.js web editor, GitHub repo, etc.) 
* Try to post by 5pm the day before class if at all possible.
* Add a questions below!

### Questions
* I had difficulty figuring out the piece of example code. I posted it here — https://ibb.co/ZzgthZL I would really appreciate clarification in 'simple English', if possible.  -- Elena
* The objects have similar behavior when using noise(), how can I manipulate that to have each move a little differently? -- Themis
* What's the best way to create a Random Walk 3D visualization? Fernando

### Post your work
* Elena Glazkova -- [A Very First Assignment](https://medium.com/@elenaglazkova/nature-of-code-a-very-first-pancake-assignment-a-random-walk-25de6b23dff0), [Code](https://github.com/eglazkova/NOC_Random_Walk_Vectors_Exercise)
* Themis Garcia -- [Blog Post](https://medium.com/nature-of-code/assignment-the-random-walk-af41161d003d), [Web Editor](https://editor.p5js.org/themis/sketches/UqKjaeRd), [Code](https://github.com/themiscadiz/Nervous-Flies/tree/master/Assignment_week1_Themis_Garcia)
* Zach Kobrinsky -- [Inaugural Post! Random Walker and Vectors!](http://zachariahkobrinsky.com/nature-of-code/2020/2/3/inaugural-post-random-walkers-and-vectors), [Code](https://editor.p5js.org/Jaesar/sketches/DuaVZvqY)
* Siyuan Zan -- [Sketch](https://editor.p5js.org/sz2971/sketches/-9FO-bsY)
* Fernando Gregório -- [Blog Post](https://fernandogregor.io/category/itp-classes/nature-of-code/), [Code](https://editor.p5js.org/fernandogregor-io/sketches/ciijyOT2)
* Kevin Lee -- [Week 1](https://www.wawastudio.design/computational-media/2020/2/3/week-1), [Code](https://editor.p5js.org/kevinhb92/sketches/M8WL3StC)
* Simone Salvo -- [Blog](https://www.simonesalvo.com/itp-portfolio/2020/2/3/random-walk), [Code 1](https://editor.p5js.org/simonesalvo/sketches/Zfw5ehLN), [Code 2](https://editor.p5js.org/simonesalvo/sketches/M6KzH-gc)
* Elizabeth Perez -- [Blogpost](https://brujatech.wordpress.com/2020/02/04/playing-with-random-walkers/), [Code](https://editor.p5js.org/blatinegra/sketches/zehWFNc9)
* Christina Dacanay -- [Blog](http://www.cdacanay.com/itp-blog/2020/2/3/climbing-walkers), [Code](https://editor.p5js.org/cdacanay/sketches/yyb7sMVV)
* Nikhil Kumar -- [Blog](https://nikhilkumar.media/blog/2020/2/3/random-walker-and-antimatter), [Code](https://editor.p5js.org/nkumar23/sketches/EnuFli82)
* Jason Xu -- [Blogpost](https://wp.nyu.edu/jiaxinxu/2020/02/04/3d-random-walk/), [Code](https://editor.p5js.org/jiaxinxu/sketches/-xMUh-jF)
* Abby Lee -- [Blog](https://abbylee321.wordpress.com/2020/02/04/nature-of-code-week-1/), [Code](https://editor.p5js.org/abbylee321/sketches/s_gmfcxW)
* Bora Aydintug -- [blog post](https://github.com/aydintugbora/nature_of_code_assignments/wiki/Nature_of_Code_Assignment_1), [code](https://github.com/aydintugbora/nature_of_code_assignments/blob/master/landscape_example_midi_drawing)
* Ruiqi Wang -- [blog post](https://ruiqi.design/NOC-Blog), [code](https://editor.p5js.org/rw1693/sketches/C7nV6rKq)
* Vanessa Chesnut-- [blog post](https://wordpress.com/post/vanessachesnutitp.wordpress.com/1068), [code](https://editor.p5js.org/vyc222/sketches/5B63tmpl)
* Ruixuan Li (sorry for late submitting😢)-- [blog post](), [code](https://editor.p5js.org/sirhcnep/sketches/_JYA4SAQ)
* Tundi Szasz (sorry for late submitting😢)-- [blog post](http://www.tundiszasz.com/itp/category/Nature+of+Code), [code](https://editor.p5js.org/tundiszasz/sketches/tHC2t4ZU)

