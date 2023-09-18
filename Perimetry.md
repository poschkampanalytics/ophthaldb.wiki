# diagnostic procedure

The perimetry is a procedure in which the size of the area that the eye can perceive is examined. A general distinction can be made between static (threshold perimetry) and kinetic (e.g. Goldmann perimetry) peri_methods. Threshold perimetry examines the perception of light intensities in dB and Goldmann perimetry examines the limits of the visual field, i.e. determines the edge of optical perception. In clinical practice, threshold perimetry is of the greatest importance in glaucoma diagnosis.

It is possible to have a summary of the examination printed out as a pdf, whereby the examination modes are very variable for different questions. The findings are not standardised, but are listed by the doctor in the form of a text for each eye (peri_od, peri_os). The data formats are partly standardised (e.g. as HFA file), but can only be exported and imported in a cumbersome way, which is why exporting and passing on the information has not been common practice so far.

# devices

| Manufacturer | device (example) | software | format |
| --- | --- | --- | --- |
| Haag Streit | Octopus | EyeSuite | -Dicom <br> -pdf |
| Zeiss | Humphrey Field Analyzer | -HFA System <br> -Zeiss Forum (Verbindung möglich) | -Dicom <br> -hfa <br> -pdf |

# format

## finding database 

| variable | data type | unit | example |
| --- | --- | --- | --- |
| id | integer | - | 28320912 |
| eye | String | Class: <br> - OD <br> - OS  | OD |
| date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| device | String | - | Octopus |
| method | String | -  | Schwelle 30° |
| finding | String | -  | MD 9,8 dB, falsch pos. 1/17, falsch neg. 3/17 … |
