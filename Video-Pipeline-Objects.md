#What is a Video Pipeline?
Because we may want to support various voice-to-text services, we define an abstract class `VideoPipeline` class in order to encapsulate the similarities and definition that all video pipelines should follow. Each class deriving `VideoPipeline` needs provide both a `AudioSegmenter` and an `AudioTranscriber`.

#Using a `VideoPipeline` Object
Any object of the `VideoPipeline` class provides a `process_video(video)` method which can be called with a video file path as an argument in order to process the entirety of the video. This includes stipping audio from the video, saving the video and audio in the database, segmenting the audio, transcribing the audio, and storing the transcriptions. Note that it is not guaranteed that when the `process_video` method returns that the video will be done processing. The method will return a `Videos` database object, and one should check if the `Videos.finished_processing` field is set to `true` in order to determine that the video has finished being processed. 

#Implementing a `VideoPipeline`
In order to implement a `VideoPipeline`, one only needs to set the `VideoPipeline.audio_segmenter` and `VideoPipeline.audio_transcriber` to instances of `AudioSegmenter` and `AudioTranscriber`, respectively. You might do this easily in the `__init__(self)` method.

##The `AudioSegmenter` Class
The `AudioSegmenter` class takes care of breaking up audio (`.wav`) files into smaller  pieces as needed by the voice-to-text service being targeted. For instance, the IBM watson voice-to-text service requires that audio files are no larger than 100Mb, so the `WatsonVoicePipeline` uses an `AudioSegmenter` designed to break any audio files larger than 100Mb into smaller chunks (See `MaxSizeAudioSegmenter`). Implementing an `AudioSegmenter` requires defining one method: `segment(audio)`. `Segment` takes in the audio file path as it's only argument, and it returns `[(segment_path, segment_duration), ...]`. That is, it returns a list of tuples that give both the path to the audio segment file, and the segment's duration in seconds (as a float). 

##The `AudioTranscriber` Class
The `AudioTranscriber` class is responsible for transcribing individual audio files into text. Implementing `AudioTranscriber` requires overriding only the `transcribe(audio)` method, which takes one audio file path as it's only argument. It must return a specifically formatted dictionary. 

The resulting dictionary pattern is given below:

    {"transcript": "The entire text of the audio file",
      "utterances": [
        {"transcript": "The entire text of an utterance",
         "start": 0.0, # The time that this utterance starts at, with reference to the entire audio file
         "end": 10.0, # The time that this utterance ends at, with reference to the entire audio file
         "tokens": [
             {"token": "cat", # The text of an individual token (word)
              "start": 0.5, # The time that this token starts at, with reference to the entire audio file
              "end": 2.5 # The time that this token ends at, with reference to the entire audio file
              },
             ...
         ]
        },
        ...
      ]
    }
     
Utterances are groups of speech within a transcript, and tokens are single units or words within an utterance. Note that all times are with reference to the entire audio file. **Utterances and tokens are optional, but you must include at least the empty list for utterances!**.