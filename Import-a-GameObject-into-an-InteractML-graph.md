# InteractML How-to Guide

## Import a GameObject into an InteractML graph

This guide will show step-by-step how to import a GameObject from your Unity scene into the InteractML graph. For this example we will be using a capsule 3D GameObject with a MouseMover script attached to it. So the capsule follows the position of the mouse when you enter playmode.

1) Select the _IML System_ in the scene hierarchy to show the _IML Component_ in the inspector. In the section labeled _GameObjects to Track_, click on the dropdown arrow next to the _Game Objects To Use_. Change the size to the number of game objects you wish to use in the IML Controller graph. A field for each GameObject will appear below the size.

2) With the _IML System_ object still selected in the scene hierarchy, drag the GameObject you wish to use in the graph into the empty GameObject field in the _IML Component_ inspector. 

3) Open the graph. Right-click in the graph to add a GameObject Node from the InteractML menu. An empty GameObject node will be created in the graph.

4) Return to the IML Component, click _Add new GameObject_. The node will populate with your gameObject to use in the graph ready to connect to a feature extractor.
