This tutorial explains how to add a new DOT attribute.
We will take the DOT color attribute for nodes.

1. <a href="#one">Step 1: choose the DOT attribute</a>
1. <a href="#two">Step 2 : identify allowed values</a>
1. <a href="#three">Step 3 : implementation (code)</a>
1. <a href="#result">Result</a>

<a name="one" />
## Step 1 : choose the DOT attribute
Go to the following website : [http://www.graphviz.org/doc/info/attrs.html](http://www.graphviz.org/doc/info/attrs.html)
As you can see, there is a table and we will only use the followings columns :
* **Name** : DOT attribute name.
* **Used By** : can contain letters **E** for **Edges**, **N** for **Nodes**, **G** for **Root graph**, **S** for **Subgraphs** and **C** for **Cluster graphs** (an attribute can be used by several elements).
* **Type** : DOT attribute type.
* **Default** : default value.

![DOT attributes table](https://cloud.githubusercontent.com/assets/10775422/15579568/71d9986a-2365-11e6-99ca-98b398755d27.png)

As we want to add the DOT color attribute for nodes, we must check there is letter **N** in **Used By** field.

<a name="two" />
## Step 2: identify allowed values
To check which values are allowed, we must read the description of each type (**Type** field) of the DOT attribute.
color attribute can have two types: color and colorList. As colorList depends to other attributes, we process it and we will only focus on the color type. To get its description, just click on the [color](http://www.graphviz.org/doc/info/attrs.html#k:color) link.

![color type description](https://cloud.githubusercontent.com/assets/10775422/15580042/6cf30de8-2367-11e6-8d71-53219e062275.png)

From this description, we can easyly enumerate the allowed values for the color type (RGB, RGBA, HSV, etc.).
We need to know this to check if the user will enter a valid color or not (in the text editor).

<a name="three" />
## Step 3: implementation (code)
1. Add color enumeration in **NodeDotAttrs** class
2. Create a new **NodeDotAttrs** class and add the following methods :
  * **formatColor(color)** : format a color to be in a valid pattern.
  * **getColor(colorAttr)** : get the [QColor](https://doc.qt.io/qt-5/qcolor.html) of the color attribute.
  * **isColorValid(colorAttr)** (colorAttr) : check if the color is valid (in the text editor). To write the code of thie function, you have to use what we found in [Step 2](#two).

3. Override the **checkNodeAttrsForm(...)** method from the **DotAttrsUtils** class to check the color with the **isColorValid(colorAttr)** function.
4. Defines a new **GraphicsNode** class inheriting the old one then :
  * add **Edit color** [QAction](https://doc.qt.io/qt-5/qaction.html) in the context menu (code to add in the constructor).
  * add the **onEditColor(...)** method callback which allows to select a new color. It will use the **formatColor(color)** function to send update.
  * add the **editColor(...)** method which will update the color from an external update. It will use the **getColor(colorAttr)** to get the color.
  * override the **edit(...)** method to add **editColor(...)**.

<a name="result" />
## Result
* Edit color (new GraphicsNode constructor) : 
![Edit color](https://cloud.githubusercontent.com/assets/10775422/15581102/57941132-236b-11e6-8d02-8c9f2217e1e8.png)

* Color selection (call of onEditColor(...)) : 
![Color selection](https://cloud.githubusercontent.com/assets/10775422/15581103/57b7255a-236b-11e6-900b-c6e582723ed6.png)

* Color validation (enf of onEditColor(...)) : 
![Color validation](https://cloud.githubusercontent.com/assets/10775422/15581101/579084fe-236b-11e6-8070-025d732bb0d6.png)

* Check color attribute if modify from text editor (call of checkNodeAttrsForm(...)) :
![Check color attribute](https://cloud.githubusercontent.com/assets/10775422/15581240/cc0da88e-236b-11e6-90a3-821e4c437113.png)
