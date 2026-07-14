# Encoding Choruses
In some plays, the chorus is temporarily split up into semi-choruses. We encode this relation in the `<particDesc>` as follows:  
```xml
          <personGrp xml:id="choros" sex="FEMALE" role="chorus">
            <name>Χορός</name>
            <name type="variant">Χορός Παρθενών Τραχινίων</name>
          </personGrp>
          <personGrp xml:id="hemichorion_1" sex="FEMALE" role="semi-chorus" corresp="#choros">
            <name>Ἡμιχόριον 1</name>
          </personGrp>
          <personGrp xml:id="hemichorion_2" sex="FEMALE" role="semi-chorus" corresp="#choros">
            <name>Ἡμιχόριον 2</name>
          </personGrp>
```
# Sophocles’ “Ichneutai”
Note that there is no scene segmentation for Sophocles’ “Ichneutai” due to its fragmentaric state.

_written by Julia Jennifer Beine_