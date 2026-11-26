NESP — Protocol Syntax & Data Transmission Specification

Version: 1.0
Status: Finalized for syntax and basic data transmission
Scope: Message format, field definitions, HEX ASCII encoding, and STO/STOF communication sequence.

---

1. Overview

NESP is a custom communication protocol designed to exchange data between ESP devices over UART.

The protocol defines two message types:

- STO — Send To Other: A message used to transmit data to a designated destination.
- STOF — Send To Other Feedback: A feedback message used by the receiver to report the result of receiving a frame.

NESP uses a readable ASCII-based message structure. Both the message header and payload are transmitted as ASCII characters. The original payload bytes are encoded into HEX ASCII before transmission and decoded back into their original bytes at the receiver.

This design separates the payload alphabet from the structural delimiters used by the message format, reducing the risk of payload characters being mistaken for structural delimiters.

1.1 Scope of this specification

This document defines:

- STO and STOF syntax.
- The purpose of every field.
- HEX ASCII payload encoding and decoding.
- Frame numbering and payload length.
- The basic request-and-feedback sequence.
- The handling of "Complete" and "Fail" responses.

Routing rules, UART pin assignments, timeouts, retry limits, and other implementation-specific mechanisms are outside the scope of this version.

---

2. STO — Send To Other

STO is the primary data transmission message.

2.1 Syntax

STO({Destination:"SPK"|ID:"6571"|Sender:"ESP_A"}&[current:"1"|end:"1"|length:"4"]&(FFFF))

The syntax above represents one complete STO message. Spaces and line breaks are omitted from the actual transmitted message.

2.2 Message structure

The message consists of five main components:

1. Message type identifier: "STO"
2. Identity header: "{...}"
3. Structural separator: "&"
4. Frame metadata: "[...]"
5. Payload section: "(...)"

Each component has a defined position and purpose. Field order must follow the syntax specified in this document.

2.3 Message type identifier

STO

"STO" identifies the message as a data transmission request.

The receiver uses this identifier to determine which message format and parsing rules should be applied.

2.4 Identity header

{Destination:"SPK"|ID:"6571"|Sender:"ESP_A"}

The identity header contains the destination, transfer identifier, and original sender.

Destination

Example:

Destination:"SPK"

Identifies the intended destination of the message.

In this example, the destination is "SPK".

The destination is an endpoint identifier, not a UART port number. How the message reaches that endpoint is determined by routing or connection configuration outside this specification.

ID

Example:

ID:"6571"

Identifies the transfer to which the message belongs.

The ID allows the sender and receiver to associate a STOF feedback message with the corresponding transfer.

All frames belonging to the same transfer use the same ID. A different transfer should use an appropriate different ID.

The ID alone should not be assumed to be globally unique. The combination of sender identity, destination identity, and transfer ID can be used to distinguish transfers.

Sender

Example:

Sender:"ESP_A"

Identifies the original sending endpoint.

In this example, "ESP_A" is sending data to "SPK".

The sender identity is included so that the receiver can identify the source of the transfer and address feedback to the original sender.

2.5 Header separator

&

The ampersand separates the identity header from the frame metadata.

It is a structural character and is not part of the payload.

2.6 Frame metadata

[current:"1"|end:"1"|length:"4"]

The frame metadata describes the current frame and the expected payload length.

current

Example:

current:"1"

Indicates the frame number currently being transmitted.

Frame numbering starts at "1".

For a transfer containing multiple frames, the sequence can be:

current:"1"
current:"2"
current:"3"

The "current" field identifies the position of a frame within its transfer.

end

Example:

end:"1"

Indicates the total number of frames in the transfer.

For a single-frame transfer:

current:"1"
end:"1"

For a three-frame transfer:

current:"1"|end:"3"
current:"2"|end:"3"
current:"3"|end:"3"

The final frame number is equal to "end".

The "current" value must be a valid frame number within the transfer, and "end" must be greater than or equal to "current".

length

Example:

length:"4"

Specifies the expected number of ASCII characters in the encoded payload, excluding the surrounding payload parentheses.

The length is measured in transmitted HEX ASCII characters, not decoded data bytes.

For example:

Original data| HEX ASCII payload| Encoded character count| "length"
"0xFF"| "FF"| 2| ""2""
"0xFF 0xFF"| "FFFF"| 4| ""4""
"0x41 0x42 0x43"| "414243"| 6| ""6""
"0x30 0x31"| "3031"| 4| ""4""

Because each original byte is represented by exactly two HEX ASCII characters, "length" must be a positive even number for a non-empty payload.

The receiver uses this field to verify that the number of received payload characters matches the declared length.

2.7 Payload section

Example:

&(FFFF)

The payload is enclosed in parentheses.

The payload contains the original data encoded as HEX ASCII characters.

In the example:

FFFF

The payload contains four ASCII characters:

F F F F

These characters represent two original bytes:

0xFF 0xFF

The payload itself contains no spaces or line breaks.

