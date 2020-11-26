# Addressing Environmental Lag
There's a lot to process when it comes to simulating an environment in Sapiogenesis. Everything from the physics, bodily interactions, environmental events, and user interface to decision-making and training neural networks for each organism. This means too many creatures can easily lag the simulation. Fortunately, there are ways to mitigate this with the built-in controls.

### Reproduction Controls
Reproduction takes some time to do properly - especially if there are lots of other creatures around the parent organism.

* **Max Population**: This is one of the more important variables to keeping lag under control. This prevents organisms from reproducing out of control and keeping a lid on that population
* Increasing the **time limit** forces creatures to wait a certain amount of seconds before they are able to reproduce. Setting this value too low will allow organisms to reproduce very quickly - which can lead to lots of lag.
* **Offspring**: It's not recommended to mess with this variable too much - unless it fits the needs of the environment you are creating. More offspring = more lag.


### Neural Controls
The neural controls section allows you to change exactly how the creatures think - or even how _often_ they think.
Activating and training neural networks is what takes up most of the CPU power in the simulation - which makes this section very useful if you're trying to reduce lag.

* **Update Interval**: This is the amount of seconds to wait before an organism's neural network is activated again. Increasing this will absolutely reduce lag - but each organism's reaction time will be greatly reduced.
* **Training Interval**: This is the amount of time in seconds the program will wait between training an organism again (as long as it meets the requirements to be trained). Increasing this will reduce lag, but at the cost of organism's intelligence.
* **Training Epochs**: It's recommended to not mess with this variable too much - unless you're trying to help your creatures learn faster and you can afford the extra lag. For every _training interval_, the program will train the organism this many iterations. Higher = much faster training & much more lag.
* **Learning Rate**: This variable doesn't really affect lag, but be careful with it. Adjusting it to the optimal value can absolutely help your creatures learn faster, but too high and their brains "explode" (not literally)
* **Learning Threshold**: This is the amount of dopamine a creature needs to remember and learn from a situation. Increasing this value will help reduce lag, but at the cost of worsened memory for each organism.
* **Epoch Memory**: This is how many experiences each organism is capable of remembering. Each experience saved in a creature's brain is used for further training. Decreasing this will reduce lag at the cost of worsened memory for each organism.
* **Input Memory**: Does not affect lag. Used for calculating the organism's stimulation and boredom values. Lower = easier stimulation = dopamine affected easier.
* **Use RNN**: Checking this box will ensure that all created organisms (aside from the ones already made) will have [Recurrent Neural Networks](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks). This can cause more lag depending on how high the **Hidden Size** variable is set. Lower = reduced lag at the cost of each organism's intelligence.
* **Perpetual Training**: When Perpetual Training is active, organisms with memory will be constantly trained and constantly learning. This can slow down your simulation. So if speed is a priority, turn this off. While off, all organism's neural networks will be trained only when proper pain or dopamine thresholds are met.