* `version`: number  
  The FTM format version number. Currently 0x440.
* `param`: table  
  A table containing top-level parameters of the module.
 * `chip`: number  
 * `machine`: string  
 * `rate`: number  
 * `newVibrato`: boolean  
 * `highlight`: sequence  
 * `FxxSplit`: number  
 * `namcoCh`: number  
* `info`: table  
  A table containing module information.
 * `title`: string  
   The title field of the module.
 * `author`: string  
   The author field of the module.
 * `copyright`: string  
   The copyright information field of the module.
* `track`: table  
  A table containing all track data.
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
   The list of frames of the track, indexed by frame position.
   * `(numeric)`: sequence  
     The list of pattern indices of the current frame, indexed by channel position.
 * `pattern`: sequence  
   * `(numeric)`: sequence  
     * `(numeric)`: sequence  
       * `(numeric)`: table  
 * `groove`: boolean  
   The initial tempo type of the track, using the `speed` field as groove index if **true**, or ticks per row if **false**.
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