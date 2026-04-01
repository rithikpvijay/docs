# How FLV is streamed in browser

## Understanding FLV
FLV is a container format that consist of a header and followed by a sequence of tags containing video, audio and metadata informations. The header tells the player - this is an FLV file , whether audio/video exist and contains version information. An FLV tag is a structured block of data that contains audio, video or metadata aong with timestamp indicating when it should be played.

### Video Tag and audio tag
- Video tag contains arrayBuffer (binary data) that holds encoded fr- The `flv.js` function acts as demuxer , where it parses the flv header and extract the encoded frames to form two seperate piles of auido and video codec
ames (typically - H.264) , which when decoded gets the video frame. 
- Audio tag contains arrayBuffer that holds encoded frames (typically - AAC) , which when decoded get a block of PCM audio sample representing a short slice of sound.

## Understanding native <video> element
A native `<video>` element does not understand every container format. Browsers only implement decoders for small set of standardized formats and MP4 is one of the primary standardized container for playback.

## flv.js
Since browsers cannot directly decode FLV container , an external library like flv.js are typically used for streaming the FLV container.

### Demuxing and remuxing 
- The `flv.js` function acts as demuxer , where it parses the flv header and extract the encoded frames, seperating them into independent audio and video streams.
- After Demuxing the audio and video streams contain `ordered encoded frames + timestamps + codec information` - `encoded H264/AAC frames`
- After Demuxing , the encoded audio and video frames are remuxed into standardized container format like fragmented MP4 (fMP4).

## MSE - Media source extention
- MSE is a browser API that allows javascript to feed media data manually into `<vidoe>` element
- After remuxing fMP4 are produced , but `<video>` cannot accept raw buffers directly so need a bridge and `MSE acts as that bridge`
- MSE acts as a controlled gateway between javascript buffers and browser media pipeline
- MSE contains one or more `SourceBuffer` object and it is responsible for receiving and appending fMP4 segments into the browser's media buffer.

## Browser Decoding
- After the fMP4 segments are appended into the SourceBuffer. the browser parses the MP4 boxes and extract encoded audio and video frames.
- This frames are then queued in the browser's internal media pipeline.
- The native audio and video decoders decode the frames and the `<video>` element renders them in synchronised playback



