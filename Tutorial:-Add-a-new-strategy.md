# Step-by-step guide to add custom strategies to the software

In this tutorial we are gonna implement a new simple custom strategy that is gonna send via OSC the peak intensity of the audio input when a checkbox is ticked on the GUI.

### 1: Adding the new objects 
Let's start by adding a new component class from the projucer: we are gonna select the "**GUI**" folder, then click on the "**+**" icon at the bottom right of the file explorer and select "**Add new component class**" (you can decide whether to split between cpp and header file or not). Give it a custom name, we are gonna name it *TutorialStrategyCanvas*, and save it. This is gonna be the class that will generate the GUI for the strategy.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/add_class.png" width="50%"//>
</p>

Repeat the same procedure this time choosing "**Add new cpp & header file**" after selecting the "**strategies**" folder. Give it a name coherent with the canvas and save it. We are gonna call it *TutorialStrategy*. This class is gonna contain the strategy you want to implement for the software.

### 2: Canvas implementation

Lets start from adding a new parameter to the audioTreestate wich will enable or disable the OSC messages. Go to the [**PluginProcessor**](https://github.com/ammlyy/festivalle21/wiki/PluginProcessor) and add an audioParameterBool to the treestate. We'll name ours "*enableSend*".

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/treestate_add_parameter.PNG" width="90%"//>
</p>

Now go to the **TutorialStrategyCanvas** header, add a treestate pointer and a rectangle to the constructor arguments along with a toggle button and a treestate button attachment as private attributes, which we'll name *enableSend* and *enableSendAttachment*. The rectangle in the constructor arguments will be the area occupied by the canvas.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_canvas_header.PNG" width="90%"//>
</p>

Done this head over to the **TutorialStrategyCanvas** cpp file and in the constructor set the bounds of the canvas and attach the button to the treestate and make it visible.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_canvas_constructor.PNG" width="90%"//>
</p>

Now head over to [PluginEditor](https://github.com/ammlyy/festivalle21/wiki/PluginEditor)'s header and include **TutorialStrategyCanvas**,

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/include_tutorial_editor.PNG" width="90%"//>
</p>

Done this head over to the [PluginEditor](https://github.com/ammlyy/festivalle21/wiki/PluginEditor)'s cpp file and add an item to the strategy selector object.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/add_strategy_selector.PNG" width="90%"//>
</p>

Now you are ready to add the new canvas in the [PluginEditor](https://github.com/ammlyy/festivalle21/wiki/PluginEditor)'s strategySelectionChanged method, by adding a new case to the switch (*note that the integer here is the integer you set in the strategySelector minus 1, as a design choice of juce programmers we can't do nothing about).

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/strategy_selection_changed.PNG" width="90%"//>
</p>

You can now run the plugin and see the new canvas get displayed when you select "**Tutorial**" in the bottom combobox.



### 3: Strategy implementation
Head now over to your strategy class (the equivalent of our *TutorialStrategy*). Make it a subclass of the **strategy class** and make sure to override the **processBuffer** method. Since we want to get user inputs from the GUI, we are gonna take an audioTreeState pointer as argument in the constructor and declare another one as private attribute.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_header.PNG" width="90%"//>
</p>

After a proper inizialization in the constructor we are ready to implement our strategy, that will stream via OSC the maximum intensity of the incoming audio buffer if the checkbox we created on the GUI is ticked.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_implementation.PNG" width="90%"//>
</p>

OSC messages will be streamed at the "juce/Tutorial" address on the port selected on the GUI.

All is left to do is to make the plugin use the new strategy. Let's start by importing it in the [**PluginProcessor**](https://github.com/ammlyy/festivalle21/wiki/PluginProcessor):

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/PluginProcessor_include.PNG" width="90%"//>
</p>

Now head over to [**PluginProcessor**](https://github.com/ammlyy/festivalle21/wiki/PluginProcessor)'s changeStrategy method and add a new case 
inside the switch. Inside create your new strategy and assign it to the analisysStrategy attribute.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/PluginProcessor_changeStrategy.PNG" width="90%"//>
</p>

All done! The new strategy is implemented! Build your plugin and use it as you wish. You can check wether the OSC messages are being streamed correctly using the osc_receiver.py script found in the [python scripts](https://github.com/ammlyy/festivalle21/wiki/Python-scripts). 

Thanks for completing the tutorial! Don't forget to make a pull request to this repository if you believe your new awesome strategy is worth sharing!

Cheers,

*The Neuralight team*