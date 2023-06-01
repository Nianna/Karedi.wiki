## In this lesson you will learn how to
* use single note and line playback modes variations
* understand Ultrastar tones numerical representation
* set correct tone for each note
* reflect pitch changes within single syllable

We will continue working on the song from the previous lesson.

## Before you start
Finish the previous lesson.

Download this lesson's files 
[David Amber - Second Time Around [Adding tones].zip](https://github.com/Nianna/Karedi/files/11627414/David.Amber.-.Second.Time.Around.Adding.tones.zip)

## Steps
### Load the song

You can either continue working on your txt file from previous lesson or download this lesson's file. Make sure that the notes editor is active (just click on it if the focus is elsewhere).

This is where we left off:

![lyrics_distributed](https://github.com/Nianna/Karedi/assets/31940002/08a22c2e-da09-4631-8cb3-1d815ecddd72)

### Playback

Before we start setting the tones, make sure that you feel comfortable with different playback modes. We will need two of them:
* current note playback (activated by "space" key)
* current line playback (activated by "p" key).

There are also the modifiers that you can use:
* no modifier - only the audio and syncho ticks (tick sound at the beginning of each note) are played
* "shift" modifier - only the midi is played
* "ctrl" modifier - both audio and midi is played at the same time

For example "ctrl" + "p" will play both audio and midi of the whole line. "shift" + "space" will play only midi of the current note.

While setting tones we do not need the ticks, so you can disable them if you prefer to (go to menu Play -> Enable ticks or press "ctrl" + "w").

If the music is too loud and while playing both audio and midi you can't hear the midi clearly, lower the volume of the audio in the Audio tab.

<img src="https://github.com/Nianna/Karedi/assets/31940002/0dd054eb-7984-451b-9c8c-dd5e137119be" width="30%" />


### Ultrastar tones format

In Ultrastar txt format each tone is represented by a single number where _0_ corresponds to _C_ tone in the middle of the supported scale (from -60 to 67). Semitones are also included, the higher the number - the higher the pitch. The lower the number - the lower the pitch. The number are assigned sequentially to each tone and semi-tone so:

...
<br>
_-2_ corresponds to _A♯_
<br>
_-1_ corresponds to _B/H_
<br>
_0_ corresponds to _C_
<br>
_1_ corresponds to _C♯_ 
<br>
_2_ corresponds to _D_
<br>
...

The current tone of each note is displayed under it on the left. Currently all our notes are on tone _0_.

If you are not sure what tone the number corresponds to, you can hover your mouse on the note and read the tooltip info.

<img src="https://github.com/Nianna/Karedi/assets/31940002/983f9983-f221-45d3-9b0f-cbf1fad65f1f" width="20%" />

There is also a piano keyboard on the left to help you visualize the actual sounds. You can click on the piano keys to hear the sound of each key. Each _C_ key on the piano is also marked with a red dot.


### Setting tones

To change the tone of the note, you need to move it up ("ctrl" +  "↑") or down ("ctrl" +  "↓") until it is in the right pitch. Utilize different playback modes to help you determine the correct tone for each note. Play the whole line audio and whole line midi to make sure they are consistent.

The final result should look like this:

![setting_tones_basic_set](https://github.com/Nianna/Karedi/assets/31940002/3097ee04-35e3-4a08-bc44-50aebda2f025)

### What should I do if I just can't determine the right tone by ear?

Do not get discouraged, you will get better at recognizing the right tones with practice. The more you sing in Ultrastar on medium and hard levels and the more songs you create, the better you get at pitch recognition. Unfortunately, if you can't trust your ear, setting pitches is labour-intensive.

#### Find a midi file/music sheet

Try to find a *.midi file (or a music sheet) and transfer the correct tones from it. It is the easiest and most reliable way, but sometimes there is just no midi available.

#### Find a video of someone playing this song

Sometimes you can find videos of people playing the song on the piano and if you look closely at which keys they are pressing you may be able to transfer the tones.

#### Try singing it

If you get high scores on medium/high level and trust your singing, you can open your song in Ultrastar and just sing the line. You won't get any points since the tones are wrong, but you will see what shape your singing makes. Try to reflect the shape in Karedi, save the changes, reload the song in Ultrastar and try again. Repeat these steps until you feel confident it sounds about right.

#### Use some AI based tools

Lately some AI based tools started being available e.g. https://github.com/rakuri255/UltraSinger. You can try them out and see if they are useful in case of your song.

#### Ask someone for help

Find someone who can hear the tones and ask him for help. The most time-consuming part of creating the song is adding all notes in correct places with correct lengths and lyrics. If you do this part by yourself, the other person can just quickly use their ability to help you determine the right pitches. 

### Reflecting pitch changes

Let's focus on the note _"o"_ . Click on it to select it and press "space" to hear the corresponding audio excerpt. If you listen closely, you can notice that this note is not being sung in flat _G_ (7) tone. It sounds like "ooo" - at the beginning of the note, the pitch starts lower, goes up to G and at the end of the note, the pitch falls down. Therefore we need to divide this note into 3.

Press "-" twice to divide the selected note into three parts. Now let's determine the length of each part. It's basically done the same way like we did determine the length of normal notes. Just this time instead of catching the end/beginning of the vowel, you need to catch the beat in which the pitch changes. Usually if the pitch goes up, the first note is 1-2 tones lower and relatively short (1-3 beats), the note corresponding to the main tone of the syllable is the longest. If the pitch falls down at the end, the last note is also usually short, 2-4 beats. Of course, it's not a rule, it really depends on the singer's style and the actual song.

In this case the result should look like this:

![setting_tones_pitch_changes](https://github.com/Nianna/Karedi/assets/31940002/1b1b7201-ebc0-4c65-8f0c-68be5b62a0eb)

Again, don't get discouraged if you can't hear it yet. It will come with time and practice.

### Save the changes

Remember to periodically save your changes by pressing "ctrl" + "s".
