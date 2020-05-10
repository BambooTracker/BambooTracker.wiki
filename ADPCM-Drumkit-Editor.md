The ADPCM drumkit editor is used to edit ADPCM drumkit settings.  
In ADPCM drumkit editor, you can assign multiple ADPCM samples to each key on the keyboard and specify the pitch.

## Sample assignment
You can set the sample and pitch assigned to each key on the keyboard.

## Sample Property
Set the sample in the sample properties.

To load a sample, select a file from the Import key or drag and drop the file into the editor. Please refer to [[File I/O]] for the types of files that can be read.  
The location of the loaded sample in memory can be checked in the upper right Memoory.  
Checking Repeat will play the sample in a loop.  
Use "Clear" to delete the sample.

The Root key sets the reference pitch and sample rate for sample playback. The tracker calculates the sample pitch based on this setting.

![Drumkit editor](./img/drumkit.png)
