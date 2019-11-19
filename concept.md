# Concept <!-- omit in toc -->

## There was an idea... <!-- omit in toc -->
The concept of this subject is a continuation of the concept from the previous subject [functional programming](https://github.com/iSirThijs/functional-programming/wiki/concept):

> A bubble chart that shows how many objects a creator has made or contributed to in the NMVW collection

## To bring about a team of remarkable data <!-- omit in toc -->
This subject will focus on expanding the idea by adding interactivity to the visualization.

- [Goal](#goal)
- [Overview](#overview)
- [Stage 1: Bubble Chart](#stage-1-bubble-chart)
	- [Zero state](#zero-state)
	- [Interactive features](#interactive-features)
- [Stage 2: Creator Profiles](#stage-2-creator-profiles)


## Goal
Explore the photographic collection using an interactive visualization of it's creators. 

## Overview
The features from the concept are divided into stages. 
- Stage 1 is the first view the user sees, it is an interactive bubble chart
- Stage 2 is a profile page about the creator, with additional visualizations about the creator

## Stage 1: Bubble Chart


### Zero state 
The app starts on the homepage with a 'Zero State'. This is the initially loaded state, a state(or view) in which the user has not yet interacted with the app.  

*Initial iteration*

The data needs to be loaded in, but this takes a bit of time. When the data is loaded, bubbles should appear with an animation. 

Once loaded in it will look something like this: 
![ZeroState initial](images/conceptSketches/zeroState-initial.png)

### Interactive features
##### Drag <!-- omit in toc -->
Once the data is loaded in, the interactivity begins. 

There are a lot of creators, which means there will be a lot of bubbles. This probably will not fit the viewport, especially on mobile devices. 

However the user will be able to drag the bubble chart, revealing new bubbles. Much like the apps on on apple watch(the zoom is to be optional):

![Apple Watch homescreen](images/other/applehomescreen.gif)


##### Layers <!-- omit in toc -->
The bubbles all have the same color. This can change however depending on layers. The data contains some extra info about academic titles or gender. Selecting one of these layers will change the color of the bubbles that have the info. This could also have an option to remove those without color(filter)

##### Select <!-- omit in toc -->
The user touches/selects the bubble which will show a small overlay with some quick facts/data. This will include a see more link, that links to [stage 2](#stage-2-creator-profiles)

![select](images/conceptSketches/select.png)

##### Hover <!-- omit in toc -->
On non-touchscreens hovering over the bubble will also highlight the bubble and reveal some of the quick info in the bubble itself. This feature is optional.

![hover](images/conceptSketches/hover.png)

## Stage 2: Creator Profiles
Will be added soon