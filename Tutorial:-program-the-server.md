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
* although it should be already included by extending DataMessage or ActionMessage classes, add explicitly implements java.io.Serializable, org.dt.reflector.client.Reflectable (this is because GWT is fussy about it)
* add your data message classes into SerialServiceImpl, in the constructor:
```
public SerialServiceImpl(){
    //Register here all the parseable classes:
    ObjectParser.addClassType(DataMessage.class);
    ObjectParser.addClassType(MyDataMessage.class); <--- ADD YOUR CLASS HERE
```

