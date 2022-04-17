# Strategy class
Virtual class frow which new analisys strategies can be inherited.

**[Tutorial: add a new custom strategy](https://github.com/ammlyy/festivalle21/wiki/Tutorial:-Add-a-new-strategy)**

## Public Attributes

* std::vector<juce::String> getAddresses(): returns this->addresses 
* std::vector<float> getData(): returns this->data

## Public Methods
* virtual void processBuffer(juce::AudioBuffer<float>& buffer, int totalNumInputChannels, juce::OSCSender* sender): virtual method to be overriden to implement new strategies.
   * buffer: incoming audio stream
   * totalNumInputChannels: number of channels of the incoming audio stream(e.g. 1 if mono, 2 if stereo)
   * sender: object to send OSC data


## Protected Attributes
* std::vector<juce::String> addresses: where to send OSC data
* std::vector<float> data: OSC data to send

## Existing subclasses
* [ColourMappingStrategy](https://github.com/ammlyy/festivalle21/wiki/ColourMappingStrategy): strategy mapping emotivity of the incoming audio stream to a colour and sending RGB values through OSC.

   OSC messages will be streamed at addresses:

       "juce/RGB/R" red amount
       "juce/RGB/G" green amount
       "juce/RGB/B" blue amount
* [ArousalValenceStrategy](https://github.com/ammlyy/festivalle21/wiki/ArousalValenceStrategy): strategy calculating arousal and valence values of the incoming audio stream and sending them through OSC.

    OSC messages will be streamed at addresses:

       "juce/AV/A" arousal value
       "juce/AV/V" valence value