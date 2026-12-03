# gUFO-Namespaces in XML 1.1

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xmlns11#`. Turtle prefix `xmlns11`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Namespaces in XML 1.1 (Second Edition), 16 August 2006. The pinned copy is `references/REC-xml-names11-20060816.html`. The First Edition of 4 February 2004 is cited and not modeled.

Normative reference [XML 1.1] names XML 1.1 (Second Edition), 16 August 2006. That copy is `references/REC-xml11-20060816.html`. `https://hiltonroscoe.com/ns/gufo/xml11#documents` models that edition, so the spine imports it. A namespace-well-formed document is a subclass of the XML 1.1 document class, and a namespace-well-formed element is a subclass of the XML 1.1 element class. The expanded name is not a subclass of an element type.

Normative reference [XML] names XML 1.0 (Fourth Edition). That copy is `references/REC-xml-20060816.html`. `https://hiltonroscoe.com/ns/gufo/xml#` models XML 1.0 Fifth Edition, 26 November 2008. This ontology cites that edition, aligns with `markup:alignsWith`, and does not import it.

Namespaces in XML 1.0 is a different edition. Appendix D incorporates the 1.0 errata as of 6 December 2002 and then adds prefix undeclaring and IRI namespace names. `https://hiltonroscoe.com/ns/gufo/xmlns#` models the Third Edition of 8 December 2009. Citation and `markup:alignsWith`, not an import.

Also pinned: `references/rfc2119.txt`, `references/rfc3986.txt`, and `references/rfc3987.txt`. RFC 2141, RFC 3629, the two errata pages, the relative-URI ballot, and the requirements working draft are cited and not pinned.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/names-cq.ttl` are the question lists. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkouts `../gufo-markup`, `../gufo-citation`, and `../gufo-xml11` supply those imports.

Definitions in the Turtle are original wording. `xmlns11:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition and the incorporated texts that have a local copy
ontology/foundational.ttl      spine. Imports gUFO, markup, and the XML 1.1 documents module. No domain class
ontology/foundational-abox.ttl spine examples. Empty
ontology/names.ttl             namespace, expanded name, undeclaration, document, and element
ontology/names-abox.ttl        one recommendation, one document, one expanded name
ontology/alignment.ttl         markup:alignsWith only. No Namespaces 1.0 import and no XML 1.0 import
ontology/references.ttl        citation records. Imports the citation vocabulary
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map
eventb/                        Camille text and the Event-B coverage registry
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/eventb-spec-reading/
ci/gate.ps1
```

## Event-B

Clauses 2.1 and 6.1 are the transitions. `eventb/recognition/` acts on the namespace declarations of a namespace-well-formed document. `eventb/undeclaration/` removes a prefix association when the declaration value is empty. A later declaration that binds the prefix again stays recorded: those two machines already carry `DeclarationRecognition`, and the new after-state is neither of theirs. The closure of the leaves is `https://hiltonroscoe.com/ns/gufo/xmlns11#names`, which imports gUFO, markup, and `https://hiltonroscoe.com/ns/gufo/xml11#documents`. An attribute, a processor, a parse, and namespace validity are not classes of that closure. `https://hiltonroscoe.com/ns/gufo/xml#` is not imported. Clauses 1.1, 2.3, 3, 4, 5, 6.2, 6.3, and 8 are not leaves, and no class declares those clause numbers, so they have no closure document. gufo-markup has no Event-B model. Document line-break normalization stays in gufo-xml11. The registry does not import the names module. Rodin saves are not committed.

The spine declares no domain class. The names module imports gUFO, markup, and the XML 1.1 documents module. It does not import the spine IRI, because the gate unions these files into that ontology. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit. The qualified-name grammar, the namespace constraints, the comparison algorithm, and processor reporting are not leaves yet.
