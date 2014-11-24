## Communication with ROS
We have developed a packetized serial communication protocol to communicate between the Papilio One 500K and ROS. A packetized serial message is a string of bytes (8 bits, ie. ones or zeros), each byte having a special meaning that is dependent on its order in the message. We'll go through each byte in a message and talk about what they mean.

### Start Bytes
The first two bytes are the start bytes. They are a way of saying, "Hey! This is the start of a message!" They will always look like this:

Binary - `0b10101010 0b10100000`

Decimal - `0d170 0d160`

Hexadecimal - `0xAA 0xA0`

### Length Byte
The length byte will be an integer that represents the number of data bits, which we will talk about later. Since this is only one byte, or eight bits, the options are 0d0-0d255.

### Message ID Byte
The message ID will be a number between `0d0`-`0d255` that will represent a row in Table 1. This table tells us what the message is about, be it forward and angular velocity, or encoder counts. The table will also tell you how to interpret the data bytes that follow.
***Insert Table 1***

### Data Bytes
There will be n data bytes where n is the value passed in the length byte. These values will each be `0d0`-`0d255` and Table 1 will help you interpret these values. Examples include anything from a simple bit array to eight bytes that when pieced together make up a 64 bit signed integer.

### Check Sum Byte
The check sum is formed by applying a simple algorithm to the message to form a single byte and adding the resultant byte to the end of the message. On the other end, the same algorithm can be applied to the message. If the result matches the check sum byte sent with the message, then that reduces the likelihood that the message was corrupted during transmission.

There are many check sum algorithms. But, we have decided on the following: Sum all bytes modulo 256 (i.e. `0d255+0d1=0d0`) and bitwise AND them with `0b01111111`.
```
`((Start1+Start2+Length+ID+Data) mod 0d256) & 0b01111111`
```

### End Byte
We add one final byte because Charles said so. That byte will always be `0xOD`.