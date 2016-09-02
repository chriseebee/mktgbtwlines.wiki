# Welcome

The future of technology resides, in the large part, in the discovery of new interactions. In the coming 30 years, anything that is not intensely interactive will be considered broken - Kevin Kelly

## Introduction

This project is a research activity to address the following hypothesis:

'By listening to what individuals (and the collective) say (in real worlds and in real situations), brands can learn more about their potential customers and what they are 'searching' for in life' 

The intention of this project is to create something that is useful and that can be open sourced, hence the reason for hosting on GitHub.

At present (for those reading and wondering), this project is public and I will accept pull requests if you are really interested, but this will be an exception as opposed to something I am anticipating managing.

The primary reason for that is that this project is starting out as a research piece of work for a course in marketing technology and should be my own work.

### What does success look like?

Actionable insight is gained from 'listening into' conversations of people in natural situations.

Actionable is defined as:

1. Ability to identify an 'intent' and 'product' from the spoken conversations
2. Ability to link the 'product' to a brand
3. Ability to abstract meaningful 'sentiment' or 'conversational context' from the time period in which the 'product' was discussed.
4. Ability to turn the data gained above into a marketing 'next step'


Fundamentally though success will be based around whether we can provide a service that adds value above and beyond the subject simply going to Google or even direct to Amazon.

So, the service will be scored by the subject on whether there are instances of ‘discovery intent’ that are raised which the subject either forgot or was not aware of in their speech, which when reminded of it has proven useful.

# Out of Scope

It will not be possible to:

1. Include true context on the subject such as that gained from a login state
2. Access to situational context such as location, diary, etc will not be included

# Approach

## Principles

1. Build the processing steps as a pipeline, with as much asynchronous activity passed on via threads and queue's. The main reason for this is that the audio recordings may need to happen continuously, but not be blocked by long running analysis processes in the background. There may be better ways, but for now this felt at least clean to me. I will revisit in the future.

## Steps

### Build a service that can listen into conversations in a room

The first element to this service is a microphone listener, which uses the standard Java sound interfaces to connect to the [TargetDataLine](https://docs.oracle.com/javase/8/docs/api/javax/sound/sampled/TargetDataLine.html). The microphone volume is monitored constantly for above ambient (set by a threshold) levels. When sound jumps above the threshold, then the audio recorder kicks in, recording a chunk of data from the [AudioInputStream](https://docs.oracle.com/javase/8/docs/api/javax/sound/sampled/AudioInputStream.html) into a byte buffer which is passed on a queue to the next stage in the pipeline.

### Identification

It would be nice to be able to recognise in a two adult household, who was speaking and respond accordingly to that. THIS IS NOT BUILT YET.

### Convert the speech audio to text

Using the byte array chunks passed to a thread for processing by Google Speech API v1. This service takes the binary audio and converts it to a piece of text. 

I also tested IBM Watson speech to text service via the Java SDK: https://github.com/watson-developer-cloud/java-sdk, but it was not as accurate as Google...

### NLP Pipeline

Once we have a chunk of text back from Google, i put that in another queue for pickup by the [Stanford NLP Core toolkit](http://stanfordnlp.github.io/CoreNLP/)

This is super neat to work with and it does the following jobs for me at the moment:

1. Breaks text into sentences
2. For each sentence, parses and applies the Parts of Speech tags which are really important.

#### Custom Named Entity Recognition (NER)

Initially i tried using the Stanford NER, even looking to train my own entity model, but this did not look like a good route forwards at this time. Instead, i have built a basic NER model based on lists of products and brands. It's rudimentary, but works for now. There's plenty of scope for improving this later.

If the sentence contains one or more nouns then these words/phrases are pushed through the NER model and if recognised, then the sentence is deemed interesting to us. At that point I gather a bit more information about the sentence:

#### Sentiment Analysis

Again, i looked at the Stanford Semantic annotator, but the quality of the output was not great, so i now have the service sending the sentences to the [IBM Alchemy Language - Sentiment API](https://www.ibm.com/watson/developercloud/alchemy-language/api/v1/#sentiment). 

The accuracy of this, based on a small number of tests is significantly better.

#### Intent Mapping (NOT YET IMPLEMENTED)

According to [ref-001], there are three types of searches:

1. Informational – searches performed to answer questions or learn something
2. Navigational – searches performed to locate a specific website
3. Transactional – searches performed to buy something

Traditionally (and according to this reference) transactional searches contain the keywords that show most commercial intent with words such as 'buy' or 'deal'

However, in this study, we are looking for more abstract commercial intents that identify the subject as being in the exploration or consideration phase, with words like:

- like
- want
- list
- wishlist
- 

There are also more detailed product keywords, including:

- Review
- Best
- Top 10
- Specific brand name ('Nike' or 'Toshiba')
- Specific product ('Macbook Pro' or 'Samsung Galaxy')
- Product category ('Wordpress hosting' or 'tennis shoes')
- Cheap
- Affordable
- Comparison


We would also look to include and respond to informational intents such as

- how to
- i'd really like
- I need

with focus being applied to those supported by adverbs like 'really'.


We shall look at lists of keywords to start with, such as: 

- http://nichehacks.com/buyer-keywords-list/

Whilst the code is the primary output of this work, a theoretical model for identification of 'discovery intent' in natural language will be documented that could help others, independent of this implementation.



### Context (FUTURE ENHANCEMENT)

Why is the person in need of something? 

Are they going on holiday or have a birthday coming up? 

In order to extract this, purely from speech will be difficult, but we will see what we can extract by using keywords temporally linked to intent to refine our understanding.

### Identify shopping opportunities and other demands/needs (FUTURE ENHANCEMENT)

The trick to making this work will be the ability to identify demand where explicit requests for something have not been made. Reading between the lines early in an exploratory phase of a subject is the goal here.

### Find Products (FUTURE ENHANCEMENT)

I will integrate with Indix to find products that could meet the demand identified and return that to the subjects



# References

1. ref-001: http://www.wordstream.com/blog/ws/2014/06/30/commercial-intent-keywords




# Plan

TBC

# User Stories

I will collect user stories in BDD style and code against these

# Training data

I will likely need training data to help any model work. Need to think about how I get that.