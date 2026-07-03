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
  * Episode (usually iambic trimeters)
  * Exodos (iambic, trochaic, or anapaestic tatrameters)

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

## Literature
Gelzer, Thomas: Nachträge: Aristophanes. In: RE. Supplement 12 (1979), col. 1392–1569. _([digitisation](https://elexikon.ch/RE/SXII_1393))_    
Henderson, Jeffrey: Introduction. In: Aristophanes: Acharnians. Knights. Edited and translated by Jeffrey Henderson. Cambridge, MA; London: Harvard University Press 1998 (Loeb Classical Library 178), pp. 1–39.  
Parker, L. P. E.: The Songs of Aristophanes. Oxford: Clarendon Press 1997.