The parentheses are structural delimiters and are not included in the payload length.

---

3. HEX ASCII Encoding

NESP encodes the original payload bytes into hexadecimal text before transmitting them over UART.

3.1 Encoding process

The sender performs the following operations:

1. Obtain the original data as a sequence of bytes.
2. Convert each byte into two hexadecimal characters.
3. Concatenate the hexadecimal characters without spaces.
4. Calculate the encoded payload length.
5. Construct the STO message.
6. Transmit the complete message as ASCII characters over UART.

For example, the original bytes:

0x41 0x42 0x43

are encoded as:

414243

The resulting payload contains six ASCII characters.

3.2 Decoding process

The receiver performs the reverse operations:

1. Parse the STO message structure.
2. Extract the payload characters.
3. Verify that the payload length matches the declared "length".
4. Validate that every payload character is a hexadecimal digit.
5. Verify that the payload contains an even number of characters.
6. Convert every pair of hexadecimal characters into one byte.
7. Reconstruct the original byte sequence.

For example:

414243

is decoded into:

0x41 0x42 0x43

These bytes correspond to the ASCII text "ABC".

However, the protocol is not limited to text. HEX ASCII can represent arbitrary byte data, including binary data, provided that the data is encoded and decoded correctly.

3.3 Why HEX ASCII is used

The payload alphabet is restricted to hexadecimal characters:

0 1 2 3 4 5 6 7 8 9 A B C D E F

This restriction keeps the payload separate from structural characters such as:

{ } [ ] ( ) | & :

As a result, payload data cannot introduce these structural characters when the HEX payload is correctly encoded and validated.

The receiver can use the structural delimiters to parse the message while treating the HEX payload as a separate field.

This approach improves readability and simplifies parsing, although it increases the transmitted payload size to twice the original byte count.

---

4. ASCII Transmission Over UART

NESP transmits the entire message as ASCII characters.

For example:

STO({Destination:"SPK"|ID:"6571"|Sender:"ESP_A"}&[current:"1"|end:"1"|length:"4"]&(FFFF))

The UART peripheral transmits the character bytes representing the message. It does not automatically convert HEX text into the original binary payload.

For the payload "FFFF", the transmitted payload characters are the ASCII bytes:

0x46 0x46 0x46 0x46

These are the ASCII codes for the character "F".

They are not the original payload bytes:

0xFF 0xFF

The conversion from HEX ASCII to the original data bytes occurs in software at the receiver.

Likewise, the sender must encode the original bytes into HEX ASCII before transmitting them.

Important: The complete message is transmitted continuously, without adding spaces or documentation-only line breaks. The receiver parses the message from the actual stream of received characters.

The physical UART configuration, such as baud rate, data bits, parity, and stop bits, must be configured consistently on both devices, but those settings are outside the scope of this syntax specification.

---

5. STOF — Send To Other Feedback

STOF is the feedback message associated with STO data transmission.

It allows the receiver to report whether the corresponding frame was received and validated successfully.

5.1 Syntax

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Complete"|Frame:"1"])

5.2 Message structure

STOF contains:

1. Message type identifier: "STOF"
2. Identity header: "{...}"
3. Structural separator: "&"
4. Feedback metadata: "[...]"

Unlike STO, STOF does not contain a payload section in this version.

5.3 Message type identifier

STOF

Identifies the message as feedback for a data transmission.

5.4 Identity header

{Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}

The identity header identifies the feedback destination, the associated transfer, and the feedback sender.

Destination

Example:

Destination:"ESP_A"

Identifies the endpoint that should receive the feedback.

In the example, the original sender was "ESP_A", so the feedback is addressed to "ESP_A".

ID

Example:

ID:"6571"

Identifies the transfer associated with the feedback.

The ID must match the corresponding STO transfer.

Sender

Example:

Sender:"SPK"

Identifies the endpoint sending the feedback.

This is the receiver of the original STO message.

The meaning of "Destination" and "Sender" remains consistent between STO and STOF: "Destination" identifies the intended recipient, while "Sender" identifies the origin of the current message.

5.5 Feedback metadata

[status:"Complete"|Frame:"1"]

Contains the result of the frame validation and the frame number associated with that result.

status

The "status" field supports the following values in this version:

"Complete"

Indicates that the corresponding frame has been received completely and has passed the required frame validation checks.

This includes verifying that the received payload character count matches the declared "length", that the HEX ASCII payload is valid, and that the payload can be decoded into complete bytes.

"Complete" confirms the successful reception and validation of the specified frame. It does not, by itself, mean that the entire multi-frame transfer is complete or that an application command has been executed.

"Fail"

Indicates that the corresponding frame failed validation.

Examples include:

- The received payload character count does not match the declared "length".
- The payload contains characters that are not valid hexadecimal digits.
- The payload cannot be decoded into complete byte pairs.

When a receiver determines that a frame has failed, the invalid frame data should be discarded rather than retained in the receive buffer.

