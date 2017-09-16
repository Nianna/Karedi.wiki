# What is UltraStar
![ultrastar](https://user-images.githubusercontent.com/31940002/30511404-769e0840-9ad8-11e7-8c7b-74d30f679322.jpg)

UltraStar is a karaoke game targeted to PC users. It displayes lyrics and notes on the screen line by line while playing the original audio file in the background. Each of the players sings to their microphone, the program rates their performance and displays pitches recorded from them on top of the displayed notes so that the players can improve their singing.

To add a song to UltraStar you need not only an audio file but also an appropriately formatted TXT file with notes and lyrics so that the program will know what and when should be displayed. You may also add a cover image that will be visible in the selection screen and a background or a video that will be displayed behind the notes during the playback.

New versions of UltraStar allow duet songs - the notes & lyrics displayed for players with odd numbers differ from those that are displayed for even numbered ones. These versions also have a medley mode that allows you to choose several songs. The program will consecutively play some part (that can be specified in the txt file) of each one of them.

# TXT file format
![txt_file](https://user-images.githubusercontent.com/31940002/30511591-c86392e0-9adc-11e7-9105-9750a6eed6a4.png)

The file consists of 2 main sections: metadata (specified as tags) and notes' info divided into tracks (normal songs have one, duets - two). The last line of the file should contain only "E" which marks the end.

You don't really have to know how to write the txt file, the program will do it for you, but we highly advise you to at least skim through this section to gain some background knowledge, which is useful.

## Tags
Different version of the game recognize different tags, but the most important keys are:
* **#ARTIST** (text) - the artist that performs the song
* **#TITLE** (text) - the title of the song, in case of anime openings/endings you should append " (TV)" to the title to differentiate this version from the full one
* tags that specify names of the other files that should be located in the same folder and follow the standard naming convention - "Artist - Title.[extension]":
  * **#MP3** (filename) - the name of the audio file (not necessarily mp3)
  * **#COVER** (filename) - the name of the file with the cover, you may append " [CO]" to differentiate it from the background
  * #BACKGROUND (filename) - background's filename ending with additional " [BG]"
  * #VIDEO (filename) - video's filename
* #LANGUAGE (text) - dominant language of the song, you should stick to English names, e.g. French, German
* #YEAR (number) - year in which the song was released for the first time
* #CREATOR (text) - nick of the person who created this txt file
* **#BPM** (a positive real number) - beats per minute - tempo of the song, please read [Notes](##Notes) section to learn more
* **#GAP** (miliseconds) - an approximate moment where the vocalist starts to sing the first syllable of the whole song
* #MEDLEYSTARTBEAT & #MEDLEYENDBEAT (beats) - these tags mark the beginning and the end of the part that should be used in medley mode, the values are specified in units called _beats_
* #DUETSINGERP1 & #DUETSINGERP2 (text) - names of the artists that performs the first and the second track respectively
* some other useful tags:
  * #VIDEOGAP (real number - seconds) - helps synchronize video with audio (e.g. -3.2 means that US should wait 3.2 seconds after the audio starts and only then play the video, 3.2 would mean that the video should start together with audio but not from the beginning - from the place at 3.2 sec)
  * #START (real number - seconds) - from which second the playback of this song should be started (it doesn't affect synchronization in any manner, UltraStar simply rewinds the song to this place)
  * #END (miliseconds!!) - the moment in which the program should exit the song (by default it exits and shows scores when the audio file finishes)
  * #GENRE (text) - genre(s) of the song
  * #EDITION (text) - edition, you don't really have to know what is actually put in here, it's just good to know that this key exists.

The bolded keys are either required or really, really, really recommended.

You can relax - it's not necessary to remember everything, especially since Karedi enables you to easily set their values (without for example you worrying whether it should be a second or a millisecond). It's just worth knowing what kind of metadata UltraStar recognizes and under what keys it is stored.

## Notes

What's important to know is that each note has the following properties:
 * lyrics (text) - a syllable of the lyrics associated with this note,
 * start time (beats) - when it begins
 * length (beats) - how long it lasts
 * pitch (number) -  in which pitch it should be sung
 * type:
   * normal
   * golden - worth twice as much points as the normal one of the same length
   * freestyle - worth 0 points, you may not sing them at all - they are used e.g. for rap parts.

Notes can be grouped into lines (that usually correspond to lines of the lyrics) and tracks (one track in most cases, two if you create a duet version of the song).

You may skip the rest of this subsection.

**BPM & GAP**

All notes that are present in the song can be graphically displayed on a virtual two-dimensional grid (pitch x time). Time is specified not in seconds or miliseconds but in a unit called a _beat_. The length of a beat depends on the BPM value of the song. The beat number 0 starts at the milisecond specified in the GAP tag.

_Example for the curious: BPM = 300 means that there are 300 beats in a minute, 5 in a second, so each beats lasts 200 miliseconds. In reality the value that you supply is multiplied by 4 by the program so the real length of a beat of a song with BPM equal to 300 is 50 miliseconds._

**Tracks**

All notes from the track should be listed in a chronological order, each note's info should be written in a separate line. You can split notes into _lines_ (a group of notes that will be displayed together by the program, e.g. "I promise" that you can see in the top picture is a line consisting of three notes) by inserting a _linebreak_ (e.g. "- 60" - program will change the line in the beat number 60).

If your song has two tracks you have to add a track identifier before each one of them (the duet's file has the following structure: tags, "P 1", a list of notes and linebreaks, "P 2", similarly a second list of notes and linebreaks, "E" - to indicate the end of the whole song).

Each note's info consists of:
 - a character defining the type: ':' - normal, '*' - golden, 'F' - freestyle
 - three numbers:
   - start beat
   - length
   - pitch (_0_ is middle C, _1_ - C# and so on, it goes both ways - from _-60_ to _67_, for example _-3_ is A)
 - lyrics.

_For example: ": 0 3 5 Can" is a normal note with lyrics "Can" that starts at beat 0 (so in the milisecond specified by GAP), lasts 3 beats and that should be sung in pitch 5 - F._
