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
* double sampleRate: sample rate
* double samplesPerBlock: samples per block
* float rms: contains the RMS measure of this->bufferToFil
* juce::OSCSender sender: JUCE OSC sender class
* bool connected: true if the OSC port is valid, false otherwise
* juce::String oscIpAddress: IP address where to connect the sender
* int oscPort: port of oscIpAddress where to send data
* [ArousalValenceStrategy](https://github.com/ammlyy/festivalle21/wiki/ArousalValence-Strategy)* AVStrategy: pointer to [ArousalValenceStrategy](https://github.com/ammlyy/festivalle21/wiki/ArousalValence-Strategy)
* [ColourMappingStrategy](https://github.com/ammlyy/festivalle21/wiki/ColourMappingStrategy)* CMStrategy: pointer to [ColourMappingStrategy](https://github.com/ammlyy/festivalle21/wiki/ColourMappingStrategy)
* [Strategy](https://github.com/ammlyy/festivalle21/wiki/Strategy)*: pointer to the currently active strategy

## Private methods

* void connectToOsc(): establish an OSC connection on this->oscIpAddress and this->oscPort and sets this->connected to true/false if succeeds/fails

## Public methods

* bool setIP(juce::String ipAddress): sets the IP address where to send OSC information
* bool setPort(juce::String port): sets at which port of the IP address the OSC information has to be sent
* [Strategy](https://github.com/ammlyy/festivalle21/wiki/Strategy)* getStrategy(): returns this->analisysStrategy
* void changeStrategy(int strat): change the VST strategy




