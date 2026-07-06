## Notes on the PDL Encoding of Text Parts
The files taken from the Perseus Digital Library encode text parts with `<div type="textpart">` tags, adding different `@subtype` attributes. For the creation of co-occurrence networks, not all `<div type="textpart">` elements are relevant. Therefore, the following overview determines `@subtype` attributes in `<div type="textpart">` elements relevant to the creation of the network data.

## Elements Relevant to Co-occurrence Networks
### Tragedies  
#### Elements in Alphabetical Order  
  * `<div type="textpart" subtype="choral">`
  * `<div type="textpart" subtype="episode">`
### Old  Comedies
#### Elements in Alphabetical Order  
  * `<div type="textpart" subtype="Agon">`
  * `<div type="textpart" subtype="Choral">`
  * `<div type="textpart" subtype="Episode">`
  * `<div type="textpart" subtype="Exodus">`
  * `<div type="textpart" subtype="Lyric-Scene">`
  * `<div type="textpart" subtype="Parabasis">` _(uppercase!)_
  * `<div type="textpart" subtype="Parodos">`
  * `<div type="textpart" subtype="Prologue">` _(uppercase!)_  

#### Elements in Typical Order  
  * Prologue (iambic trimeters, sometimes including a song)
  * Parodos (usually strophic songs, recitative iambic, trochaic, or anapaestic tetrameters, often ending with a pnigos that consists of dimeter verses)
  * Agon (often a epirrhematic syzygy that consists of a song, a speech or epirrhema in iambic, trochaic, or anapaestic tetrameters, a song, a speech or antepirrhema in iambic, trochaic, or anapaestic tetrameters; in some plays iambic trimeters are found insted of an epirrhematic syzygy)
  * Parabasis (a speech in – usually anapaestic – tetrameters, an epirrhematic syzygy)
  * Episodes (usually iambic trimeters) / lyric scenes
  * Exodos (iambic, trochaic, or anapaestic tatrameters)  

Note that there might also be more than one parabasis or similar.

### New Comedies
* `<div n="1" type="act">` (The value of `@n` changes.)

## Elements Rather Irrelevant to Co-occurrence Networks
### Tragedies
* _(related subtypes)_ 
  * `<div type="textpart" subtype="strophe">`
  * `<div type="textpart" subtype="antistrophe">`
* _(single)_
  * `<div type="textpart" subtype="anapests">`
  * `<div type="textpart" subtype="close">`
  * `<div type="textpart" subtype="dialogue">`
  * `<div type="textpart" subtype="ephymn">`
  * `<div type="textpart" subtype="ephymn.">` _(Aeschylus,_ Agamemnon _)_
  * `<div type="textpart" subtype="ephymnion">` _(Aeschylus,_ Suppliant Woman _)_
  * `<div type="textpart" subtype="epode">`
  * `<div type="textpart" subtype="hexameter">`
  * `<div type="textpart" subtype="iambics">`
  * `<div type="textpart" subtype="kommos">`
  * `<div type="textpart" subtype="lyric">`
  * `<div type="textpart" subtype="mesode">`
  * `<div type="textpart" subtype="trochees">`
  * `<div type="textpart" subtype="trochaic">`

### Old Comedies
* _(related subtypes)_
  * `<div type="textpart" subtype="epirrhema">` _(Acharnenses)_
  * `<div type="textpart" subtype="epirrheme">` _(Aves, Equites, Lysistrata, Nubes, Pax, Thesmophoriazusae, Vespae)_
  * `<div type="textpart" subtype="Epirrheme">` _(Equites, Ranae)_
  * `<div type="textpart" subtype="antepirrheme">` _(Aves, Equites, Lysistrata, Nubes, Pax, Vespae)_
* _(related subtypes)_
  * `<div type="textpart" subtype="proepirrheme">` _(Vespae)_
  * `<div type="textpart" subtype="antiproepirrheme">` _(Vespae)_
