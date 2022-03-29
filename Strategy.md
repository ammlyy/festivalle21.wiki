# Strategy class
Virtual class frow which new analisys strategies can be inherited.

## Public Attributes

* std::vector<juce::String> getAddresses(): returns this->addresses 
* std::vector<float> getData(): returns this->data

## Public Methods
* virtual void processBuffer(juce::AudioBuffer<float>& buffer, int totalNumInputChannels, juce::OSCSender* sender): virtual method to be overriden to implement new strategies

## Protected Attributes
* std::vector<juce::String> addresses: where to send OSC data
* std::vector<float> data: OSC data to send
