# Error-Tolerant Message Parsing from a MIDI ByteStream
 
**Caveat:** _we will not handle system exclusive messages, for simplicity_

We'll assume we have a buffer from which we can get bytes using the methods `inputBuffer.get()` and `inputBuffer.peek()` Getting a byte removes it from the buffer, so next time it is called you'll get the next available byte, while peeking just reads it but does not remove it. For now, we'll think of this buffer as a stream, so we don't need to worry about waiting for the buffer to populate if it becomes empty. 

We'd like to read from this buffer and produce a stream of MIDI messages which we can then process further (e.g., filtering some messages, modifying certain kinds of messages, etc.). There are three main obstructions to this:
* MIDI messages have variable lengths, so we cannot just read off a fixed number of bytes every time into an array of messages.
* Realtime system messages (which are a single byte long) can interrupt any message at any time, so we cannot know how many bytes we need to read from the buffer before the message we'll get to the end of the message, even if we know how long the message is.
* Some MIDI messages can be sent in what is known as "running status" mode, which means the header (status byte) of the message can be omitted if it is the same as that of the previous non-realtime message.   

To avoid going into the technical details of how MIDI messages are encoded on a bit level, we'll suppose we have already written some helper functions.

* `numDataBytes(char headerInQuestion)` returns the number of data bytes we expect to make up the rest of the message after the status byte (header). 
* `isHeader(char byteInQuestion)` tells us if a byte is a header. Returns _true_ if it is the header of a non-realtime message, and _false_ if it is a realtime message or a data (non-header) byte. 
* `isRealtime(char byteInQuestion)` tells us whether a byte is a realtime message. 
* `isChannelMessage(char headerInQuestion)` tells us whether the status byte (header) belongs to a channel message or not (as opposed to a system message).

Recall, we are assuming that our input stream does not have any system exclusive messages (which can be arbitrarily long). With this assumption, every MIDI message has _at most_ two data bytes. So we can represent MIDI messages with a structure like this:
```C
struct message {
  char header;
  char data[2];
  char numDataBytes;
  bool channelMessage;
}
```
The boolean `channel message` lets us know whether it is a channel message or a system message. Only channel messages can take advantage of running status, so it is useful to have this around, even if we could in principle compute it from the header. We might be wasting a few bits here by keeping around spots for data bytes that a message might not use, but many of the common non-realtime messages like Note On, Note Off, and Pitch Bend use two data bytes, so in practice the sacrifice of a few bytes of wasted memory is outweighed by the convenience of a uniform data structure for all messages. For realtime messages, since they always take up a single byte, and we are keeping them separate, we will just store them as `char`. 

The following code will take a MIDI input stream and output messages into two output streams: one for non-realtime MIDI messages, and one for realtime MIDI messages. We assume we have already constructed streams with put methods `messageBuffer.put(message m)` and `realtimeBuffer.put(char b)`.

```C
message tempMessage;
char dataBytesRemaining = 0;

while (true) { 
  if (isRealtime(inputBuffer.peek())) {

    realtimeBuffer.put(inputBuffer.get());

  } else if (isHeader(inputBuffer.peek())) {

     tempMessage.header = inputBuffer.get();
     tempMessage.numDataBytes = numDataBytes(tempMessage.header);
     tempMessage.channelMessage = isChannelMessage(tempMessage.header);
     dataBytesRemaining = tempMessage.numDataBytes;
     if (dataBytesRemaining == 0) {
       messageBuffer.put(tempMessage);
     }

  } else if (dataBytesRemaining > 0) {

    tempMessage.data[tempMessage.numDataBytes - dataBytesRemaining] = inputBuffer.get();
    dataBytesRemaining--;
    if (dataBytesRemaining == 0) {
      messageBuffer.put(tempMessage);
      dataBytesRemaining = tempMessage.numDataBytes;
    }

  } else {            // In this case we received an unexpected data byte!
                      // Something went wrong!
    inputBuffer.get(); // Throw away that data byte

  }
}
```
Notice that we don't have a special variable keeping track of whether running status is on or off. The reason for this is that `tempMessage.header` will remain from the last non-realtime status message we received, so the field will already be filled in for us when we receive new data bytes, and they will automatically be interpreted to be data bytes of a message of the running status.  
## Fault Tolerance 
In terms of fault tolerance, we have the following nice properties:
* If we miss a single byte (status or data), we will only drop the message the byte belongs to, and correct parsing will resume when the next non-realtime status byte received. 
* There is no possibility of overrunning array bounds or otherwise creating memory access errors.
* Nonsense messages might be generated if multiple bytes in a row from different messages are missed, but correct parsing will resume as soon as the next non-realtime status byte is received.
* The header of any message we might add to the message buffer will always be the header of some message we received, so negative effects of errors due to multiple missed bytes cannot propagate too far.

This is a result of good design choices on the part of the designers of the MIDI protocol. However, dropped messages can still be a problem. For example, if a Note On message is received, but the Note Off message is dropped, the note will be "stuck" on until that note is played again. For this reason, it is important to make sure that you design your entire code base to be non-blocking, so you don't run the risk of dropping messages. 
