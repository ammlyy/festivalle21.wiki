# ColorWheel
Class that extends the [Component class](https://docs.juce.com/master/classComponent.html) of JUCE GUI. It is responsible of the color wheel drawing, its axis and the rendering of the predicted AV values onto the 2-D plane.

## Private attribute

* [Image](https://docs.juce.com/master/classImage.html) wheelImage: image class containing a binary version of the .png image representing the color mapping.
* std::vector<float> av: pair of values to maintain an internal representation of the current valence-arousal values.

## Public methods

    
* ColorWheel(int width, int height): constructor. Takes as input width and height of the color wheel.
* ~ColorWheel() : class destructor.

* void paint(juce::Graphics&): overrided from JUCE component. Renders the graphic elements.
* void resized(): callback function called on resize.

* void drawPoint(juce::Graphics& g, std::vector<float> av): draws a point onto the canvas.
* void setAV(std::vector<float> av): updates the internal state of the arousal-valence values