* _(related subtypes)_ 
  * `<div type="textpart" subtype="katakeleusmenos">` _(Aves, Lysistrata, Nubes, Thesmophoriazusae, Vespae)_
  * `<div type="textpart" subtype="katakeleusmos">` _(Aves, Equites, Pax)_
  * `<div type="textpart" subtype="Katakeleusmos">` _(Equites, Ranae)_
  * `<div type="textpart" subtype="antikatakeleusmenos">` _(Aves, Lysistrata, Nubes, Vespae)_
  * `<div type="textpart" subtype="antikatakeleusmos">` _(Aves, Equites)_
  * `<div type="textpart" subtype="Antikatakeleusmos">` _(Equites, Ranae)_
* _(related subtypes)_ 
  * `<div type="textpart" subtype="pnigos">` _(Aves, Equites, Lysistrata, Nubes, Pax, Thesmophoriazusae, Vespae)_
  * `<div type="textpart" subtype="Pnigos">` _(Ranae)_
  * `<div type="textpart" subtype="antipnigos">` _(Aves, Equites, Lysistrata, Nubes, Pax, Vespae)_
  * `<div type="textpart" subtype="Antipnigos">` _(Ranae)_
* _(related subtypes)_ 
  * `<div type="textpart" subtype="prelude">`
  * `<div type="textpart" subtype="antiprelude">`
* _(related subtypes)_ 
  * `<div type="textpart" subtype="strophe">`
  * `<div type="textpart" subtype="antistrophe">`
* _(single, in alphabetical order)_
  * `<div type="textpart" subtype="anapests">`
  * `<div type="textpart" subtype="dactyls">`
  * `<div type="textpart" subtype="elegiacs">`
  * `<div type="textpart" subtype="iambics">`
  * `<div type="textpart" subtype="lyric">`
  * `<div type="textpart" subtype="monody">`
  * `<div type="textpart" subtype="parabasis">` _(lowercase!)_
  * `<div type="textpart" subtype="proagon">`
  * `<div type="textpart" subtype="prologue">` _(lowercase!)_
  * `<div type="textpart" subtype="sphragis">`
  * `<div type="textpart" subtype="tetrameters">`
  * `<div type="textpart" subtype="trochees">`

### New Comedies
* none

## Remarks
Note that we use those subtypes that are generally suitable for the segmentation of all the plays in GreekDraCor. In individual plays, some changes in metre may indicate changes in character configurations or co-occurrences. However, as the respective metre does not generally indicate such changes in all plays in the corpus, we do not consider it for the overall segmentation strategy. As the metrical information is available in the files via the `@subtype` attributes or via `@n` or `@met` attributes, please note that you may use that information to adapt the network data based on your research question.

## Appendix
### Structure of Aristophanes’ Comedies
The following overview is based on Gelzer (1979). It gives the overall structure for Aristophanes’ comedies and the related PDL encoding. Note that the overview only gives the structure at the first level.  
Overall, the PDL files encoded the structure at the highest level as suggested by Gelzer (1979), with the verse lines occasionally differing one or two lines, most probably due to a different textual basis. However, note the difference in structure for “Acharnenses” and “Ecclesiazusae”.

