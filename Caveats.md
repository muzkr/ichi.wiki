
## The "X" Record (0x08002700 - 0x08002800)

Thanks to [@Tunas1337](https://github.com/Tunas1337) and [@armel](https://github.com/armel) for providing the information!

The final page (256 bytes, 0x08002700-0x08002800) of the bootloader region stores some data, which I'll temporarily refer to as the X record. 
It appears that the X record is specific (unique) to each unit.
It's believed that the stock firmware checks the X record during runtime. If the check fails, the stock firmware stops responding, and the screen displays black-and-white horizontal stripes.

![](images/stock_fw_strips.png)

Therefore, it is wise to keep the X record intact for each unit.

Note: The bootloader read via Ichi (BL.UF2) contains the X record. Therefore, the backed-up bootloader can only be applied to this specific device. Alternatively, after removing the last 256 bytes (X record), it can be applied to other devices.

> [!NOTE]
> The stock bootloaders in the `archive` folder of this repository have had the X record stripped.

> [!NOTE]
> The [Moto](https://github.com/muzkr/moto) bootloader does not overwrite the X record.

## The Calibration Data

> [!TIP]
> This section applies only to stock firmware or third-party firmware using the same data layout as stock firmware.

The stock firmware stores calibration data at address 0x10000 in the SPI flash, with a length of 400 bytes. 

> [!CAUTION]
> Calibration data is unique to each unit. Once lost, it is virtually impossible to recover.

See also [here](./Tinkering-with-Data-Storage#extraction-and-recovery-of-calibration-data).
