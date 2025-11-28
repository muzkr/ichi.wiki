
The `utils/uf2tk` folder in this repository contains several UF2 tools (Python scripts).

## Extract

Extract a portion from a UF2 file. For example, to extract the [calibration data](./Caveats#the-calibration-data):

```
$ python utils/uf2tk/extract.py -a 0x10000 -s 512 /media/user1/ICHI/DATA.UF2 calib.uf2
2 blocks: 
0: address = 0x10000, payload_size = 256 (0x0100)
1: address = 0x10100, payload_size = 256 (0x0100)
```

Note: Reading the entire SPI flash content (DATA.UF2) directly from ICHI takes a somewhat longer time.
