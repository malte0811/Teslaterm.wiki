Firmware updates can be provided to the UD3 through Teslaterm using the same connection used for normal operations. This
avoids having to pull the UD3 from the coil for every update, making firmware updates "in the field" feasible. To
install a new version of the firmware, connect to the UD3 and drag&drop the `cyacd` file from the UD3 build in
`UD3_???.cydsn/CortexM3/ARM_GCC_541/Release` into Teslaterm. Teslaterm will program the UD3 and reconnect after the
update.

Note that Teslaterm 3.1.0 and below does not support bootloading on Fibernet connections. For these the file has to be
uploaded to the Fibernet board using FTP.
