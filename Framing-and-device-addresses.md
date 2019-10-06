* Slaves always listen to the bus. Only the master is entitled to initiate data transfers.
* The transmission of data is organized in packets which always consist of
  * one address (1 byte),
  * any number of data bytes and 
  * a checksum (1 byte) (see [Checksums](#checksums)).
* Data bytes are optional: the smallest allowable packet consists of address and checksum.
* The master is required to send packets as a continuous string of bytes.
* For the slave, a packet is considered received if
  1. since the last complete reception of a byte, a time of 1.5 bytes has elapsed,
  2. the packet address matches the slave's own address and
  3. the checksum is correct.
* The slave is allowed to send its answer in non-continuous chunks.
* For the master, a packet is considered received when
  1. the expected number of bytes is available,
  2. the checksum is correct and
  3. the maximum response time has not been exceeded.
* If Condition 1 detects the receipt of a packet, but condition 2 or 3 is violated, the packet is discarded.
* The master must ensure that between two successive transfers in which more than one slave is involved, a minimum time interval of 1.5 frames is maintained. This is the case, if
  * Slave A sends a response packet and the master sends a new packet to slave B or if
  * The master has sent a broadcast. In this case, attention must be paid to the minimum delay before each new packet. Practically the master must wait longer than that to account for processing time in the slave. 



* The maximum response time should be appropriately selected in view of the capabilities of the slave devices. If a slave does not respond to a request within the permissible time, it must be regarded as failed.
* If a slave has received a packet and it is not a broadcast packet, it has to send a response as soon as possible. The master has to wait for the answer before sending a new packet. If the slave has to perform time-consuming calculations to answer a request, this must be divided into two requests (first request: process begins, second request: result is transmitted)

=== Address ===
The address is the beginning of every packet. The protocol provides for the use of 1 or 2 bytes as the device address, which allows a maximum of 127 or 32767 bus users. However, the actual maximum number is much more limited by the performance of the bus drivers.

All devices in the bus must have an address of the same length.

If an address with 2 bytes length is used, the low byte is at position 0 of the packet and at position 1 is the high byte of the address (little endian).

=== Checksum ===
* A slave can use one of the checksums in the table below (the list can be expanded, see [[Checksum]]). The checksum is always 1 byte long.
* In production systems, the master should know the used checksum instead of having to find it out during operation.
* For diagnostic purposes, the used checksum can be found by sending to the slave ping packets (packet without data) until it responds with a readable response. To verify the result, the [[# Device Info | Deviceinfo Command]] can be used.

Supported checksum algorithms:
{| class="wikitable"
|-
! ID !! Länge !! Prüfsumme 
|-
| 0x00 || 1 Byte || XOR-basierte Prüfsumme (unsicher, Einsatz nur während Debugging empfohlen)
|-
| 0x01 || 1 Byte || CRC-8 I-Code 
|}

Obwohl es grundsätzlich möglich ist, dass Slaves verschiedene Checksummen verwenden, ist es aus praktischen Gründen vorzuziehen, dass alle Geräte die gleiche Checksumme benutzen. Dies wird zu einer Notwendigkeit, wenn Broadcasts zum Einsatz kommen.

=== Device addresses ===
{| class="wikitable"
|-
!colspan="2"|Adresslänge !! rowspan="2"|
|-
!  1-Byte !! 2-byte 
|-
| 0x00             || 0x00 0x00 || Broadcast an alle Slaves                      
|-
| 0x01 ... 0x7F  || 0x00 0x01 ... 0x7F 0xFF || gültige Slave-Adressen                       
|-
| 0x80             || 0x80 0x00 || ungültig                                       
|-
| 0x81 ... 0xFF  || 0x80 0x01 ... 0xFF 0xFF || Master-Adressen mit eincodiertem Absender  
|}
