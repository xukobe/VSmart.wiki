# DSRC Message protocol:

This protocol defines the two types of messages:

1. Monitor-Car: Message transmitted between monitor unit and car unit.
2. Car-Car: Message transmitted between car units.

All the message are in JSON format.

The Monitor-Car messages should be under "monitor_car" header.
```json
{
    "source": "<car_id> or monitor",
    "destination": "<car_id> or Monitor",
    "type": "monitor_car"
}
```

All the Car-Car messages should be under "car_car" attribute.
```json
{
    "source": "<car_id>",
    "destition": "<car_id>",
    "type": "car_car"
}
```

## Monitor_Car Type:

###Monitor Unit to Car unit

This section defines the message from Monitor Unit to Car unit. It includes the following subsections: Car settings, Car commands and batch processing.

####Car settings:

A monitor unit can configure the car unit by sending the car settings message.
```json
{
    "monitor_car": {
        "settings": [
            {
                "name": "style",
                "value": "follow, lead, free"
            }
        ]
    }
}
```

####Car commands:

A monitor unit can send a command message to car unit. See the format below:
```json
{
    "monitor_car": {
        "command": {
            "name": "safe_mode,full_mode,restart......",
            "args": []
        }
    }
}
```

####Batch processing:

A car unit can process a series of jobs on iRobot without manual intervention. The batch processing message is under "Batch" header
```json
{
    "monitor_car": {
        "batch": {
            "flow": "start,end or job"
        }
    }
}
```
To send a batch script from the monitor unit to a car unit, a series messages will be sent.
First of all, to start the batch processing messages transmission, a "start message" have to be sent. In the message, the "content" attribute is assigned "start" as value.
The following messages are the job messages. The format is presented below:
```json
{
    "monitor_car": {
        "batch": {
            "flow": "job",
            "job": {
                "action":{
                    "name": "go,pause......",
                    "arg1": "<value>",
                    "arg2": "<value>"
                },
                "time": "<value>"
            }
        }
    }
}
```
To end the batch message transmission, an "end message" have to be sent, which means the "content" value should be "end" in the "batch" section.

###Car Unit to Monitor Unit

## Car_Car Type
This section defines the message initiated by the car unit. A car can tell another car or all cars about its car information
```json
{
    "car_car": {
        "action":{
            "name": "go,pause......",
            "arg1": "<value>",
            "arg2": "<value>"
        },
        "coor":{
            "x": "<value>",
            "y": "<value>",
            "radian":"<value>"
        }
    }
}
```