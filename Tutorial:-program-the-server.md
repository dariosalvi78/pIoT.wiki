# Tutorial: program the server

## Introduction

the piot server is...

## Setup the environment

download Eclipse
download repo
import project

## Code your messages

Messages that are exchanged between nodes and the server have to be modelled in Java classes.
This basically means that every struct you define in your Arduino sketches as a message, then mapped to a Json message, has to be also represented as a Java class.

There is a set of rules that you have to follow in order for the web interface to be able to render your objects without having you to implement the view.
Unfortunately this is the price you have to pay for it, but in the end the rules are quite simple to follow.

* put into pIoT.shared.messages package
* for all data messages extend class DataMessage
* for all actions extend class ActionMessage
* make sure is has a public constructor with no arguments
* create getters and setters for all properties, Java bean style
* in subclasses of ActionMessage you have to override the getExample() method
* do not created nested types, always declare classes separately
* if you include extra classes in your message, make sure these implement Serializable and Reflectable
* do not use arrays, use some implementation of List instead (e.g. ArrayList)
* when importing other types, make sure they are serializable
* add your data message classes into SerialServiceImpl, in the constructor:
```
public SerialServiceImpl(){
    //Register here all the parseable classes:
    ObjectParser.addClassType(DataMessage.class);
    ObjectParser.addClassType(MyDataMessage.class); <--- ADD YOUR CLASS HERE
```
* add your action message examples into ActionsServiceImpl, in the getActionMessageExamples() mehtod
```
@Override
public ArrayList<ActionMessage> getActionMessageExamples() {
	ArrayList<ActionMessage> examples = new ArrayList<ActionMessage>();
	//ADD HERE EXAMPLES
	examples.add(MyActionMessage.getExample());  <--- ADD YOUR EXAMPLE HERE

	return examples;
}
```