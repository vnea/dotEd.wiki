This tutorial explains how to add a new DOT attribute.
We will take the DOT color attribute for nodes.

1. <a href="#first">First step : choose the DOT attribute</a>
1. <a href="#second">Second step : identify allowed values</a>
1. <a href="#third">Third step : implementation (code)</a>

<a href="#first" />
## First step : choose the DOT attribute
Go to the following website : [http://www.graphviz.org/doc/info/attrs.html](http://www.graphviz.org/doc/info/attrs.html)
As you can see, there is a table and we will only use the followings columns :
* **Name** : DOT attribute name.
* **Used By** : can contain letters **E** for **Edges**, **N** for **Nodes**, **G** for **Root graph**, **S** for **Subgraphs** and **C** for **Cluster graphs** (an attribute can be used by several elements).
* **Type** : DOT attribute type.
* **Default** : default value.

![DOT attributes table](https://cloud.githubusercontent.com/assets/10775422/15579568/71d9986a-2365-11e6-99ca-98b398755d27.png)

As we want to add the DOT color attribute for nodes, we must check there is letter **N** in **Used By** field.

<a href="#second" />
## Second step : identify allowed values
To check which values are allowed, we must read the description of each type (**Type** field) of the DOT attribute.
color attribute can have two types: color and colorList. As colorList depends to other attributes, we process it and we will only focus on the color type. To get its description, just click on the [color](http://www.graphviz.org/doc/info/attrs.html#k:color) link.

![color type description](https://cloud.githubusercontent.com/assets/10775422/15580042/6cf30de8-2367-11e6-8d71-53219e062275.png)

From this description, we can easyly enumerate the allowed values for the color type (RGB, RGBA, HSV, etc.).
We need to know this to check if the user will enter a valid color or not (in the text editor).

<a href="#third" />
## Third step : implementation (code)

