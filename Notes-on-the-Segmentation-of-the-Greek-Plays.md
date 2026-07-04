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

## Elements Rather Irrelevant to Co-occurrence Networks
### Tragedies
* _(related subtypes)_ 
  * `<div type="textpart" subtype="strophe">`
  * `<div type="textpart" subtype="antistrophe">`
* _(single)_
  * `<div type="textpart" subtype="ephymn">`
  * `<div type="textpart" subtype="ephymn.">` _(Aeschylus,_ Agamemnon _)_
  * `<div type="textpart" subtype="ephymnion">` _(Aeschylus,_ Suppliant Woman _)_
  * `<div type="textpart" subtype="epode">`
  * `<div type="textpart" subtype="mesode">`
* _(single, to be checked)_ 
  * `<div type="textpart" subtype="anapests">`
  * `<div type="textpart" subtype="close">`
  * `<div type="textpart" subtype="dialogue">`
  * `<div type="textpart" subtype="hexameter">`
  * `<div type="textpart" subtype="kommos">`
  * `<div type="textpart" subtype="lyric">`
  * `<div type="textpart" subtype="trochees">`
  * `<div type="textpart" subtype="trochaic">`

### Comedies
* _(related subtypes)_ 
  * `<div type="textpart" subtype="epirrheme">`
  * `<div type="textpart" subtype="Epirrheme">` _(Frogs, Knights)_
  * `<div type="textpart" subtype="antepirrheme">`
* _(related subtypes)_ 
  * `<div type="textpart" subtype="katakeleusmenos">`
  * `<div type="textpart" subtype="Katakeleusmenos">`
  * `<div type="textpart" subtype="katakeleusmos">` _(Knights)_
  * `<div type="textpart" subtype="Katakeleusmos">` _(Knights, Frogs)_

  * `<div type="textpart" subtype="antikatakeleusmenos">` 
  * `<div type="textpart" subtype="antikatakeleusmos">` _(Knights)_
  * `<div type="textpart" subtype="Antikatakeleusmos">` _(Knights, Frogs)_
* _(related subtypes)_ 
  * `<div type="textpart" subtype="pnigos">`
  * `<div type="textpart" subtype="Pnigos">` _(Frogs)_
  * `<div type="textpart" subtype="antipnigos">`
  * `<div type="textpart" subtype="Antipnigos">` _(Frogs)_
* _(related subtypes)_ 
  * `<div type="textpart" subtype="prelude">`
  * `<div type="textpart" subtype="antiprelude">`
* _(related subtypes)_  
  * `<div type="textpart" subtype="proepirrheme">`
  * `<div type="textpart" subtype="antiproepirrheme">`
* _(related subtypes)_ 
  * `<div type="textpart" subtype="strophe">`
  * `<div type="textpart" subtype="antistrophe">`
* _(single)_
  * `<div type="textpart" subtype="parabasis">` _(lowercase!)_
  * `<div type="textpart" subtype="proagon">`
  * `<div type="textpart" subtype="sphragis">`

_The following subtypes need to be checked._  
_in alphabetical order_  
  * `<div type="textpart" subtype="anapests">`
  * `<div type="textpart" subtype="dactyls">`
  * `<div type="textpart" subtype="elegiacs">`
  * `<div type="textpart" subtype="iambics">`
  * `<div type="textpart" subtype="lyric">`
  * `<div type="textpart" subtype="monody">`
  * `<div type="textpart" subtype="prologue">` _(lowercase!)_
  * `<div type="textpart" subtype="tetrameters">`
  * `<div type="textpart" subtype="trochees">`

## Remarks
Note that we use those subtypes that are generally suitable for the segmentation of all the plays in GreekDraCor. In individual plays, some changes in metre may indicate changes in character configurations or co-occurrences. However, as the respective metre does not generally indicate such changes in all plays in the corpus, we do not consider it for the overall segmentation strategy. As the metrical information is available in the files via the `@subtype` attributes or via `@n` or `@met` attributes, please note that you may use that information to adapt the network data based on your research question.

## Appendix
### Structure of Aristophanes’ Comedies
The following overview is based on Gelzer (1979). It gives the overall structure for Aristophanes’ comedies and the related PDL encoding. Note that the overview only gives the structure at the first level.

#### Acharnenses
1. Prologue (1–203) – PDL: `<div type="textpart" subtype="Prologue">`
1. Parodos (204–241) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episode including a choral (242–279) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Agon (280–346) – PDL: `<div type="textpart" subtype="Parodos">`
1. Episodes with separating stanzas (347–488) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episodes with separating stanzas (489–625) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Parabasis (626–718) – PDL: `<div type="textpart" subtype="Parabasis">`
1. Episode (719–835) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (836–859) – PDL: `<div type="textpart" subtype="Choral">`
1. Episode (860–928) – PDL: `<div type="textpart" subtype="Episode">`
1. Lyric scene (929–951) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Episode (952–970) – PDL: `<div type="textpart" subtype="Episode">`
1. Choral (971–999) – PDL: `<div type="textpart" subtype="Choral">`
1. Episodes with separating stanzas (1000–1142) – PDL: `<div type="textpart" subtype="Lyric-Scene">`
1. Choral (1143–1173) – PDL: `?`
1. Episode (1174–1226) – PDL: `<div type="textpart" subtype="Episode">`
1. Exodos (1227–1234) – PDL: `<div type="textpart" subtype="Exodus">` 

