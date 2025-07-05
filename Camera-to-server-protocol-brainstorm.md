* Want fast and small data serialization
    * Protobuf Has a Go implementation and [nanopb](https://github.com/nanopb/nanopb) for embedded
* API key should be encrypted in transit
    * It would be bad for some random device to masquerade as the camera and upload a rogue image
* Needs to have an image field, preferable compressed
    * Can the ESP32 encode a JPEG?