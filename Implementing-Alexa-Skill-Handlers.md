This page describes how to implement the server side logic that accepts recognized requests from alexa and returns back responses for Alexa to speak to the user. Its examples focus on the Java-based Speechlet SDK.

## How a skill back end works

As shown in the root README, all the logic that powers an Alexa custom skill lives on a server. You have several different options for setting up your skill back end. I've rated them from simplest to most-complicated to set up:

* AWS lambda function using Alexa SDK to help handle responses
* A server hosted on whatever you want that contains an endpoint that is implemented using the Alexa SDK to help handle responses
* A server hosted on whatever you want that contains an endpoint that complies with the ASK JSON Request/Response Schema

### AWS Lambda function with SDK

This is very easy to set up because:
* You don't need to worry about setting up a whole web server framework just for one endpoint
* You can hook up your lambda function with the Alexa developer console directly, no need to know the public URL.

### Custom Hosted Solution with SDK

You can host a web service on your own terms. As long as your exposed endpoint to Alexa parses requests and the Alexa SDK for your chosen programming language and creates responses with it everything should work.

### Custom Hosted Solution with No SDK

If you choose to host a custom server that does not use the SDK to parse requests and generate responses, your API endpoint will need to comply with the Custom Skill JSON Interface [JSON Interface](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-interface-reference)

## Structure of a Speechlet Requests and Responses

The best way to understand how the Speechlet classes work is to read the samples in the [Hello World Sample](https://github.com/amzn/alexa-skills-kit-java/tree/master/samples/src/main/java/helloworld) from Amazon. This guide aims to simply explain some high level concepts of Speechlet classes written using the Alexa SDK.

### Types of Requests

There are three types of requests your Speechlet will need to handle. In the Java SDK they correspond to 3 methods to override:

1. Launch Request (Java: onLaunch)
2. Intent Request (Java: onIntent)
3. Session End (Java: onSessionEnded)


_Launch Requests_ occur when a User opens your app without a specific Intent. This usually takes the form of 'Alex open Greeter'. Your Speechlet needs to return a response that explains what a User can do with the skill. This should be a similar response to the one from handling the 'AMAZON.HelpIntent'


_Intent Requests_ occur when Alexa recognizes one of your Intents. Your speechlet is given the name of the Intent it recognized and the values of each slot in the intent.


_Session End Requests_ occur when one of your responses include the the 'shouldEndSession' flag. Your skill does not get to return a spoken response here, it only receives this request so it can do any clean up for the session.

### Types of Responses

The SDK provides two classifications of responses - _Ask_ responses and _Tell_ responses.


_Ask_ responses indicate that the skill is asking the user a follow up question and expects a response. They can be created with (Java: [SpeechletResponse.newAskResponse](https://developer.amazon.com/public/binaries/content/assets/javadoc/ask-java-library-3/com/amazon/speech/speechlet/speechletresponse.html#method_summary)) It contains these parts:
* OutputSpeech - the speech text that will be spoken to the User to provoke a response
* Reprompt - the speech text to be spoken to the User in the event that their response could not be mapped to an appropriate Intent
* Card - the information that will be displayed in the Alexa companion app (optional)

_Tell_ responses indicate that the skill has acknowledged the User's request and that no follow up information is needed. It automatically set the shouldEndSession flag to true. They can be created with (Java: [SpeechletResponse.newTellResponse](https://developer.amazon.com/public/binaries/content/assets/javadoc/ask-java-library-3/com/amazon/speech/speechlet/speechletresponse.html#method_summary)) It contains these parts:
* OutputSpeech - the speech text that will be spoken to the User.
* Card - the information that will be displayed in the Alexa companion app (optional)


### Handling State and Context

To be able to implement conversational interfaces and potentially customize responses based on the User, you need to be able to access the **context** of the request. Fortunately, the SDK provides two important pieces of information in each request sent to your Speechlet:
* The _Session_ object which can contain lightweight state
* The _User_ object


The _Session_ object acts as a key-value store. You can put lightweight data in it before you return a _Ask_ response, and the next request you receive will have that data in the Session object, as long as the session has not ended in the meantime. See (Java: [Session.setAttribute](https://developer.amazon.com/public/binaries/content/assets/javadoc/ask-java-library-3/com/amazon/speech/speechlet/Session.html#setAttribute(java.lang.String,%20java.lang.Object))


The _User_ object doesn't do much on its own but it does contain two important pieces of information. It contains a userid that uniquely identifies the User using that device. You could store this in a database to tailor future requests. It also contains an _accessToken_ which is used for linking your skill to a third party service.


The HistoryBuff example in the [Alexa Hello World Samples](https://github.com/amzn/alexa-skills-kit-java/tree/master/samples/src/main/java/helloworld) shows how to use state to maintain what date that user is looking at and the current page in results.

