# Communication with ROS
We have developed a packetized serial communication protocol to communicate between the Papilio One 500K and ROS. A packetized serial message is a string of bytes (8 bits, ie. ones or zeros), each byte having a special meaning that is dependent on its order in the message. We'll go through each byte in a message and talk about what they mean.

## A Quick Note on Number Representations
Computers speak using ones and zeros. Thus, everything must be constructed using collections of ones and zeros. To represent the decimal (base 10) number 83 on a computer, we must use seven "bits" to store 101001, which is the same number in binary. Now, on a computer, we often group eight bits together and call that a byte. So, 83 in decimal would be represented by the byte 0101001.

Sometimes it is convenient to represent a number using hexadecimal numbers (base 16). If we split an eight bit (one byte) number in half, then we have two four bit numbers. Four bits can take on the values 0 through 15 in decimal, which can be conveniently represented by a single character (`0`-`F`) in hexadecimal! In this way, we can represent a whole byte with two hexadecimal numbers.

This can all get very confusing. `110` is a valid binary, decimal, and hexadecimal number. However, it is a different number in each of those bases! So, in order to distinguish which base we are using we prepend the number with one of the following prefix codes: `0b`, `0d`, and `0x` to mean binary, decimal, and hexadecimal respectively.

For example, if we want to define eight logic bits as 1,0,1,0,1,0,1,0, we can write `0b10101010`, `0d170`, or `0xAA`. Each representation has its advantages and disadvantages. Binary most closely represents what is happening on a digital logic level. However, it is cumbersome to write and read. Decimal is the system that is most commonly used outside digital logic and is the easiest to process in the brains of the uninitiated. However, it really doesn't make sense as a way to talk about bytes. 0-255? Seems pretty arbitrary, right? Finally, hexadecimal is a concise way to talk about computer bytes. However, at a glance `0xE3` doesn't have much physical relevance in many people's heads, whereas `0d227` does.

## Packetized Serial Message Explained

### Start Bytes
The first two bytes are the start bytes. They are a way of saying, "Hey! This is the start of a message!" They have been arbitrarily assigned the values `0xAA 0xA0`.

### Length Byte
The length byte will be an integer that represents the number of data bits, which we will talk about later. Since this is only one byte, or eight bits, the options are 0d0-0d255.

### Message ID Byte
The message ID will be a number between `0d0`-`0d255` that will represent a row in Table 1. This table tells us what the message is about, be it forward and angular velocity, or encoder counts. The table will also tell you how to interpret the data bytes that follow.

Message ID | Message Description | Number of Bytes | Byte Interpretation
--- | --- | --- | ---
0x00 | Error Code | 1 | Bit array with each bit representing a different error.
0x01 | v and w | 4 | The first two and second two bytes combined form a 16 bit representation of the forward and angular velocities, respectively.

### Data Bytes
There will be n data bytes where n is the value passed in the length byte. These values will each be `0d0`-`0d255` and Table 1 will help you interpret these values. Examples include anything from a simple bit array to eight bytes that when pieced together make up a 64 bit signed integer.

### Check Sum Byte
The check sum is formed by applying a simple algorithm to the message to form a single byte and adding the resultant byte to the end of the message. On the other end, the same algorithm can be applied to the message. If the result matches the check sum byte sent with the message, then that reduces the likelihood that the message was corrupted during transmission.

There are many check sum algorithms. But, we have decided on the following: Sum all bytes modulo 256 (i.e. `0d255+0d1=0d0`) and bitwise AND them with `0b01111111`.
```
((Start1+Start2+Length+ID+Data) mod 0d256) & 0b01111111
```

### End Byte
We add one final byte because Charles said so. That byte will always be `0xOD`.

## Examples
### ROS tells the FPGA to go 1m/s in reverse with an angular velocity of 0.5 radians/s
***Start Bytes:***
`0xAA 0xA0`, as always.

***Length:***

***Message ID:***

***Data:***

***Check Sum:***

***End Byte:***
`0x0D`, as always.