# Welcome to the serial2mqtt wiki!
The serial2mqtt program runs on Linux and accepts data from a serial device, this data is CBOR serialization embedded in a SLIP envelope. This protocol contains instructions for the mqtt service on connection,publish,subscribe,disconnect.

## String hashing
The protocol is optimized for small microcontroller usage and uses integer field denominators. To ease programming and make the format easy extendible, the programmer uses string form presentation. Thanks to C++11 standard these are converted at compile time to uint16_t.

    constexpr uint16_t H(const char* s){...};
    case H("request") : {
    }

## Line format

The CBOR message is composed of KeyValue pairs. The keys are 16 bit unsigned integers, the values are any supported CBOR format. 

