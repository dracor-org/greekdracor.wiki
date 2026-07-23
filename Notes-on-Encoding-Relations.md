We encode the different relations between characters based on the model introduced by Nathalie Wiedmer et al. (2020) for GerDraCor. The encoded information may be assessed through digital methods. Note that we only encode ralations that are present in the dramatic text.

We encode the following relations: 

| Relation label | Directed/Undirected | Description |
| ----- | ----- | ------ |
| `parent-of` | directed | one character is a parent of the other |
| `lover-of` | directed | for an (extramarital) affair |
| `related-with` | directed | for other family relations (e.g. nieces) |
| `associated-with` | directed | for other relations or associations (e.g. slaves or nurses) |
| `siblings` | undirected | characters that have at least one parent in common |
| `spouses` | undirected | married or engaged characters |
| `friends` | undirected | characters that are friends |
| `killer-of` | directed | one character is the killer of the other |

The information is encoded in the `<listPerson>` element within the `<listRelation>` element within the `<particDesc>` element.  

Directed relations are marked up with an `active` and `passive` attribute. Here is an example:
“Klytemnestra is the parent of Orestes and Elektra”  
is encoded as  
`<relation name="parent_of" active="#klytemnestra" passive="#orestes #elektra" />`

The character IDs are defined in the `<person>` element within the `<particDesc>` element.  

Undirected relations are marked up with the `mutual` attribute:
`<relation name="spouses" mutual="#klytemnestra #agamemnon"/>`

The relation label from the table above is given in the `name` attribute.

Nathalie Wiedmer, Janis Pagel, Nils Reiter. 2020. Romeo, Freund des Mercutio: Semi-Automatische Extraktion von Beziehungen zwischen dramatischen Figuren. In: DHd 2020 Spielräume: Digital Humanities zwischen Modellierung und Interpretation. Konferenzabstracts, Paderborn. DOI: [10.5281/zenodo.3666690](http://dx.doi.org/10.5281/zenodo.3666690).

_written by Julia Jennifer Beine_