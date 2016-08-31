# Introduction

This page discusses building a client application that calls the Google Speech API. For the purposes of this project, I have used v1beta1. 

# Setup

To begin with you will need to clone this Google samples project for the Speech API from here: https://github.com/GoogleCloudPlatform/java-docs-samples/tree/master/speech/grpc

The most important steps to getting this working for me have been not using the out of the box StreamingRecognizeClient class, which was not setup for what I wanted, so i created my own.

The project requires building via Maven as per the instructions to a JAR that must be referenced by this project on the CLASSPATH.

Furthermore, don't forget the pre-requisite for adding the google credentials as an environment variable. If you want to run the unit tests in Eclipse, then you need to:

1. Set the environment variable GOOGLE_APPLICATION_CREDENTIALS=/path/to/your/credentials-key.json in the Eclipse Run Configurations -> Environment Tab
2. Put the jar created by the Google project build on the CLASSPATH in your Eclipse project.

One of my next steps is to build this dependency into my Maven and build it on the fly.