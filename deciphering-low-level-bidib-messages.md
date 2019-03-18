Regarding the error messages, you first have to check the message type,
then you can check its encoding in the bidib doc. For finding out the
message type, you must know the general structure of a message (
http://bidib.org/protokoll/bidib_general_e.html - under 3. Protocol
Description). When you got the byte, that describes the message type,
you have to check bidib_messages.h (
https://github.com/uniba-swt/libbidib/blob/master/include/definitions/bidib_messages.h
) for the name of the message type. Then you have to check the bidib
doc for the respective message, where its encoding is defined. Seems
like your error messages are of type 0xb8.


When we have the servo connected to address 0x0a and send the command
0x01 for the “normal” state, we get the following error message:
Nov  7 18:54:40 raspberrypi bidib: SWTbahn error message queue: 0x09
0x01 0x00 0x0f 0xb8 0x0a 0x01 0x02 0x80 0x06

I had a look at the log files and it seems like this isn't a bug in
libbidib. In line 491 of the log file one can see the single bytes of
the BM_ADDRESS message, which lead to the log messages that train cargo
entered segment 6:
	- 0xa3: message type (BM_ADDRESS)
	- 0x06: segment number
	- 0x02 and 0x00: first train address
	- 0x01 and 0x80: second train address
So there are really both addresses reported by the BiDiB system.