#### Acharnenses
1. Prologue (1–203) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (204–241) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episode including a song (“Sprechszene mit Lied”) (242–279) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Agon (280–346) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (347–488) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (489–625) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Parabasis (626–718) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode (719–835) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (836–859) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (860–928) – PDL: `<div type="textpart" subtype="Episode">`
1. Lyric scene (929–951) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (952–970) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (971–999) – PDL: `<div type="textpart" subtype="Choral">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (1000–1142) – PDL: `<div type="textpart" subtype="Lyric-Scene">` (1000–1068), `<div type="textpart" subtype="Episode">` (1069–1173)
1. Choral (1143–1173) – PDL: see above.
1. Episode (1174–1226) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1227–1234) – PDL: `<div type="textpart" subtype="Exodus">` 

#### Equites
1. Prologue (1–241) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (242–283) – PDL: `<div type="textpart" subtype="Parodos">`
1. Epirrhematic agon (284–460) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (461–497) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (498–610) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (611–755) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Epirrhematic agon (756–941) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (942–972) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (973–996) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (997–1110) – PDL: `<div type="textpart" subtype="Episode">`
1. Kommos (1111–1150) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1151–1263) – PDL: `<div type="textpart" subtype="Episode">`
1. Syzygy, parabasis (1264–1315) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Tetrametric scene (“Langversszene”) (1316–1334) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1335–1408) – PDL: `<div type="textpart" subtype="Episode">`

#### Nubes
1. Prologue (1–262) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (263–355) – PDL: `<div type="textpart" subtype="Parodos">`
1. Tetrametric scene including a lyric dialogue (“Langversszene mit lyr. Dialog”) (356–477) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (478–509) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (510–626) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (627–888) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Epirrhematic agon (889–1104) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (1105–1112) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric recitative, parabasis (“Langversrezitation (verkürzte Nebenparabase)”) (1113–1130) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating songs (“Sprechszenen mit trennenden Liedchen”) (1131–1302) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Choral (1303–1320) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1321–1344) – PDL: `<div type="textpart" subtype="Episode">`
1. Epirrhematic agon (1345–1451) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (1452–1509) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1510) – PDL: `<div type="textpart" subtype="Exodus">`

#### Vespae
1. Prologue (1–229) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (230–333) – PDL: `<div type="textpart" subtype="Parodos">`
1. Epirrhematic agon (334–402) – PDL: `<div type="textpart" subtype="Agon">`
1. Syzygy (403–525) – PDL: `<div type="textpart" subtype="Choral">`
1. Epirrhematic Agon (526–728) – PDL: `<div type="textpart" subtype="Agon">`
1. Lyric dialogue (729–759) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (760–862) – PDL: `<div type="textpart" subtype="Episode">`
1. Lyric scene (863–890) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (891–1008) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (1009–1121) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode (1122–1264) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral and recitative, parabasis(?) (1265–1291) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1292–1449) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (1450–1473) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode including a lyric dialogue (1474–1515) – PDL: `div type="textpart" subtype="Episode">`
1. Exodos (1516–1537) – PDL: `<div type="textpart" subtype="Exodus">`

#### Pax
1. Prologue (1–300) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (301–345) – PDL: `<div type="textpart" subtype="Parodos">`
1. Mixed passage (346–656: 346–425, 426–507, 508–581, 582–656) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (657–728) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (729–818) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (819–921) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (922–1126) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Syzygy, parabasis (1127–1190) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode (1191–1304) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1305–1359) – PDL: `<div type="textpart" subtype="Exodus">`

#### Aves
1. Prologos (1–208) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (209–326) – PDL: `<div type="textpart" subtype="Parodos">`
1. Epirrhematic agon (327–399) – PDL: `<div type="textpart" subtype="Agon">`
1. Lyric dialogue (400–433) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (434–450) – PDL: `<div type="textpart" subtype="Episode">`
1. Epirrhematic agon (451–626) – PDL: `<div type="textpart" subtype="Agon">`
1. Lyric scene (627–638) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Mixed passage (639–675: 639–657, 658–660, 661–675) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (676–800) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (801–1057) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Syzygy, parabasis (1058–1117) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (1118–1312) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Lyric dialogue (1313–1334) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1335–1469) – PDL: `<div type="textpart" subtype="Episode">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (1470–1705) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (1706–1719) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1720–1765) – PDL: `<div type="textpart" subtype="Exodus">`

#### Thesmophoriazusae
1. Prologue (1–294) – PDL: `<div type="textpart" subtype="Prologue">`
1. Ritual scene (295–371) – PDL: `<div type="textpart" subtype="Parodos">`
1. Mixed passage (372–573: 372–433, 434–458, 459–519, 520–573) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (574–654) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric scene including a song (“Langversszene mit Lied”) (655–688) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (689–698) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric scene including songs (“Langversszenen mit Liedern”) (699–727) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (728–784) – PDL: `<div type="textpart" subtype="Episode">`
1. Parabasis (785–845) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode (846–946) – PDL: `<div type="textpart" subtype="Episode">`
1. Lyric scene (947–1000) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode including monodies (1001–1135) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Choral (1136–1159) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (1160–1226) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1227–1231) – PDL: `<div type="textpart" subtype="Exodus">`

