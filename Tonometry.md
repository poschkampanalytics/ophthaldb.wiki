# diagnostic procedure

Tonometry is used to measure intraocular pressure. There are several methods for measuring intraocular pressure. The most common are non-contact tonometry (NCT, via air blast), applanatory tonometry (with a stamp that slightly presses the eye), ballistic tonometry (here a small pin shoots against the eye, e.g. iCare® tonometry) and palpatory tonometry via pressure with the fingers on the eye (Grehn 2019, pp. 416-418). The pressure is indicated in mm of mercury column (mmHg) and is physiologically in the range of 8 to 21 mmHg. Because palpatory tonometry is descriptive (e.g. normotonic), the information is given as text.

# devices

NCT Tonometry

| Manufacturer | device (example) | software | data format |
| --- | --- | --- | --- |
| Nidek | TonoRef III® | Stand-alone-Device | - printout |
| Oculus | Corvis ® | Stand-alone-Device | - printout <br> -pdf (via email) |
| Tomey | NCT FT-1000 | Stand-alone-Device |  - printout |

applanatory tonometry

| Manufacturer | device (example) | software | data format |
| --- | --- | --- | --- |
| Takagi | - | -  | - |

# format 

| variable | data type | unit | example |
| --- | --- | --- | --- |
| id | integer | - | 15147665 |
| eye | String | Class: <br> - OD <br> - OS  | OS  |
| date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| tono_method | String | Class: <br> - NCT <br> - applanatory <br> - ballistic <br> - palpatoric | ballistic |
| tono_device | String | - | iCare-Tonometer |
| tono_od | string | - | 14 mmHg |
| tono_os | String | - | normoton |