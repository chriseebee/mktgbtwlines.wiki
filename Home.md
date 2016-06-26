# Welcome

The future of technology resides, in the large part, in the discovery of new interactions. In the coming 30 years, anything that is not intensely interactive will be considered broken - Kevin Kelly

## Introduction

This project is a research activity to address the following hypothesis:

'By listening to what individuals (and the collective) say (in real worlds and in real situations), brands can learn more about their potential customers and what they are 'searching' for in life' 

### What does success look like?

Actionable insight is gained from 'listening into' conversations of people in natural situations.

Actionable is defined as:

1. Ability to identify an 'intent' and 'product' from the spoken conversations
2. Ability to link the 'product' to a brand
3. Ability to abstract meaningful 'sentiment' or 'conversational context' from the time period in which the 'product' was discussed.
4. Ability to turn the data gained above into a marketing 'next step'




# Approach

## Steps

### Build a service that can listen into conversations in a room

This will be undertaken using a Raspberry Pi, with a sensitive microphone. A service will record from the microphone into flac files or similar for streaming


### Translate it to text

The files created from the inbound mic will be streamed to IBM Watson speech to text service via the Java SDK:

https://github.com/watson-developer-cloud/java-sdk

This service will translate the speech into text.


### Run through an intent and subject mapper

I will use a library like the following to parse the text into meaningful structure:

- https://github.com/stanfordnlp/CoreNLP
- https://opennlp.apache.org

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

### Brand and product identification.

### Identify shopping opportunities and other demands/needs

### Find Products

I will integrate with Indix to find products that could meet the demand identified and return that to the subjects



# References

1. ref-001: http://www.wordstream.com/blog/ws/2014/06/30/commercial-intent-keywords