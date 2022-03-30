# Step-by-step guide to add custom strategies to the software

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

Now go to the **TutorialStrategyCanvas** header and add a treestate pointer to the constructor arguments along with a private toggle button and a private treestate button attachment, which we'll name *enableSend* and *enableSendAttachment*.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_canvas_header.PNG" width="90%"//>
</p>

Done this head over to the **TutorialStrategyCanvas** cpp file, attach the button to the treestate and make it visible.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_canvas_constructor.PNG" width="90%"//>
</p>




### 3: Strategy implementation
Open now the project in your chose IDE and go to your strategy class (the equivalent of our *TutorialStrategy*). Make it a subclass of the **strategy class** and make sure to override the **processBuffer** method.

<p>
  <img src="https://github.com/Neuralight-Experience/OSC_toolkit/blob/main/tutorial_images/tutorial_strategy_header.PNG" width="90%"//>
</p>