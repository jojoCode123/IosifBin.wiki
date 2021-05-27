# Welcome to the IosifBin wiki!

Conventional representations of the [binary numeral system](https://en.wikipedia.org/wiki/Binary_number) use the characters '1' and '0' to represent the two possible states of a binary digit. Computers use binary natively therefore data is stored and processed in the binary format. 

Data is generally processed in groups of binary numbers called [bytes](https://en.wikipedia.org/wiki/Byte), which are typically 8 [bit](https://en.wikipedia.org/wiki/Bit) numbers which can represent decimal values 0-255, or 256 different values.

IosifBin is a scheme that takes those bytes and converts them to a format where the 8 bits in a byte are represented as the following string of 8 characters: `"iosifbin"`. The state of each 'bit' is determined whether the specific character is lower-case or upper-case. For e.g. '`I' = 0` and `'i' = 1`.