* `version`: number  
The FTM format version number. Currently 0x440.
* `param`: table  
A table containing top-level parameters of the module.
  * `chip`: number  
  An integer where each bit corresponds to usage of an expansion chip as indicated by the [NSF specification](http://wiki.nesdev.com/w/index.php/NSF).
  * `machine`: string  
  The name of the machine type of the module. The supported values are "NTSC" (default) and "PAL".
  * `rate`: number  
  The refresh rate of the module. If this value is equal to 0, the default refresh rate for the current machine should be assumed.
  * `newVibrato`: boolean  
  Whether the module uses the new vibrato style (up / down) or the old style (one-way).
  * `highlight`: sequence  
  A sequence where the n-th value is the global n-th row highlight interval.
  * `FxxSplit`: number  
  The split point for the Fxx effect such that any effect parameter greater than or equal to this value will be treated as a tempo effect, or a speed effect otherwise.
  * `namcoCh`: number  
  The number of N163 channels present in the module. It must be set to 0 if the N163 chip is not used.
  * `chcount`: number  
  The number of channels present in the module.
* `info`: table  
A table containing module information.
  * `title`: string  
  The title field of the module.
  * `author`: string  
  The author field of the module.
  * `copyright`: string  
  The copyright information field of the module.
* `track`: table  
A table containing all track data of the FTM, indexed by track number.
  * `title`: string  
  The name of the track.
  * `speed`: number  
  The initial speed value of the track, or the *zero-based* groove index if the track uses an initial groove.
  * `tempo`: number  
  The initial tempo value of the track.
  * `rows`: number  
  The maximum number of rows for each pattern in the track.
  * `maxeffect`: sequence  
  The number of effect columns for the channels of the track, indexed by channel position.
  * `frame`: sequence  
  The list of frames of the track, indexed by frame number.
    * `(numeric)`: sequence  
    The list of pattern indices of the current frame, indexed by channel position.
  * `pattern`: sequence  
  The list of pattern data of the track, indexed by channel position.
    * `(numeric)`: table  
    The list of patterns of the current channel, indexed by pattern number.
      * `(numeric)`: table  
      A table containing all rows of the current pattern, indexed by row number.
        * `(numeric)`: table  
        A table containing note data of the current row.
          * `note`: number  
          * `oct`: number  
          * `inst`: number  
          * `vol`: number  
          * `fx`: table  
          A table containing all effect columns of the current note, indexed by column position.
            * `name`: number  
            * `param`: number  
  * `groove`: boolean  
  Whether the `speed` field is used as the initial groove index (**true**), or ticks per row (**false**).
* `inst`: table  
* `seqAPU`: table  
* `dpcm`: table  
* `comment`: table  
A table containing comment information of the module.
  * `open`: boolean  
  Whether the module displays the comment dialog upon loading.
  * `str`: string  
  The contents of the module comment.
* `detune`: table  
* `groove`: table  
* `bookmark`: table  