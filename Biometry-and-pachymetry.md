## Biometry and pachymetry

### Explanation of the diagnostic procedure

Biometry is used to measure the eye and determine its optical properties. In practice, this is often done in preparation for cataract surgery. The eye measurements are used to calculate which artificial lens will be implanted in the eye during surgery.

The axial length of the eye (axial_length), the thickness of the cornea (CCT, central corneal thickness), the anterior chamber depth (ACD), the vitreous chamber depth (VCD) and lens thickness (LT) are measured. In addition, the vertical (K1) and horizontal (K2) corneal diameters are determined, each at an angle in degrees (°). The diameters can also be expressed in dioptres (Dpt).

The measurement of the diameter of the eye can also be done by ultrasound examination. The measurement procedure that determines the corneal thickness is called pachymetry and can be carried out by several devices (Grehn 2019, p. 149).

### devices (example)

Biometrie

| Hersteller | Gerät (Beispiel) | Software | Dateiformat |
| --- | --- | --- | --- |
| Haag Streit | Lenstar | Stand-Alone-Device | -pdf |
| Nidek | AL-Scan | Stand-Alone-Device | -pdf |
| Tomey | OA 2000 | Stand-Alone-Device | -pdf |
| Topcon | Aladdin | Stand-Alone-Device | -pdf |
| Zeiss | IOL-Master | -Stand-Alone-Device <br> -Verbindung zu Zeiss Forum möglich | -pdf |
| Ziemer | Galilei | Stand-Alone-Device | -pdf |

### format

| Variable | datatype | unit | example |
| --- | --- | --- | --- |
| ID | integer | - | 28320912 |
| Eye | String | Class: <br> - OD <br> - OS | OD |
| date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| device | String |-  | IOL Master | 
| k1 | float | mm | 11,5 |
| k1\_angle | float | ° | 101 |
| k2 | float | Dpt | 41 |
| k2\_angle | float | ° | 21 |
| k\_measure | string | Class: <br> - mm <br> - Dpt | mm  |
| cct | float | µm | 550 |
| axial\_length | float | mm | 23,22 |
| acd | float | mm | 3,5 |
| lt | float | mm | 3,5 |
| vcd | float | mm | 15,6 |