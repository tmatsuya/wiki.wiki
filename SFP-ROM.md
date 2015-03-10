#SFP+ モジュール内ROMについて

SFPやSFP+モジュール内にあるROMには，ベンダーや物理インターフェイスの種類に関する情報が記述されています．
NICのドライバーやASICはこれらを確認しますが，今回のFPGA演習では10G Base-SRを前提としているため，
特に回路上ではROMのアクセスを行いません．

## 1 - Linux ethtoolコマンドによるROMの確認

1-1. デコード済みモード (-m の後ろにNICインターフェイス名を指定する)

```
# ethtool -m eth1
	Identifier          : 0x03 (SFP)
	Extended identifier : 0x04 (GBIC/SFP defined by 2-wire interface ID)
	Connector           : 0x07 (LC)
	Transceiver codes   : 0x10 0x00 0x000x01 0x00 0x00 0x00 0x00
	                    :  => 10G Ethernet: 10G Base-SR
	                    :  => Ethernet: 1000BASE-SX
	Encoding            : 0x06 (64B/66B)
	BR, Nominal         : 10300MBd
	Rate identifier     : 0x02 (8/4/2G Rx Rate_Select only)
	Length (SMF,km)     : 0km
	Length (SMF)        : 0m
	Length (50um)       : 80m
	Length (62.5um)     : 30m
	Length (Copper)     : 0m
	Length (OM3)        : 300m
	Laser wavelength    : 850nm
	Vendor name         : Intel Corp      
	Vendor OUI          : 00:1b:21
	Vendor PN           : FTLX8571D3BCV-IT
	Vendor rev          : A   
# 
```

1-2. 16進数ダンプモード

```
# ethtool -m eth1 hex on
Offset		Values
------		------
0x0000:		03 04 07 10 00 00 01 00 00 00 00 06 67 02 00 00 
0x0010:		08 03 00 1e 49 6e 74 65 6c 20 43 6f 72 70 20 20 
0x0020:		20 20 20 20 00 00 1b 21 46 54 4c 58 38 35 37 31 
0x0030:		44 33 42 43 56 2d 49 54 41 20 20 20 03 52 00 88 
0x0040:		00 3a 00 00 41 51 46 31 4a 5a 30 20 20 20 20 20 
0x0050:		20 20 20 20 31 33 31 30 31 31 20 20 68 fa 03 03 
0x0060:		00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
0x0070:		00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
・・・・・・・・・・・・・・・・・・・・・・・・・・・・・・・・・
# 
```

<A Href="https://github.com/tmatsuya/wiki/wiki/FPGA_10G">戻る</A>