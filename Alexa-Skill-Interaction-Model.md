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

Some custom skills will only require the User to say one thing, which leads the Skill to do something, then acknowledge, which ends the conversation. More complicated skills will require a conversational interface where the skill needs to ask follow-up questions. The interaction model **does not** provide any way to specify which Intents make sense / are enabled based on the conversation scenario. It is a requirement of the skill **implementation** to recognize when a recognized intent doesn't make sense in the context and direct the user to clarify.

Here's an example from the Amazon hello-world skills sample. The HistoryBuff skill will ask for a date in hirstory and tell the User what events happened on that day in history. It asks the User if they want to go to the next day and the User can either confirm to go to the next day, or stop. The Sample utterances look like this:

	GetFirstEventIntent get events for {day}
	GetFirstEventIntent give me events for {day}
	GetFirstEventIntent what happened on {day}
	GetFirstEventIntent what happened
	GetFirstEventIntent {day}

	GetNextEventIntent yes
	GetNextEventIntent yup
	GetNextEventIntent sure
	GetNextEventIntent yes please

	AMAZON.StopIntent no
	AMAZON.StopIntent nope
	AMAZON.StopIntent no thanks
	AMAZON.StopIntent no thank you

You might wonder what happens when a user opens the skill for the first time and just says 'yes'. As stated, the interaction model does not control which Intents are enabled based on context. All Intents are always enabled. So the skill implementation will receive the GetNextEventIntent and it will need to recognize that no date has been given yet, and send a response like 'History buff works by getting events for one date, which date would you like to hear about?'.

The details of how this works is explained in [Implementing Alexa Skill Handlers](Implementing Alexa Skill Handlers)

## Best Practices - Handling Built-in Intents

Where possible, you should support handling Amazon's built-in intents such as 'AMAZON.YesIntent', 'AMAZON.StartOverIntent'. It provides several advantages:

* You don't have to (but you can for clarity) put any sample utterances for built-in intents
* You gain access to Amazon's robust and ever-improving recognition of these standard intents
* You don't need to worry about localization for these utterances
* Users will have an easier time with your skill since it will respond to commonplace phrases they use in other skills.

It's easy to add support for a built-in intent. Just add one to the Intent Schema:

	{
		{
		  "intent": "AMAZON.HelpIntent"
		},
		{
		  "intent": "AMAZON.StopIntent"
		},
		{
		  "intent": "AMAZON.CancelIntent"
		}
	  ]
	}