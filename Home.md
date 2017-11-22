<img src="https://image.rakuten.co.jp/msty1018/cabinet/tea/gaoshanbanner.jpg" alt="oolong banner" width=1920 height=auto>

# Oolong data pipeline

Oolong has a multi-step process in getting a group of songs chunked into its several parts. The first step is loading in a bunch of songs of a particular genre/playlist into the database. Pass the `-l` or `--load` arguments to the script to trigger this function

_Example code:_


`python3 train.py dnb -l audio/dnb/dnb-playlist`

What this will do is scan for all audio files in the given folder and create a database file with the folder name and hashed with the current dateTime. Upon scanning it will begin to crunch each song by first loading it with Librosa and performing a series of spectrum analysis techniques on the data.

The first step in the spectrum analysis is to split the song up by its major parts. This is achieved by use of an algorithm by [Brian McFee ](https://bmcfee.github.io/), author of Librosa. The result is something that looks like this:

<img src="https://github.com/phi-line/oolong/blob/master/docs/images/smb_segmentation.png" alt="song segmentation" width=1920 height=auto>

Visibly, we can see the major portion of the song signified as the green segments. Oolong will now find said portion by summing all distinct segments and choosing the largest. An N beat slice (8 beats, 16 beats, etc.) will be recorded using the major segment's local BPM in the calculation. This process allows us to capture what is usually the most significant portion of the song - a small bit of data that represents a song as a whole.

This technique is arguably very flawed as it varies on the local BPM of the segment. In practice, 


