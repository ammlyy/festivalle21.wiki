# ColourMappingStrategy class
Strategy mapping emotivity of the incoming audio stream to a colour and sending RGB values through OSC.

## Private attributes

* const std::string pathToModel: path to model.json, the neural network model
* juce::AudioBuffer<float> bufferToFill: buffer filled with the incoming audio data. The predictions of the neural network will be performed on this buffer
* int currentAVindex: index looping on av length, used to fill the av vector
* fdeep::model model: neural network model
* int bufferToFillSampleIdx: index looping on bufferToFill length, used to fill the bufferToFill buffer
* float avgValence: average valence calculated on COLOR_FREQUENCY buffers. This is the data sent by the sender
* float avgArousal: average arousal calculated on COLOR_FREQUENCY buffers. This is the data sent by the sender
* float RYB_COLORS[8][3]: RGB values of the cube vertexes used for the cubic interpolation in the RYB to RGB conversion

## Private methods

* std::vector<float> predictAV(juce::AudioBuffer<float> buffer): Predicts and returns valence and arousal of the buffer 
* std::vector<float> calculateRGB(float valence, float arousal): Calculates and returns the (R,G,B) values corresponding to the given valence and arousal
* void averageAV(std::vector<std::vector<float>>): averages the valences and arousals given as arguments and stores them in this->avgValence and this->avgArousal
* std::vector<float> ryb2RGB(float r, float y, float b): performs the conversion from RYB to RGB and returns (R, G, B)
* float cubicInterp(float t, float A, float B): performs the cubic interpolation between t, A and B

## Public methods

* void processBuffer(juce::AudioBuffer<float>& buffer, int totalNumInputChannels, juce::OSCSender* sender): overriden method to implement the strategy