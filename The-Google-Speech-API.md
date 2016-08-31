# Introduction

This page discusses building a client application that calls the Google Speech API. For the purposes of this project, I have used v1beta1. 

# Setup

To begin with you will need to clone this Google samples project for the Speech API from here: https://github.com/GoogleCloudPlatform/java-docs-samples/tree/master/speech/grpc

The most important steps to getting this working for me have been not using the out of the box StreamingRecognizeClient class, which was not setup for what I wanted, so i created my own.

The project requires building via Maven as per the instructions to a JAR that must be referenced by my custom client on the CLASSPATH.

