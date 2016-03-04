CircleFlow is a lightweight flow library for Android.

## Node Types
* [Action Nodes](Action-Nodes)
* [Control Nodes](Control-Nodes)
* [Signal](Signal)

## Flow Definition
In order to create a flow diagram, we provide an interface called ```FlowDefinition```.

## Flow Execution
```FlowEngine``` is an interface regarding the flow execution. You can get it via ```CircleFlow.getEngine()```.

Execution a flow:
```
CircleFlow.getEngine().executeFlow();
```

## Flow Service
* Android Service
* Lifecycle Service
* Signal Service

## Sample
https://github.com/mocircle/circleflow-android/tree/master/flowsample