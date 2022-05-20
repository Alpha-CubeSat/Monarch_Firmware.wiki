Welcome to the Monarch_Firmware wiki! 

# Communication Specification
There are some common parameters and rules applied to both the sending part and receiving part, a.k.a, the communication specification.
## Communication Frequency
915 MHZ
## FEC
This code makes use of Forwarding Error Correction (FEC) to improve the decoding result. Specifically, the team makes use of [Hamming code](https://en.wikipedia.org/wiki/Hamming(7,4)) to design the encoded data. The generated data packet format is the same as the one in wikipedia. For example, given a data packet [1011], the encoded data should be [0110011].

# Design
## Encoding 
We encoded each original bit of data into a pseudo-random number (PRN) consisting of 512 bits (64 B). Normally there are three PRNs, corresponding to bit 0, bit 1, and preamble bit, respectively. The detail about how to generate PRNs is elaborated in the [receiving part](https://github.com/Alpha-CubeSat/Monarch-Ground-Station/wiki/PRN-Generating).
## Sending strategy
The CC1310 microcontroller has a RF core module in its architecture. The programmer could make use of the corresponding API exposed by the RF core. The major one used in the project is 


# Troubleshooting