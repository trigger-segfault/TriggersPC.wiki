This page is for research and understanding of the Pokemon save file formats. Basically anything that is still not fully understood or located.

***

## XD: Gale of Darkness

### XD: Playtime field

It's assumed that this field is somewhere at offset `48`-or-`49`, size `4`-or-`8` in the [GameConfigData (**ID:0**)](https://github.com/trigger-segfault/TriggersPC/blob/master/PokemonManager/Game/FileStructure/Gen3/GC/GameConfigData.cs) data structure.

This structure is loaded by [GCSaveData.LoadXD](https://github.com/trigger-segfault/TriggersPC/blob/9213a2486e1d91ff04e3d7dd374a499a0e026e46/PokemonManager/Game/FileStructure/Gen3/GC/GCSaveData.cs#L169-L227).

When comparing numerous saves against each other, this field always seems to be incrementing, the only unclear exception is the high bit/byte at offset `48` (which is either `0x40` or `0x80`).

Colosseum also uses a field in the [GameConfigData](https://github.com/trigger-segfault/TriggersPC/blob/master/PokemonManager/Game/FileStructure/Gen3/GC/GameConfigData.cs) data structure at offset `40` (see [here](https://github.com/trigger-segfault/TriggersPC/blob/9213a2486e1d91ff04e3d7dd374a499a0e026e46/PokemonManager/Game/FileStructure/Gen3/GC/GCSaveData.cs#L290-L293)) to determine playtime.

#### Format theories

**Epoch:** The format is not an absolute playtime for the current save, but has other information included, such as the date the save was made at, or some time that must be subtracted (like with Colosseum).

**Modulus:** The format stores multiple points of information (e.g. seconds, minutes, day, etc.) in the same fields using multiplication and modulus to set and get the data.

**Individual:** The bytes of interest contain multiple unrelated fields that are either separated on byte or bit boundaries.

**Scaled:** The time units are not stored in an expected number, but may require multiplication or division to reach something usable (like with Colosseum).

#### Leading theory

The format is possibly stored in seconds, at offset `40`, as a double-precision float (Big Endian), where the high bit is completely ignored (treated as zero).

All times converted this way seem realistic, with realistic hours for play time. The only concern is how most times have a very low difference between previous saves, often 1.5 minutes. 1m30s doesn't seem like nearly enough time for even a Pokemon battle, especially one with snagging involved.