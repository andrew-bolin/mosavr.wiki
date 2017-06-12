I'm using [PCA9500](http://www.nxp.com/documents/data_sheet/PCA9500.pdf) chips for now, but any micro with I2C could easily be programmed to be compatible.

**This is all VERY preliminary!**

**For comment only.**


# Identification

Address: 0x50 + module number

Note: Write enable signal on chip.

| Byte | Function |
| ---- | -------- |
0	Magic Number (some fixed constant to "ensure" we are not just some random other device)
1	
2	
3	Bus Protocol Version # (allows future version to use different mapping)
4	Module type (bitfield - in,dsp,out, etc)
5	Number of channels (half?/byte bitfield, one bit set for each 2 channels) ???
6	
7	
8	
?	Module Name
	# Channels
	Manufacturer
	Power Requirement?
	User Config (Module defined)

# Control

Address: 0x20 + module number

| Bit | Function |
| --- | -------- |
| 0   | Module Enable |
| etc | TBA |