#### Lysistrata
1. Prologue (1–253) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (254–386) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episode (387–466) – PDL: `<div type="textpart" subtype="Episode">`
1. Epirrhematic agon (467–607) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (608–613) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric scene, parabasis (“Langversszene (abgewandelte Parabase)”) (614–705) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (706–780) – PDL: `<div type="textpart" subtype="Episode">`
1. Lyric scene (781–828) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode with separating lyric dialogue (“Sprechszene mit trennendem lyr. Dialog”) (829–1013) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Tetrametric scene (“Langversszene”) (1014–1042) – PDL: `<div type="textpart" subtype="Choral">`
1. Mixed passage (1043–1215: 1043–1071, 1072–1188, 1189–1215) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode with dance songs and tetrameters (“Sprechszene mit Tanzliedern und Langversen”) (1216–1320) – PDL: `<div type="textpart" subtype="Lyric-Scene">`

#### Ranae
1. Prologue (1–315) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (316–459) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episodes with separating strophes (“Sprechszenen mit trennenden Strophen”) (460–673) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Syzygy (674–737) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode, second prologue (738–813) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (814–829) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode with hymn (“Sprechszene mit Hymnus”) (830–894) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Epirrhematic agon (895–1098) – PDL: `<div type="textpart" subtype="Agon">`
1. Choral (1099–1118) – PDL: `<div type="textpart" subtype="Choral">`
1. Episodes with separating songs (“Sprechszenen mit trennenden Liedern”) (1119–1481) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Choral (1482–1499) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1500–1533) – PDL: `<div type="textpart" subtype="Exodus">`

#### Plutus
1. Prologue (1–252) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (253–289) – PDL: `<div type="textpart" subtype="Parodos">`
1. Lyric dialogue (290–321) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (322–486) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric scene (“Langversszene (halber ep. Agon, verkürzt)”) (487–618) – PDL: `<div type="textpart" subtype="Agon">`
1. Episode (619–626) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (627–770) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (771–801) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (802–958) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (959–1096) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (1097–1170) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode (1171–1207) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1208–1209) – PDL: `<div type="textpart" subtype="Exodus">`

#### Ecclesiazusae
1. Prologue (1–284) – PDL: `<div type="textpart" subtype="Prologue">`
1. Tetrametric scene, exodos (“Langversszene (Exodos statt Parodos)”) (285–310) – PDL: `<div type="textpart" subtype="Exodus">`
1. Episode (311–477) – PDL: `<div type="textpart" subtype="Episode">`
1. Tetrametric scene, parodos (“Langversszene (Epiparodos)”) (478–503) – PDL: `<div type="textpart" subtype="Parodos">`
1. Mixed passage (504–729: 504–570, 571–709, 710–729) – PDL: `<div type="textpart" subtype="Choral">` (504–570) + <div type="textpart" subtype="Agon"> (571–729)
1. Episode (730–876) – PDL: `<div type="textpart" subtype="Episode">`
1. Episode with lyric passages (“Sprechszene mit lyr. Einlagen”) (877–1111) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (1112–1153) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral recitative, parabasis (“Chorrezitation (verkürzte Nebenparabase)”) (1154–1162) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Exodos (1163–1183) – PDL: `<div type="textpart" subtype="Exodus">`





## Literature
Gelzer, Thomas: Nachträge: Aristophanes. In: RE. Supplement 12 (1979), col. 1392–1569. _([digitisation](https://elexikon.ch/RE/SXII_1393))_    
Henderson, Jeffrey: Introduction. In: Aristophanes: Acharnians. Knights. Edited and translated by Jeffrey Henderson. Cambridge, MA; London: Harvard University Press 1998 (Loeb Classical Library 178), pp. 1–39.  
Parker, L. P. E.: The Songs of Aristophanes. Oxford: Clarendon Press 1997.

_written by Julia Jennifer Beine_
