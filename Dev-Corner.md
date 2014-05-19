Hi there! I'm the "programmer" for this sprite packer. In the following sections, I'm going to briefly go over my design decisions regarding the development of this program.

UI Design
---------

This design mostly draws from [VTFEdit](http://nemesis.thewavelength.net/index.php?p=41), a tool also created with the .NET Framework that is used to create files in the Valve Texture Format.

[![Rough UI Design](./images/UIPrelimDesign.png)](./images/UIPrelimDesign.png)

Class Diagrams
--------------

I wanted to try to push myself and try to make this more into a real application than a quick hackjob for a school assignment, so I looked into developing WPF applications. The use of the Model-Viewmodel-View (MVVM) design pattern seemed to come up a lot, so I tried to give it a try. After running through a brief tutorial to get ahold of the basic premise, I designed my classes in a way that would fit that design pattern. I didn't know of MVVM's limitations as well then, so I kept it strictly to MVVM classes, and nothing else.

[![Class Diagrams from Dia](./images/Class Diagrams.png)](./images/Class Diagrams.png)

Some of the view is more tightly bound to the model than I would like because the data binding attribute is directly tying to the underlying of the viewmodel rather than running through a property of the viewmodel. Doing the latter really saved me sometimes.