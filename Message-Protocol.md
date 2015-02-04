# DSRC Message protocol:

This protocol defines the two types of messages:
1. Monitor-Car: Message transmitted between monitor unit and car unit.
1. Car-Car: Message transmitted between car units.

All the message are in JSON format.
The Monitor-Car messages should be under “monitor_car” header.
{
“monitor_car”:{
“source”: “<car_id>” or “monitor”, #Where is the message from
“dest”: “<car_id>” or “Monitor”, #Where does the message go
......
}
}

All the Car-Car messages should be under “car_car” attribute.
{
“car_car”:{
“source”: “<car_id>”, #Where is the message from
“dest”: “<car_id>”, #Where does the message go
......
}
}

Monitor_Car Type:

Monitor Unit to Car unit

This section defines the message from Monitor Unit to Car unit. It includes the following subsections: Car settings, Car commands and batch processing.

Car settings:

A monitor unit can configure the car unit by sending the car settings message.
{
“monitor_car”:{
......
“settings”:{
“content”:”to_safe_mode”, “to_full_mode”, ”restart” ...... ,
“args”:[
......
]
}
}
}

Car commands:

A monitor unit can send a command message to car unit. See the format below:
{
“monitor_car”:{
......
“command”:{
“content”:”to_safe_mode”, “to_full_mode”,”restart” ...... ,
“args”:[
......
]
}
}
}
Batch processing:

A car unit can process a series of jobs on iRobot without manual intervention. The batch processing message is under “Batch” header
{
“monitor_car”:{
......
“batch”:{
“content”:”start”, “end” or “job”
......
}
}
}
To send a batch script from the monitor unit to a car unit, a series messages will be sent.
First of all, to start the batch processing messages transmission, a “start message” have to be sent. In the message, the “content” attribute is assigned “start” as value.
The following messages are the job messages. The format is presented below:

{
“monitor_car”:{
......
“batch”:{
“content”:“job”
“job”:{
“action”:”forward”, “backward”, “pause” ......
“arg1”:<value>
“arg2”:<value>
“time”:<value>
}
}
}
}

To end the batch message transmission, an “end message” have to be sent, which means the “content” value should be “end” in the “batch” section.