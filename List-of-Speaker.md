# List of Speaker

The list of speakers is a component made of two lists with a timer. One list is for an active spokesperson the other is for people asking questions etc.

In for this guide we are using the namespaces ```MUNity.Extensions.ListOfSpeakers``` and ```MUNity.Models.ListOfSpeakers```.


### Create a new List of Speakers:

```C#
var myListOfSpeakers = new ListOfSpeakers();
myListOfSpeakers.SpeakerTime = new TimeSpan(0,0,1,0);   // Set the Speaker time to 1 Minute
myListOfSpeakers.QuestionTime = new TimeSpan(0,0,0,30); // Set the timefor questions to 30 seconds.
```


### Adding a new Speaker to the List

```C#
var addedSpeakerObject = myListOfSpeakers.AddSpeaker("Displayname");
```

This speaker will now be inside the Speakers list. To set it as the current speaker you need to call NextSpeaker().

### Get list of waiting speakers

```C#
var waitng = myListOfSpeakers.Speakers;
```

### Next Speaker

```C#
myListOfSpeakers.NextSpeaker();
```
This pushes the First entry in the List "Speakers" to the CurrentSpeaker and removes it from the List. If there is no entry in Speakers the CurrentSpeaker will be set to null. __This action will remove all Entries from this Questions list.__

### Start the Speaker

```C#
// This will always give the Speaker the full time.
myListOfSpeakers.StartSpeaker();
// or This will give the Speaker the full time if the last status was STOPPED.
myListOfSpeakers.ResumeSpeaker();
```

### Get the Remaining Speaker Time
```C#
var remainTime = myListOfSpeakers.RemainingSpeakerTime;
```

This will give you the Remaining Speaker time. If the list is stopped it will return the value of SpeakerTime.

> This Property is not changing on itself. If you want to implement a countdown etc. you need to create some sort of Timer, Task or Delay.

### Pause the current Speaker

```C#
myListOfSpeakers.PauseSpeaker();
```

### Add a question
```C#
var question = myListOfSpeakers.AddQuestion("Question 1");
```

