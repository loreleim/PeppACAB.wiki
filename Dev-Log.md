# Dev Log for PeppACAB
Idea developed and started 1 July 2020. Currently still in progress.

## 1 July 2020 

Peppa Pig says Oink Oink to dirty corrupt Portland Cops. Let's make an Arduino-based stuffed animal of Peppa Pig and have her recognize images of cops and reply to them. Peppa Pig can be held up to cops in protests, and then she will reply, "Black Lives Matter". In theory the simple pseudocode would be along the lines of:
```
if Camera detects() Police {play audio file};
```

Great, so now that we have the concept. Let's take a look into the dependencies on how this could get done. Digging through the internet, I found a similar project, Michael Reeve's Trigger Me Elmo. This Elmo takes an interactive approach with the power of arduino. With some backend workings of facial recognition API and python WebServers, the Elmo detects a person's race and replies with some racially charged audio. We don't want that, but we do see that the Peppa Pig mechanics are do-able. Let's grocery list some things it might need: 

Research
1. APIs that can recognize individuals or objects? 
2. Connecting that API output into a python script

**Object/Facial Recognition**
After fumbling around the internet for a bit, I finally discovered that Object recognition AI is what I needed for this project. Facial recognition or tracking software does not take into account some external uniqueness of an individual's profession, for example. Sure we can get Face Recog to detect a person. But how do we get the program to determine if that person is a police officer or mailman. That's where "Training" comes into play. Computer vision in combo with Machine Learning gives us some insane possibilities in picking up trends within images. By sorting through a library of similar images, we're going to be able to train our program to determine that difference between a police officer or mailman. 

Okay, so how the flip are we gonna do that. I've never touched AI before. Honestly, tho, here's to being born in the information age, shoutout to Google and StackOverflow because I stumbled across the [IdenProf repo](https://github.com/OlafenwaMoses/IdenProf). So in a perfect case of "exactly what I needed" I goldilocks'd my way into the AI world. Did a fresh install of Python64, grabbed the dependencies and got to explorin'. 

## 2 July 2020 
Day two of PeppaACAB. I got the ImageAI library reading images and displaying confidence percents of professions! So now I wanted to take a look into integrating that script with an Arduino. Today is an exploration of either visual studio code + arduino or webserver communication. 