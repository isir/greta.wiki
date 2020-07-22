To reproduce the facial expressions and head movements extracted via [OpenFace 2](https://github.com/isir/OpenFace/tree/feature/streaming-AU-ZeroMQ), it is possible use the "OpenFace2 Output Stream Reader" module.

![](https://user-images.githubusercontent.com/16133942/88185323-191e4000-cc34-11ea-8973-4d1600574de7.png)

It can either :
 * read the standard output file from the standard OpenFace2 programme. Reading is dynamic, synchronous with OpenFace writing.
 * connect via [ZeroMQ](https://zeromq.org/) protocol on port 5000. Using the OpenFaceOfflineZeroMQ.exe