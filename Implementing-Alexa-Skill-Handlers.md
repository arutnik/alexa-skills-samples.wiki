This page describes how to implement the server side logic that accepts recognized requests from alexa and returns back responses for Alexa to speak to the user. Its examples focus on the Java-based Speechlet SDK.

## How a skill back end works

As shown in the root README, all the logic that powers an Alexa custom skill lives on a server. You have several different options for setting up your skill back end. I've rated them from simplest to most-complicated to set up:

* AWS lambda function using Alexa SDK to help handle responses
* A server hosted on whatever you want that contains an endpoint that is implemented using the Alexa SDK to help handle responses
* A server hosted on whatever you want that contains an endpoint that complies with the ASK JSON Request/Response Schema


### Custom Hosted Solution with No SDK

If you choose to host a custom server that does not use the SDK to parse requests and generate responses, your API endpoint will need to comply with the Custom Skill JSON Interface (JSON Interface)[https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-interface-reference]