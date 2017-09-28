# Short Name

Create a Mobile Hangul Translation App

# Short Description

Create a mobile application leveraging TensorFlow and Watson Language Translator that will recognize and translate handwritten Korean characters.

# Offering Type

Cognitive

# Introduction

The Korean written language has thousands of unique characters that make up its words. In this journey, we learn how we can use TensorFlow and Watson Language Translator to make an Android app capable of recognizing and translating Korean words we draw on our devices.

# Authors

By Paul Van Eck

# Code

https://github.com/IBM/tensorflow-hangul-recognition

# Demo Video

https://www.youtube.com/watch?v=Ynusw4RcyRY

# Overview

Hangul, the Korean alphabet, has 19 consonant and 21 vowel letters. Combinations of these letters give a total of 11,172 possible Hangul syllables/characters. However, only a small subset of these are typically used, so 

This journey will cover the creation process of an Android application that will utilize a TensorFlow model trained to recognize Korean characters. In this application, users will be able to draw a Korean character on their mobile device, and the application will attempt to infer what the character is by using the trained model. Furthermore, users will be able to form Korean words or sentences in the application which they can then translate using the Watson Language Translator service.

Here, we will go through the process of generating our own Korean training data, and then actually training
a TensorFlow model ourselves.

# Flow

![](https://raw.githubusercontent.com/IBM/tensorflow-hangul-recognition/master/doc/source/images/app-architecture.png)

1. The user draws a Korean character on their Android device.
2. The drawn character is recognized using a pre-trained TensorFlow model and the Android TensorFlow Inference Interface.
3. A string of the classified Korean characters is sent to the Watson Language Translator service to retrieve an English translation.

# Included components

* [Watson Language Translator](https://www.ibm.com/watson/services/language-translator/): A service that converts text input in one language into a destination language for the end user using background from domain-specific models
* [TensorFlow](https://www.tensorflow.org/): An open-source software library for Machine Intelligence.
* [Android](https://developer.android.com/develop/index.html): An open-source mobile operation system based on the Linux kernel.

# Featured technologies

* [Artificial Intelligence](https://developer.ibm.com/code/technologies/artificial-intelligence): Cognitive technologies that can understand, reason, learn, and interact like humans.
* [Mobile](https://developer.ibm.com/code/technologies/mobile): An environment to develop apps and enable engagements that are designed specifically for mobile users.

# Blog

To be Posted

# Links

* [Deep MNIST for Experts](https://www.tensorflow.org/get_started/mnist/pros): Tutorial for creating and training a convolutional neural network to recognize handwritten digits.
* [TensorFlow Mobile](https://www.tensorflow.org/mobile/): Information on TensorFlow mobile support on different platforms.