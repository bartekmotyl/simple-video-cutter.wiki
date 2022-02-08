# Video cutting challenges
This article explains why cutting (extracting) portions of a video file turns out not to be as simple as it seems. 


## Audio and video tracks

A typical digital video file usually consists of at least one video track and one audio track. Video and audio data in these tracks are encoded (compressed) by a codec - a special algorithm that performs compression of original audio/video data into format that requires much, much less space. (see [https://en.wikipedia.org/wiki/Video_coding_format]). Usually, codecs are lossy, but lossless codecs are also in use. 
Which codec is used to encode data in your file depends mainly on how the file was recorded (e.g. by your mobile phone, action camera, drone, etc.) and whether it was edited or not. 

## Frames
Video track is a sequence of frames (still images), for example every second of video may contain 25 or 50 frames. As one can easily calculate, even a short video file contains plenty of frames. In many codes every frame is encoded separately and thus stored with full information. 
This means one can easily extract every frame data by simply locating place in the file where frame data starts. In order to cut a portion of video between two frames it is enough (simplifying a bit) to copy all selected frames to new file and we are done. 

Unfortunately, most modern codecs (e.g. h264), encode frames using only differential information between this frame and next/prev frame (see details in https://en.wikipedia.org/wiki/Video_compression_picture_types). This means that every frame is stored with full information. And this also means cutting frames between two given positions becomes tricky. 




In most of codecs, it is possible to simply truncate video stream at any frame without problems, because each frame is encoded separately. For 