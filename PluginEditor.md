# PluginEditor

Class inheriting from JUCE classes [AudioProcessorEditor](https://docs.juce.com/master/classAudioProcessorEditor.html) and [Timer](https://docs.juce.com/master/classTimer.html). This class handles the GUI of the software. For further insights on methods and properties derived from the JUCE framework see their [docs](https://docs.juce.com/master/index.html). 

## Private attributes
* [Festivalle21AudioProcessor](https://github.com/ammlyy/festivalle21/wiki/PluginProcessor)& audioProcessor;
* [juce::Label] portLabel
* [juce::Label] portInput
* [juce::Label] ipLabel
* [juce::Label] ipInput
* Component* canvas;
* std::unique_ptr <juce::AudioProcessorValueTreeState::ComboBoxAttachment> strategySelectionAttachment
* juce::ComboBox strategySelector

## Public methods
* Festivalle21AudioProcessorEditor (Festivalle21AudioProcessor&): constructor of the class.
* ~Festivalle21AudioProcessorEditor(): destructor of the class.
* void paint (juce::Graphics&): called when there's need to update the GUI.
* void resized(): called when the application gets resized.
* void timerCallback(): callback function triggered at a specific frequecy, 60 Hz for our application (see [Timer](https://docs.juce.com/master/classTimer.html))

## Private methods
* void strategySelectionChanged(): triggered when a new strategy is selected


[juce::Label]: https://docs.juce.com/master/classLabel.html