# PluginProcessor

This class handles all the analisys of the audio data, included the prediction of the neural network, and the transmission of the results via [OSC protocol](https://en.wikipedia.org/wiki/Open_Sound_Control). It inherits from JUCE's [AudioProcessor](https://docs.juce.com/master/classAudioProcessor.html) class. We describe in detail all the methods and properties defined by us. For further insights on methods and properties derived from the JUCE framework see their [docs](https://docs.juce.com/master/index.html). 

## Compile-time constants

* PI: 3.14159265, pi number
* BUFFER_SIZE 22050: 500 ms at 44.1kHz
* COLOR_FREQUENCY 4: number of 500ms windows analyzed before sending a color change (2seconds)
* SCENE_SELECTOR 20: number of 500ms windows analyzed before sending a Scene trigger (10seconds)
* MEASURE_TIME 0: the definition of this constant is found commented (row 20) in the plugin. Decommenting it will add a behaviour to the software: it will measure the time it makes to predict each buffers' valence and arousal, outputting the results in milliseconds in a file called *timing measure.txt*
* SCALING_FACTOR 3: scale factor on valence and arousal

## Private attributes

* std::ofstream myfile: file where the timing measures will be outputted, defined only if MEASURE_TIME is decommented.
* const std::string pathToModel: path to model.json, the neural network model
* double sampleRate: sample rate
* double samplesPerBlock: samples per block
* std::vector<std::vector<float>> av: vector containing all the predictions made by the model
* juce::AudioBuffer<float> bufferToFill: buffer filled with the incoming audio data. The predictions of the neural network will be performed on this buffer
* float rms: contains the RMS measure of this->bufferToFill
* int currentAVindex: index looping on av length, used to fill the av vector
* fdeep::model model: neural network model
* int bufferToFillSampleIdx: index looping on bufferToFill length, used to fill the bufferToFill buffer
* juce::OSCSender sender: JUCE OSC sender class
* bool connected: true if the OSC port is valid, false otherwise
* juce::String oscIpAddress: IP address where to connect the sender
* int oscPort: port of oscIpAddress where to send data
* float avgValence: average valence calculated on COLOR_FREQUENCY buffers. This is the data sent by the sender
* float avgArousal: average arousal calculated on COLOR_FREQUENCY buffers. This is the data sent by the sender
* float RYB_COLORS[8][3]: RGB values of the cube vertexes used for the cubic interpolation in the RYB to RGB conversion

## Private methods

* std::vector<float> predictAV(juce::AudioBuffer<float> buffer): Predicts and returns valence and arousal of the buffer 
* std::vector<float> calculateRGB(float valence, float arousal): Calculates and returns the (R,G,B) values corresponding to the given valence and arousal
* void averageAV(std::vector<std::vector<float>>): averages the valences and arousals given as arguments and stores them in this->avgValence and this->avgArousal
* void connectToOsc(): enstablish an OSC connection on this->oscIpAddress and this->oscPort and sets this->connected to true/false if succeeds/fails
* std::vector<float> ryb2RGB(float r, float y, float b): performs the conversion from RYB to RGB and returns (R, G, B)
* float cubicInterp(float t, float A, float B): performs the cubic interpolation between t, A and B

## Public methods

* std::vector<float> getAV(): returns this->av
* bool setIP(juce::String ipAddress): sets the IP address where to send OSC information
* bool setPort(juce::String port): sets at which port of the IP address the OSC information has to be sent


