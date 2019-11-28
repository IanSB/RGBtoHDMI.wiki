# Tutorial on Adding a New Profile

:warning: Under Construction

## Core Concepts

It's important to understand:
   * Min / Max capture area
   * Source Size
   * Scaling

_Not sure if that's best explained here, or in the [[Reference Guide]]_

## Profile file format

* Custom.txt:
```
sampling=0,3,3,3,3,3,3,3,0,6,5,0,0,0,0,0,0
geometry=152,21,672,270,672,270,1,8,16000000,1024,0,312,4,0
```
* Correspondance to Sampling and Geometry Menus
* Inheritance of settings

_Another question: should we ever be expecting a user to edit these files manually. The only setting that's a little tricky to set accurately in the UI is the clock frequency. Thoughts Ian?_

## General Approach

Start by copying Profiles/Custom.txt to MyProfile.txt

Manually edit the following geometry settings:
   * Clock Frequency
   * Line Length
   * Lines per Frame
   * Min H Width / V Height

The challenge is identifying which numbers in the geometry= param correspond to these.

Startup the system and select the new profile.

Then play around in the geometry menu until you get it right!
