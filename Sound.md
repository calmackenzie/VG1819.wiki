To get started playing sounds, add an "AudioSource" component to your GameObject. 
_AudioSource.h is located in "kitten/audio/", I recommend looking at the available methods if you are trying to do something with audio._

### Playing sounds

Sounds start paused.  You must call the play() method to start playing them.  There are a few components already created to call a sounds play method:
- PlaySoundOnStart
- PlaySoundOnKeyPress
- ToggleSoundOnKeyPress

A "PlaySoundOnEvent" component will probably be helpful in the future!

The method "setPaused" will pause and unpause an audio clip if it has not finished.  
The "play" method will always restart the audio clip from the beginning.

### When is an audio clip finished?

An audio clip that is set to loop will never finish.
An audio clip that is NOT set to loop will finish when it reaches the end of the source file.

The method "isFinished" will tell you if the audio clip is finished. There is no "setFinished", instead, if you wish to restart an audio clip and then immediately pause, you should call "play" and then "setPaused(true)".

### Sound Effects

Sound effects are set through a "SoundEffectsApplier" and persist over an Audio Source's lifetime.
In order for sound effects to apply, the AudioSource has to be created with "enableeffects" set to true.
Sound effects can be enabled with "setXXEffect()" or disabled with "disableXXEffect()".

### 3D Sounds?

Not implemented yet.  Can be worked into a sprint if needed