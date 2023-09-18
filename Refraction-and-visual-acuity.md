# Refraction and visual acuity

## diagnostic procedure

Refraction in ophthalmology deals with the measurement of the refractive index of optical media of the eye to the axial length of the eye (Grehn 2019, pp. 46-50). It is performed to correct refractive errors using lenses to produce a sharp image on the retina. The result of the refraction are values (in diopters) for spherical and toric deviation as well as an angle for toric deviation, which can be used to make spectacles. A distinction is made between objective (without patient feedback, e.g. autorefractometer, skiascopy) and subjective methods (with patient feedback). The subjective measurement can be carried out for each eye at near and distance, although distance ist the standard method.

The visual acuity (corresponds to the visual acuity, in this case as so-called "minimum separabile") describes the highest resolving power of the eye. In the case of Landolt rings (appearance like a "c") it is the distance of the aperture in minutes of arc divided by the examination distance. It is given either as a fraction or a decimal. It should be noted that there are also different units of measurement here (e.g. logmar). In practice, a distinction is made between measuring visual acuity without correction (sine correctione, sc), with correction of the refractive error (cum correctione, cc) and with correction using the patient's own glasses (ssc). Visual acuity is measured at a distance of 1 metre (near visual acuity) or 4 metres (far visual acuity), and in the case of reduced visual acuity, charts are used.

The visual acuity is given together with the determined refraction. The data type of the visual acuity should be specified as a string. In practice, information such as "counting fingers", "light perception" (=lux) or "no light perception" (=nulla lux) is given as visual acuity if it can no longer be recorded with visual acuity charts.

## devices (examples)

Autorefractometer

| manufacturer | software | format |
| --- | --- | --- |
| Nidek | Stand-alone-Device | - printout |

### format

| variable | data type | unit | example |
| --- | --- | --- | --- |
| ID | integer | - | 28320912 |
| eye | String | Class: <br> - OD <br> - OS | OD |
| date | Date | dd.mm.yyyy.hh.mm.ss | 22.02.2022.06.22.15 |
| refraction\_type | String | Class: <br> - subjective near <br> - subjective far <br> - retinoscopy <br> - autorefraction <br> - other |  Subjective near |
| ref\_device | String | -  | Nidek AR-F Typ C |
| spheric | Float | dpt | +2,0 |
| cyclindric | Float | dpt | +1,0 |
| angle | integer | ° | 22 |
| visual\_acuity | string | - | 0,2 |
| visual\_acuity\_class | string | Class: <br> - logmar <br> - snellen <br> - ETDRS  | snellen |