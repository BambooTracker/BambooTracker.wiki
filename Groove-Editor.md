In the groove editor, you can add, delete, and edit grooves that change the playing speed of the pattern. The Groove Editor is opened from the menu bar Module→Groove Settings.

### Groove
Groove controls the speed at which the song plays. Grooves are represented by a series of numeric data, each representing the number of ticks that can be written in one step.  
For example, a groove with the sequence `4 2` executes:

- 1st step is 4 ticks
- 2nd step is 2 ticks
- 3rd step is 4 ticks
- 4th step is 2 ticks
- ...

When this is executed, this name is given because the performance becomes “groove”.

### Groove Editor
![Groove settings](./img/groove_settings.png)

1. **Groove List** - Displays registered groove sequences with numbers. The groove used in the module is used by referring to the numbers in this list. Grooves can be added and removed with the Add and Remove buttons.
2. **Sequence View** - Displays the sequence (time series) data of the groove selected in the groove list.
3. **Swap Sequence** - Moves the data selected in the sequence view up or down.
4. **Expand Sequence** - Expand sequence with Expand button (`6`→`3 3`), Shrink with Shrink (`8 4`→`12`).
5. **Sequence Generation** - Specify the total number of ticks/total number of steps in the spin box on the right and press the Generate button to generate a new sequence. In the figure configuration, `6 6` is generated.
6. **Padding Sequence** - Inserts the specified number of ticks at even steps in the current sequence. At this time, the total number of ticks in the sequence does not change. (`8 4` and pad = 1, `7 1 3 1`)
7. **Copy Fxx** - Copy the current groove sequence to the clipboard for pasting as a `Fxx` effect in the pattern editor.
8. **Text Editor**-Enter the sequence with the keyboard. Enter a space between each step.
9. **Average Speed**-Displays the average number of ticks in one step of the current groove.
