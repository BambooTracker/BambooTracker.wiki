The instrument list manages the instruments used in the module.

In BambooTracker, there are 4 types of instruments, FM, SSG ADPCM and ADPCM drumkit (KIT), and this list manages them.  
The instrument number registered in the pattern is the number displayed in this list (Lead 1 is `00` in the figure).

### Difference between ADPCM Instrument and ADPCM Drumkit
Both ADPCM instrument and ADPCM drumkit are instruments that handle ADPCM samples.  
ADPCM drumKit allows you to assign different samples and pitches to each key on the keyboard.
The sample to be played can be switched by specifying the note on the ADPCM track in the pattern, but the pitch is fixed to the specified value.  
With ADPCM instrument, you can set the envelope, arpeggio, and pitch sequence for one sample.
The pitch of the sample to be played can be changed by specifying the note on the ADPCM track in the pattern.  
It is recommended that you use ADPCM instrument if you want to operate the ADPCM samples as a single melody, and use ADPCM drumkit if you just want to play multiple samples with fixed pitch, such as drums.

![Instrument list](./img/instrument_list.png)

## Edit List
You can operate the instrument list by right-clicking on the instrument list and using the tool bar at the bottom of the instrument list or the instrument in the menu bar.

1. **New Instrument** - Create and register a new instrument. The type of instrument depends on the sound source of the track pointed to by the current cursor in the order list or pattern editor.
- **New Drumkit** - Create and register a new ADPCM drumkit.
2. **Remove instrument** - Removes the selected instrument.
3. **Clone Instrument** - Clone the selected instrument *shallow*. Clone while keeping a reference to the property with the sequence number of each instrument.
- **Deep Clone Instrument** - Clone the selected instrument *deep*. Copy the property with the sequence number of each instrument, create a new property, and clone it.
4. **Loard From File** - Load instrument from file. The supported file formats are as follows.
   - .bti (BambooTracker instrument file)
   - .dmp (DefleMask preset file)
   - .tfi (TFM Music Maker instrument file)
   - .vgi (VGM Music Maker instrument file)
   - .opni (WOPN instrument file)
   - .y12 (Gens KMod dump file)
   - .ins (MVSTracker instrument file)
5. **Save To File** - Save the instrument in .bti format.
- **Import From Bank File** - Import multiple instruments from a bank format file. The supported file formats are as follows.
  - .btb (BambooTracker bank file)
  - .wopn (WOPN bank file)
  - .ppc (PMD PPC file)
  - .pvi (FMP PVI file)
- **Export To Bank File** - Create a bank with multiple instruments and save in .btb format.
6. **Edit** - Opens the Instrument Editor. Open [[FM Instrument Editor]] for FM, [[SSG Instrument Editor]] for SSG, and [[ADPCM Instrument Editor]] for ADPCM.
7. **Rename Instrument** - Edit the name of the instrument.
- You can swap instruments by dragging and dropping one onto another instrument.
