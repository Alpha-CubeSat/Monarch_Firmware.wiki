Welcome to the Monarch_Firmware wiki! 

# Communication Specification
There are some common parameters and rules applied to both the sending part and receiving part, a.k.a, the communication specification.

## Communication Frequency
915 MHZ

## Communication Data
We encoded each original bit of data into a pseudo-random number (PRN) consisting of 512 bits (64 B). Normally there are three PRNs, corresponding to bit 0, bit 1, and preamble bit, respectively. The PRN details are shown in the [receiving part](https://github.com/Alpha-CubeSat/Monarch-Ground-Station/wiki/PRN-Generating).

This code makes use of Forwarding Error Correction (FEC) to improve the decoding result. The FEC 


# Principle
The 

# Design

# Troubleshooting