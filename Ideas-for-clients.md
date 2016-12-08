### Eurorack Graphical Client

The idea behind this client is to provide an emulation of the audio workflow in a modular synthesizer.

![Modular](https://github.com/modlfo/VultPlatform/blob/master/images/basicpatch.jpg?raw=true "Modular")

*image source: www.synthesizers.com*

This approach has been implemented in a few commercial products like: Propellerheads Reason, Reaktor or Softube Modular.

The client will be a platform where `modules` can be connected, created or modified. Based on the connections, the Vult code will be generated and sent to the Audio Engine to be executed.

Note: one cool thing about describing the modules in Vult is that the same code could be exported and programmed into an equivalent hardware module.

### Code Editor

As the name says, this client is intended to write Vult code. This can be something similar to the [Live Demo](http://modlfo.github.io/vult/demo/) in the Vult web page.