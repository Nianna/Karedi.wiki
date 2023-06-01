## In this lesson you will learn how to
* add song lyrics
* distribute lyrics over the notes

We will continue working on the song from the previous lesson.

## Before you start
Finish the previous lesson.

Download this lesson's files 
[David Amber - Second Time Around [Adding lyrics].zip](https://github.com/Nianna/Karedi/files/11627078/David.Amber.-.Second.Time.Around.Adding.lyrics.zip)

## Steps
### Load the song

You can either continue working on your txt file from previous lesson or download this lesson's file. This is where we left off:

![adding_notes_timing_ready](https://github.com/Nianna/Karedi/assets/31940002/9220cf95-906f-4f4a-85d9-4bb5ac6b01a1)

### Activate the lyrics editor

Currently our song has no lyrics, just the placeholder "~" on each note. The whole text of the song is displayed in "Lyrics" tab in right upper corner. Click on it to switch focus to lyrics editor (it should change color from gray to white):

<img src="https://github.com/Nianna/Karedi/assets/31940002/c9bf5c11-251e-4503-a928-6c6d8fc35fdf1" width="20%" />

You can also just press _F2_ to switch focus from note editor to lyrics editor and back.

### Insert text

This first line lyrics are _"Can we start over"_, which has 5 syllables _"Can"_, _"we"_, _"start"_, _"o"_, _"ver"_. There are also 5 notes so each syllable corresponds to one note.

To input text you can just copy _Can we start over_ and paste ("ctrl" + "v") the whole line into the lyrics editor. Make sure that the cursor is at the beginning of the first line.
Text will be automatically distributed over notes - one word per one note:

![lyrics_inserted](https://github.com/Nianna/Karedi/assets/31940002/117ed626-6c1a-489f-bbaa-c03a874088da)

### Distribute the lyrics over notes

If you playback the song (switch focus back to note editor and press "p"), you will notice that the first 3 notes' lyrics are correct. Now we need to split _"over"_ over 2 notes. To do this place cursor in lyrics editor between _"o"_ and _"v"_ and press "-" key on your keyboard. It should move _"ver"_ to the fifth note. Finally place the cursor at the end of the line and remove the unnecessary _"~"_ at the end.

### Check

Once again playback the song (press "p" while being focused on the notes editor). Make sure that the correct syllables are assigned to each note.

### Save changes

Remember to periodically save your changes ("ctrl" + "s"). If you make a mistake, you can undo the change by pressing "ctrl" + "z" and redo by pressing "ctrl" + "y".
All of these actions can be also done from the toolbar or from the menu.


The final result should look like this:

![lyrics_distributed](https://github.com/Nianna/Karedi/assets/31940002/08a22c2e-da09-4631-8cb3-1d815ecddd72)

### Hints

In lyrics editor, space (" ") separates words and dash ("-") separates syllables of a single word. To join the words or syllables, just remove the separator. To split - add it.

#### What if you need to put "-" as a part of the lyrics? 

Since "-" is a reserved symbol treated as a separator, you have to use the placeholder. With activated lyrics editor and cursor in the right place, go to menu Lyrics -> Insert -> Minus (or press "ctrl" + "-") to insert "⁃" placeholder symbol. Don't worry - this placeholder is replaced with normal "-" outside of the lyrics editor.

#### What if you need to put " " as a part of the lyrics? 

Let's assume that the singer sings 2 words in such way that they basically sound like one syllable. The words need to be assigned to one note. Therefore you need to use " " not as a separator, but as part of single note's lyrics. To do so, just like with "-", insert the placeholder by either pressing "ctrl" + "space" or going to the menu - Lyrics -> Insert -> Space. The placeholder will be replaced with normal " " outside of the lyrics editor.