#### Equites
1. Prologue (1–241)
1. Parodos (242–283)
1. Epirrhematic agon (284–460)
1. Episode (461–497)
1. Parabasis (498–610)
1. Episodes with separating stanzas (611–755)
1. Epirrhematic agon (756–941)
1. Episode (942–972)
1. Choral (973–996)
1. Episode (997–1110)
1. Kommos (1111–1150)
1. Episode (1151–1263)
1. Syzygy, parabasis (1264–1315)
1. Tetrametric episode (1316–1334)
1. Episode (1335–1408)

#### Nubes
1. Prologue (1–262)
1. Parodos (263–355)
1. Tetrametric episode including a lyric dialogue (356–477)
1. Episode (478–509)
1. Parabasis (510–626)
1. Episodes with separating stanzas (627–888)
1. Epirrhematic agon (889–1104)
1. Episode (1105–1112)
1. Tetrametric recitative, parabasis (1113–1130)
1. Episodes with separating stanzas (1131–1302)
1. Choral (1303–1320)
1. Episode (1321–1344)
1. Epirrhematic agon (1345–1451)
1. Episode (1452–1509)
1. Exodos (1510)

#### Vespae
1. Prologue (1–229)
1. Parodos (230–333)
1. Epirrhematic agon (334–402)
1. Syzygy (403–525)
1. Epirrhematic Agon (526–728)
1. Lyric dialogue (729–759)
1. Episode (760–862)
1. Lyric scene (863–890)
1. Episode (891–1008)
1. Parabasis (1009–1121)
1. Episode (1122–1264)
1. Choral and recitative, parabasis(?) (1265–1291)
1. Episode (1292–1449)
1. Choral (1450–1473)
1. Episode including a lyric dialogue (1474–1515)
1. Exodos (1516–1537)

#### Pax
1. Prologue (1–300)
1. Parodos (301–345)
1. Mixed passage (346–656: 346–425, 426–507, 508–581, 582–656)
1. Episode (657–728)
1. Parabasis (729–818)
1. Episodes with separating stanzas (819–921)
1. Episodes with separating stanzas (922–1126)
1. Syzygy, parabasis (1127–1190)
1. Episode (1191–1304)
1. Exodos (1305–1359)

#### Aves
1. Prologos (1–208)
1. Parodos (209–326)
1. Epirrhematic agon (327–399)
1. Lyric dialogue (400–433)
1. Episode (434–450)
1. Epirrhematic agon (451–626)
1. Lyric scene (627–638)
1. Mixed passage (639–675)
1. Parabasis (676–800)
1. Episodes with separating stanzas (801–1057)
1. Syzygy, parabasis (1058–1117)
1. Episodes with separating stanzas (1118–1312)
1. Lyric dialogue (1313–1334)
1. Episode (1335–1469)
1. Episodes with separating stanzas (1470–1705)
1. Episode (1706–1719)
1. Exodos (1720–1765)

#### Thesmophoriazusae
1. Prologue (1–294)
1. Ritual scene (295–371)
1. Mixed passage (372–573: 372–433, 434–458, 459–519, 520–573)
1. Episode (574–654)
1. Tetrametric scene including a song (655–688)
1. Episode (689–698)
1. Tetrametric scene including songs (699–727)
1. Episode (728–784)
1. Parabasis (785–845)
1. Episode (846–946)
1. Lyric scene (947–1000)
1. Episode including monodies (1001–1135)
1. Choral (1136–1159)
1. Episode (1160–1226)
1. Exodos (1227–1231)

#### Lysistrata
1. Prologue (1–253)
1. Parodos (254–386)
1. Episode (387–466)
1. Epirrhematic agon (467–607)
1. Episode (608–613)
1. Tetrametric scene, parabasis (614–705)
1. Episode (706–780)
1. Lyric scene (781–828)
1. Episode with separating lyric dialogue (829–1013)
1. Tetrametric scene (1014–1042)
1. Mixed passage (1043–1215: 1043–1071, 1072–1188, 1189–1215)
1. Episode with dance songs and tetrameters (1216–1320)

## Literature
Gelzer, Thomas: Nachträge: Aristophanes. In: RE. Supplement 12 (1979), col. 1392–1569. _([digitisation](https://elexikon.ch/RE/SXII_1393))_    
Henderson, Jeffrey: Introduction. In: Aristophanes: Acharnians. Knights. Edited and translated by Jeffrey Henderson. Cambridge, MA; London: Harvard University Press 1998 (Loeb Classical Library 178), pp. 1–39.  
Parker, L. P. E.: The Songs of Aristophanes. Oxford: Clarendon Press 1997.
