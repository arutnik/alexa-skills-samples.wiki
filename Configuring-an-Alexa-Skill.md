This page describes how to configure the structure of speech requests to Alexa. For details on how to implement the server-side logic that responds to those requests, please see [Implementing Alexa Skill Handlers](Implementing Alexa Skill Handlers)


## Establish Things a User can say

All of the things you can say to your Alexa Skill must boil down to a specific _Intent_. An _Intent_ is like one specific task that your skill can do like telling a joke or calling a taxi. In Alexa custom skills, _Intents_ are defined mainly by two files - the Intent Schema and the Sample Utterances file.

### Intent Schema

This is a JSON file that names all of the Intents for your skill and any _Slots_ each Intent may have. _Slots_ allow you to separate the structure of your utterance from the data-driven parts of it. For example, you may want a skill that can respond to 'Set an alarm at 3pm' but you wouldn't want to have to define every possible time. So we can put a _Slot_ of type 'Time'. The structure might look like this:

	{
	  "intents": [
		{
		  "intent": "SetAlarm",
		  "slots": [
			{
			  "name": "time",
			  "type": "AMAZON.TIME"
			}
		  ]
		},
		{
		  "intent": "SetAlarmRingTone",
		  "slots": [
			{
			  "name": "time",
			  "type": "MyRingtone"
			}
		  ]
		},
		{
		  "intent": "GetLuckyNumbers"
		}
	  ]
	}

Notice that an Intent may have no slots, slots of a built-in Amazon type, or from your own custom slot type. If your skill defines custom slot types, you can declare them in a separate file, that way more than one Intent can share the custom slot type. The file for 'MyRingTone' might look like:


	Loud Ring
	Quacking Duck
	Rooster

### Sample Utterances


For more information on setting up the Intent Schema, Slots and Sample Utterances, please see [https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface)

## Handle Context or Follow - up