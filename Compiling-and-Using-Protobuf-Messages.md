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