The sender can then retransmit the same STO frame and examine the next STOF response.

The exact retry limits and timing rules are outside the scope of this version.

Frame

Example:

Frame:"1"

Identifies the frame to which the feedback applies.

The value corresponds to the "current" field in the original STO message.

For example:

STO:  current:"2"
STOF: Frame:"2"

This allows the sender to determine which frame was successfully received or failed validation.

The sender should only treat a feedback message as a response to the expected frame when its transfer identity and frame number match the outstanding transmission.

---

6. STO and STOF Communication Sequence

The basic communication pattern alternates between a data message and its feedback:

STO
STOF
STO
STOF

The sender transmits one frame and waits for its corresponding feedback before proceeding to the next frame.

6.1 Successful single-frame transfer

The sender transmits:

STO({Destination:"SPK"|ID:"6571"|Sender:"ESP_A"}&[current:"1"|end:"1"|length:"4"]&(FFFF))

The receiver validates the frame and sends:

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Complete"|Frame:"1"])

The sender verifies that the feedback corresponds to the expected transfer and frame.

Because "current" and "end" are both "1", the transfer contains only one frame.

6.2 Failed frame and retransmission

If the receiver detects an invalid frame, it sends feedback such as:

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Fail"|Frame:"1"])

The sender can then retransmit the same STO frame, retaining the same transfer ID and frame metadata.

The receiver validates the retransmitted frame again.

If the retransmitted frame passes validation, the receiver responds:

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Complete"|Frame:"1"])

The receiver discards invalid frame data so that failed data does not unnecessarily occupy memory.

A "Fail" response does not advance the sender to the next frame. The sender must resolve the current frame according to the retry behavior implemented by the device.

6.3 Multi-frame transfer

For a transfer containing three frames, the basic successful sequence is:

STO  (current:"1", end:"3")
STOF (status:"Complete", Frame:"1")

STO  (current:"2", end:"3")
STOF (status:"Complete", Frame:"2")

STO  (current:"3", end:"3")
STOF (status:"Complete", Frame:"3")

Each STO frame uses the same transfer ID and endpoint identities, while "current" identifies the current frame.

The receiver can assemble the original data in frame order after all required frames have been received and validated.

The final frame is identified when "current" equals "end".

---

7. Field Order and Formatting Rules

To keep parsing deterministic, the following syntax rules apply to this version.

STO field order

STO({Destination:"..."|ID:"..."|Sender:"..."}&[current:"..."|end:"..."|length:"..."]&(...))

The identity fields must appear in this order:

1. "Destination"
2. "ID"
3. "Sender"

The frame metadata fields must appear in this order:

1. "current"
2. "end"
3. "length"

STOF field order

STOF({Destination:"..."|ID:"..."|Sender:"..."}&[status:"..."|Frame:"..."])

The identity fields must appear in this order:

1. "Destination"
2. "ID"
3. "Sender"

The feedback metadata fields must appear in this order:

1. "status"
2. "Frame"

General formatting rules

- Field names are case-sensitive.
- Field order must follow the syntax defined above.
- Structural delimiters must be present in their specified positions.
- The transmitted message must not contain documentation-only spaces or line breaks.
- The HEX ASCII payload must not contain spaces.
- The "length" field counts only payload characters, excluding parentheses.
- A non-empty HEX ASCII payload must contain an even number of valid hexadecimal characters.
- "current" uses one-based frame numbering.
- "end" represents the total number of frames in the transfer.
- STOF must identify the transfer and frame to which it applies.

---

8. Final Reference Examples

STO

STO({Destination:"SPK"|ID:"6571"|Sender:"ESP_A"}&[current:"1"|end:"1"|length:"4"]&(FFFF))

Meaning: "ESP_A" sends a single-frame transfer identified by "6571" to "SPK". The payload contains four HEX ASCII characters, "FFFF", representing the two original bytes "0xFF 0xFF".

STOF — Successful reception

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Complete"|Frame:"1"])

Meaning: "SPK" reports to "ESP_A" that frame 1 of transfer "6571" was received completely and passed validation.

STOF — Failed validation

STOF({Destination:"ESP_A"|ID:"6571"|Sender:"SPK"}&[status:"Fail"|Frame:"1"])

Meaning: "SPK" reports that frame 1 of transfer "6571" failed validation. The sender can retransmit that frame according to its retry implementation.

---

9. Specification Boundary

This version finalizes the syntax and basic data representation for STO and STOF.

The following items remain outside the scope of this specification:

- UART routing and endpoint configuration.
- Timeout and retry timing.
- Maximum payload and frame sizes.
- Transfer ID allocation and reuse policy.
- Duplicate frame handling.
- Recovery from missing or malformed messages.
- Memory allocation strategy.
- Application-level processing after successful reception.

These topics can be specified separately without changing the basic STO and STOF syntax defined here, provided that future changes preserve compatibility with the field definitions and formatting rules.

End of NESP Syntax & Data Transmission Specification — Version 1.0.