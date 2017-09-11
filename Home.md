# Short Name

Create an Android Hangul recognition app with TensorFlow

# Short Description

Create a handwritten Hangul (Korean alphabet) recognition app using Android, TensorFlow, and Watson Language Translator.

# Offering Type

Cognitive

# Introduction

This journey will cover the creation process of an Android application that will utilize a TensorFlow model trained to recognize Korean syllables. In this application, users will be able to draw a Korean syllable on their phone, and the application will attempt to infer what the character is by using the trained model. Furthermore, users will be able to form words or sentences in the application which they can then translate using the Watson Language Translator service.

# Authors

By Paul Van Eck

# Code

https://github.com/IBM/tensorflow-hangul-recognition

# Demo

N/A

# Video

To be Posted

# Overview

The following steps will be covered:
* Generating image data using free Hangul-supported fonts found online and elastic distortion.
* Converting images to TFRecords format to be used for input and training of the model.
* Training and saving the model.
* Using the saved model in a simple Android application.
* Connecting the Watson Language Translator service to translate the characters.


![](https://github.com/IBM/janusgraph-utils/blob/master/doc/source/images/architecture.png)
# Flow

The following steps will be covered:
* The user generates image data using free Hangul-supported fonts found online and elastic distortion.
* The user converts the images to TFRecords format to be used for input and training of the model.
* The user uses TensorFlow to train and save the model.
* The user uses the saved model to make a simple Android application.
* In the app, the user draws a Hangul character, and upon submission, the Tensorflow Android inference interface is used with the saved model to classify the character. 
* After a string of characters is formed, the user submits the Korean word(s) to the Watson Language Translator service API.
* The Watson Language Translator API returns the translation which is displayed in the app.

# Included components

* [Watson Language Translator](https://www.ibm.com/watson/services/language-translator/): service that converts text input in one language into a destination language for the end user using background from domain-specific models

# Featured technologies

* [TensorFlow](https://www.tensorflow.org/): An open-source software library for Machine Intelligence.
* [Android](https://developer.android.com/develop/index.html): An open-source mobile operation system based on the Linux kernel.

# Blog

To be Posted

# Links

* [Deep MNIST for Experts](https://www.tensorflow.org/get_started/mnist/pros): Tutorial for creating and training a convolutional neural network to recognize handwritten digits.