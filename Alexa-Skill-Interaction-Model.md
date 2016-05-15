This page describes how to configure the structure of speech requests to Alexa. For details on how to implement the server-side logic that responds to those requests, please see [Implementing Alexa Skill Handlers](Implementing Alexa Skill Handlers)


## Establish Things a User can say

All of the things you can say to your Alexa Skill must boil down to a specific _Intent_. An _Intent_ is like one specific task that your skill can do like telling a joke or calling a taxi. In Alexa custom skills, _Intents_ are defined mainly by two files - the Intent Schema and the Sample Utterances file.

### Intent Schema

This is a JSON file that names all of the Intents for your skill and any _Slots_ each Intent may have. _Slots_ allow you to separate the structure of your utterance from the data-driven parts of it. You can think of them as an argument to your Intent. For example, you may want a skill that can respond to 'Set an alarm at 3pm' but you wouldn't want to have to define every possible time. So we can put a _Slot_ of type 'Time'. The structure might look like this:

	{
	  "intents": [
		{
		  "intent": "SetAlarm",
		  "slots": [
			{
			  "name": "Time",
			  "type": "AMAZON.TIME"
			}
		  ]
		},
		{
		  "intent": "SetAlarmRingTone",
		  "slots": [
			{
			  "name": "RingTone",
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

Note that you don't need to define a list of inputs for Amazon's build-in slot types. Also, there may be situations where you don't know all the possible things a User could ask for up front, such as trying to play a movie. In this case you can use the special slot type "LITERAL" which will cause the full unconverted text to be sent to your skill. Using the LITERAL slot type requires passing some examples in the sample utterance such as 

	WatchVideo play Season {SeasonNum} Episode {EpisodeNum} of {Shawshank Redemption|MediaName}
	WatchVideo play Season {SeasonNum} Episode {EpisodeNum} of {The Dark Knight|MediaName}
	WatchVideo play Season {SeasonNum} Episode {EpisodeNum} of {The Walking Dead|MediaName}
	WatchVideo play Season {SeasonNum} Episode {EpisodeNum} of {sherlock|MediaName}

See this page for more guideliens about using LITERAL [https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-interaction-model-reference#LITERAL Slot Type Reference](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-interaction-model-reference#LITERAL Slot Type Reference)

### Sample Utterances

The Sample Utterances file is used by Alexa to map things that a User says onto one of your specific Intents. 

Each line has the name of the Intent on the left and the spoken phrase on the right, separated by tabs or spaces:

	SetAlarm set alarm for {Time}
	SetAlarm wake me up at {Time}
	SetAlarmRingTone wake me up with {RingTone}
	GetLuckyNumbers what are my lucky numbers today?

Setting up this file is very difficult and requires a lot of experimentation and tuning. But in general, the more sample speeches you have for a given Intent, the easier it will be for Alexa to recognize it.

For more information on setting up the Intent Schema, Slots and Sample Utterances, please see [https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface)

## Handle Context or Follow - up

## Best Practices - Handling Built-in Intents