; readClustersFAT12:   IN=> ES:DI=SEG:OFF, AX=Cluster; OUT=> CF
; readClustersFAT16:   IN=> ES:DI=SEG:OFF, AX=Cluster; OUT=> CF
; readClusters:        IN=> ES:DI=SEG:OFF, AX=Cluster; OUT=> CF
; removeClustersFAT12: IN=> AX=Cluster; OUT=> CF
; removeClustersFAT16: IN=> AX=Cluster; OUT=> CF
; removeClusters:      IN=> AX=Cluster; OUT=> CF
; writeClustersFAT12:  IN=> ES:DI=SEG:OFF, AX:DX=Hi:Lo; OUT=> CX=NUM, CF
; writeClustersFAT16:  IN=> ES:DI=SEG:OFF, AX:DX=Hi:Lo; OUT=> CX=NUM, CF
; writeClusters:       IN=> ES:DI=SEG:OFF, AX:DX=Hi:Lo; OUT=> CX=NUM, CF


## readClustersFAT12
Load the **FAT12** table into memory, then follow the cluster chain and load into 
* IN: `ES:DI, AX` = Where to load the contents of the clusters into memory, Starting cluster
* OUT: `CF` = Carry flag set on error
