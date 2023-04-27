Expanded floor maps are stored in a 17 by 26 array of bytes, where each pair of rows are separated by 6 pad bytes `0x6b 0x20 0x20 0x20 0x20 0x6b` in order to make the stride between the rows 32 bytes (one VDP screen line).

The bits in the bytes are as follows:
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | U | n | n | n | n |

The `U` bit indicates if the map tile is unvisited.  Unvisited tiles are either invisible or rendered in blue on the map screen, depending on whether or not the map object has been obtained.

The `nnnn` bits indicate the tile type according to the following schema:

![maptiles](https://user-images.githubusercontent.com/411296/234990121-bfe25eaa-4df5-4d03-ae09-74fdd96a1453.png)

* 0-6: Corridors with different connection configurations
* 7: Normal room with monsters / treasures
* 8: Staircase room (ascending)
* 9: Staircase room (descending)
* 10: Fountain
* 11: Blank (not accessible)
* 12-15: Not used