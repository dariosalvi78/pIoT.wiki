# Tutorial: program the server

## Introduction

the piot server is...

## Setup the environment

download Eclipse
download repo
import project

## Code your messages

* put into pIoT.shared.messages package
* for all data messages extend class DataMessage
* for all actions extend class ActionMessage
* make sure is has a public constructor with no arguments
* do not created nested types, always declare classes separately
* do not use arrays, use some implementation of List instead (e.g. ArrayList)
* when importing other types, make sure they are serializable
* add your data message classes into SerialServiceImpl, in the constructor:
```
public SerialServiceImpl(){
    //Register here all the parseable classes:
    ObjectParser.addClassType(DataMessage.class);
    ObjectParser.addClassType(MyDataMessage.class); <--- ADD YOUR CLASS HERE
```

