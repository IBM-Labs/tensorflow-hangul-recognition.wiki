# Short Name

Create a Mobile Handwritten Hangul Translation App

# Short Description

Create a mobile application leveraging TensorFlow that will recognize and translate handwritten Korean characters.

# Offering Type

Cognitive

# Introduction

The Korean written language has thousands of unique characters that make up its words. In this journey, we learn how we can use TensorFlow and Watson Language Translator to make an Android app capable of recognizing and translating the Korean words we draw on our devices.

# Authors

By Paul Van Eck

# Code

https://github.com/IBM/tensorflow-hangul-recognition

# Demo Video

https://www.youtube.com/watch?v=Ynusw4RcyRY

# Overview

Hangul, the Korean alphabet, has 19 consonant and 21 vowel letters. Combinations of these letters give a total of 11,172 possible Hangul syllables/characters. However, only a small subset of these are typically used.

In this journey, users will go through the process of generating their own Korean training data and then actually training a TensorFlow model themselves that will be able to classify some of the most common Hangul handwritten characters. Users will then build and run an Android application where they will be able to draw Korean characters on their mobile devices and have the characters be recognized using the trained model. Furthermore, users will be able to form Korean words or sentences in the application which they can then translate using the Watson Language Translator service.


# Flow

![](https://raw.githubusercontent.com/IBM/tensorflow-hangul-recognition/master/doc/source/images/app-architecture-2.png)

1. The user downloads several Korean fonts to use for data generation.
2. The images generated from the fonts are fed into a TensorFlow model for training.
3. The user draws a Korean character on their Android device.
4. The drawn character is recognized using the previously trained TensorFlow model and the
   Android TensorFlow Inference Interface.
5. A string of the classified Korean characters is sent to the Watson Language Translator
   service to retrieve an English translation.

# Included components

* [Watson Language Translator](https://www.ibm.com/watson/services/language-translator/): A service that converts text input in one language into a destination language for the end user using background from domain-specific models
* [TensorFlow](https://www.tensorflow.org/): An open-source software library for Machine Intelligence.
* [Android](https://developer.android.com/develop/index.html): An open-source mobile operating system based on the Linux kernel.

# Featured technologies

* [Artificial Intelligence](https://developer.ibm.com/code/technologies/artificial-intelligence): Cognitive technologies that can understand, reason, learn, and interact like humans.
* [Mobile](https://developer.ibm.com/code/technologies/mobile): An environment to develop apps and enable engagements that are designed specifically for mobile users.

# Blog

**Honing your language learning app with deep learning**

If you could use deep learning to simplify and aid your learning, wouldn’t you?

As someone who has been a Korean language student for the past year, I have been exposed to many different types of learning tools and applications. From translation apps to vocabulary studying apps, many of these, of course, require the input of Korean words in text format. Although using a Korean keyboard app on my phone has become essential, I’ve grown to prefer hand drawing Korean characters as a method of input after using it quite a bit with Google Translate. Just a few strokes on a canvas, and then the closest match will be plugged in as input.

With this feature in mind, I wanted to create an app that would help facilitate my Korean learning. In my case, I find that I have to frequently look up the conjugations for several verbs and adjectives, as they can have many different forms based on the context and usage. So, an app where I could quickly scrawl the base Korean word and then get a list of its conjugations would be wondrous. However, to developers, it might not be entirely clear how to enable this input functionality.

Well, that is where deep learning comes in. TensorFlow, a popular open-source software library for deep learning, enables users to easily construct neural network models to solve these types of problems. New users to TensorFlow will inevitably come across their beginner MNIST tutorial [1] where they will learn to write a simple TensorFlow model for classifying handwritten digits. Then they will move on the learning how to create a more complex MNIST model in the advanced tutorial [2].

You probably notice that the problem of classifying handwritten digits is very similar to the problem of classifying handwritten Korean characters. The concept is the same, but there are just a lot more possible classes to classify for. So one could easily extend the model used for MNIST, and apply it not only to Korean characters, but also to virtually any language character set. Check out the journey “Create a Mobile Handwritten Hangul Translation App” which does exactly this. 

This journey will bring you through the process of:
 
* Generating image data using free Korean fonts found online.
* Converting images to a binary format to be used for TensorFlow model input.
* Training and saving the TensorFlow model.
* Using the saved model in a simple Android application.
* Connecting the Watson Language Translator service to translate the characters.

After completing this journey, you should definitely have a solid foundation for building your own TensorFlow-powered language application. Check it out on Github [3] and give it a go!


[1] https://www.tensorflow.org/get_started/mnist/beginners  
[2] https://www.tensorflow.org/get_started/mnist/pros   
[3] https://github.com/IBM/tensorflow-hangul-recognition   

# Links

* [Deep MNIST for Experts](https://www.tensorflow.org/get_started/mnist/pros): Tutorial for creating and training a convolutional neural network to recognize handwritten digits.
* [TensorFlow Mobile](https://www.tensorflow.org/mobile/): Information on TensorFlow mobile support on different platforms.