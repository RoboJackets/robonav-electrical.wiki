This wiki outlines the use of the [`nanopb`](https://github.com/nanopb/nanopb) protocol buffer (protobuf) implementation.

## Background

### What are Protobufs?
From the [Google developer page](https://developers.google.com/protocol-buffers/) on protobufs: 
> Protocol buffers are Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data – think XML, but smaller, faster, and simpler.

### What is [`nanopb`](https://github.com/nanopb/nanopb)?
From the [nanopb github readme](https://github.com/nanopb/nanopb): 
> Nanopb is a small code-size Protocol Buffers implementation in ansi C. It is especially suitable for use in microcontrollers, but fits any memory restricted system.

## Implementation

### Defining a protobuf: 
The definition of `nanopb` protobufs is exactly the same as with Google protobufs. In general, protobufs are stored in '.proto' files. Within the file, you add a _message_ for every protobuf you wish to define. Then, you simply specify a name and a type for each field you define. The format is very similar to the creation of `struct`s in C/C++:

```C++
/* 
IGVC protobuf definition: motorboard/mbed-firmware/mbed-libs/nanopb_igvc/igvc/igvc.proto
*/

syntax = "proto2";

/* ResponseMessage filled out by mbed (server) and sent to the ros node (client) */
message ResponseMessage {
    optional float p_l = 1;
    optional float p_r = 2;
    optional float i_l = 3;
    optional float i_r = 4;
    optional float d_l = 5;
    optional float d_r = 6;

    optional float speed_l = 7;
    optional float speed_r = 8;
    optional float dt_sec = 9;

    optional float voltage = 10;
    optional bool estop = 11;
}
```
The integer indices on the right hand side of each field identify the unique "tag" that field uses in the binary encoding.

For the sake of organization, protobuf definitions for igvc-electrical are stored in: `motorboard/mbed-firmware/mbed-libs/nanopb_igvc/igvc`

More information regarding the definition of protobufs can be found directly on [Google's C++ protobuf tutorial](https://developers.google.com/protocol-buffers/docs/cpptutorial).

### Compiling the protobuf
`nanopb` allows for a lightweights implementation of protobufs by pre-compiling the .proto files. This is done using a regular makefile and the `make` command. The Makefile for our 'igvc.proto' definition shown above is located in the same directory as the file itself:

```txt
# motorboard/mbed-firmware/mbed-libs/nanopb_igvc/igvc/Makefile
# Include the nanopb provided Makefile rules
include ../extra/nanopb.mk

# Compiler flags to enable all warnings & debug info
CFLAGS = -Wall -Werror -g -O0
CFLAGS += -I$(NANOPB_DIR)

# C source code files that are required
CSRC += igvc.pb.c                # The compiled protocol definition
CSRC += $(NANOPB_DIR)/pb_encode.c  # The nanopb encoder
CSRC += $(NANOPB_DIR)/pb_decode.c  # The nanopb decoder
CSRC += $(NANOPB_DIR)/pb_common.c  # The nanopb common parts

# Build rule for the protocol
igvc.pb.c: igvc.proto
	$(PROTOC) $(PROTOC_OPTS) --nanopb_out=. igvc.proto
```

On Linux machines, you simply have to type `make` in order to compile the protobuf definition.

### Using the protobuf
To make use of the protobuf as well as `nanopb`'s encoding/decoding capabilities, 4 header files must be included:

```C++
#include <pb_encode.h>
#include <pb_decode.h>
#include <pb_common.h>
#include "igvc.pb.h" // compiled .proto pb definition
```
#### Loading a buffer's contents onto a protobuf
An empty protobuf message can be initialize using the default `_init_zero` message:

```C++
/* protobuf message to hold request from client */
RequestMessage request = RequestMessage_init_zero;
```

This message's fields can then be filled with the ethernet buffer's data by first creating a stream that reads from the buffer, and then decoding the message:

```C++
/* Create a stream that reads from the buffer. */
pb_istream_t istream = pb_istream_from_buffer(reinterpret_cast<uint8_t*>(buffer), n);

/* decode the message */
istatus = pb_decode(&istream, RequestMessage_fields, &request);
```

At this point, the protobuf's fields can be accessed with the same syntax as for `struct`s. Note, however, that to ensure as lightweight a message as possible, _the protobuf assigns an addition boolean to each field that signals whether or not that field contains a value_. i.e. for our above message, 11 additional boolean fields are created (`has_p_l`, `has_p_r`, `has_i_l`, ...). As such, it is often necessary to check that boolean field before accessing the protobuf's contents:

```C++
/* request contains PID values */
    if (req.has_p_l)
    {
        P_l = req.p_l;
        P_r = req.p_r;
        D_l = req.d_l;
        D_r = req.d_r;
        I_l = req.i_l;
        I_r = req.i_r;
    }
    /* request contains motor velocities */
    if (req.has_speed_l)
    {
        desiredSpeedL = req.speed_l;
        desiredSpeedR = req.speed_r;
    }
```

#### Encoding a protobuf into a buffer
Defining a protobuf message and encoding into a buffer for ethernet communication is relatively simple. First, we initialize an empty protobuf message and the buffer that it will be encoded into: 

```C++
/* protocol buffer to hold response message */
ResponseMessage response = ResponseMessage_init_zero;

/* This is the buffer where we will store the response message. */
uint8_t responsebuffer[256];
size_t response_length;
bool ostatus;
```

Then, we create a stream which will encode the protobuf's contents into the buffer:

```C++
/* Create a stream that will write to our buffer. */
pb_ostream_t ostream = pb_ostream_from_buffer(responsebuffer, sizeof(responsebuffer));
```

We then assign values to the protobuf's fields. Notice, again, how we denote whether or not each field will contain a value by assigning a boolean value to the field's corresponding `has_<field>` variable:

```C++
/* Fill in the message fields */
response.has_p_l     = true;
response.has_p_r     = true;
response.has_i_l     = true;
response.has_i_r     = true;
response.has_d_l     = true;
response.has_d_r     = true;
response.has_speed_l = true;
response.has_speed_r = true;
response.has_dt_sec  = true;
response.has_voltage = true;
response.has_estop   = true;

response.p_l     = static_cast<float>(P_l);
response.p_r     = static_cast<float>(P_r);
response.i_l     = static_cast<float>(I_l);
response.i_r     = static_cast<float>(I_r);
response.d_l     = static_cast<float>(D_l);
response.d_r     = static_cast<float>(D_r);
response.speed_l = static_cast<float>(actualSpeedL);
response.speed_r = static_cast<float>(actualSpeedR);
response.dt_sec  = static_cast<float>(dT_sec);
response.voltage = static_cast<float>(battery.read() * 3.3 * 521 / 51);
response.estop   = static_cast<bool>(estop);
```

Finally, we encode the message for transport via ethernet:

```C++
/* encode the message */
ostatus = pb_encode(&ostream, ResponseMessage_fields, &response);
response_length = ostream.bytes_written;
```

## Additional Resources
Further information and examples for the `nanopb` protobuf implementation can be found in their [documentation](https://jpa.kapsi.fi/nanopb/docs/) and [examples](https://github.com/nanopb/nanopb/tree/master/examples) pages.