## Optical coherence tomography

### diagnostic procedure

Optical coherence tomography (OCT) is a cross-sectional imaging technique that uses lasers to measure the absorption of optical media. This is used as standard to visualise layers of the retina. With the help of special optics, it is also possible to visualise the cornea, for example (anterior segment OCT). Different imaging modalities are distinguished. It is possible to take images of the optic nerve head (optic disc OCT) and the point of sharpest vision (macular OCT).

The file formats of the examination are specially developed and vary depending on the manufacturer. However, the special formats can be transformed into a DICOM format.


### devices (examples)

| manufacturer | device (example) | software | data format |
| --- | --- | --- | --- |
| Heidelberg Engineering | Spectralis | HEYEX | -e2e <br> -DICOM|
| TopCon | Triton | IMAGEnet | -fds <br> -fda <br> -DICOM |
| Zeiss | ZirrusElite | Zeiss Calypso -| DICOM |

### format

OCT image database (oct_file)

| variable | data type | unit | example |
| --- | --- | --- | --- |
| ID | integer | -  | 28320912 |
| Eye | String | Class: <br> - OD <br> - OS  | OD |
| oct_date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| device | String | -  | Spectralis |
| modality | String | Class: <br> - Macula  <br> - Optic_nerve  <br> - Aterior_Segment  <br> - other | Macula |
| file\_name | String | -  | "3492948_94848.dcm" |
| file | Dicom | - |  3492948_94848.dcm |

OCT findings (oct finding)

| variable | data type | unit | example |
| --- | --- | --- | --- |
| ID | integer | - | 28320912 |
| Eye | String | Class: <br> - OD <br> - OS  | OD |
| oct_date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| finding | String | -  | "Foveale Senke intakt, keine subretinale Flüssigkeit …" |