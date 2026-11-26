# Clause-to-phase map

Namespaces in XML 1.1 (Second Edition), 16 August 2006. W3C Recommendation. Tracks `https://www.w3.org/TR/2006/REC-xml-names11-20060816/`.

The First Edition, 4 February 2004, is an earlier family member. It is cited and not modeled. The Second Edition incorporates the 1.1 errata as of 1 June 2006. No further corrigendum is in force.

## Pinned copies

| Document | File | Why it is here |
|---|---|---|
| Namespaces in XML 1.1 (Second Edition) | `references/REC-xml-names11-20060816.html` | The tracked edition |
| XML 1.1 (Second Edition) | `references/REC-xml11-20060816.html` | The edition normative reference [XML 1.1] names |
| XML 1.0 (Fourth Edition) | `references/REC-xml-20060816.html` | The edition normative reference [XML] names |
| IETF RFC 2119 | `references/rfc2119.txt` | Requirement words |
| IETF RFC 3986 | `references/rfc3986.txt` | URI syntax as cited |
| IETF RFC 3987 | `references/rfc3987.txt` | IRI syntax as cited |

Not pinned: RFC 2141, RFC 3629, the Namespaces 1.0 errata page, the Namespaces 1.1 errata page, the relative-URI ballot, and the requirements working draft.

## Reference decisions

Decide one row before the first axiom of a construct. The choice is also in the module comment.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | Every core module |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith |
| XML 1.1 documents | Import, then subclass | The spine imports `https://hiltonroscoe.com/ns/gufo/xml11#documents`. [XML 1.1] names XML 1.1 (Second Edition), 16 August 2006, the edition that module models. `NamespaceWellFormedDocument` subclasses the XML 1.1 document class. `NamespaceWellFormedElement` subclasses the XML 1.1 element class. Both parent axioms still hold |
| Expanded name | Not a subclass | `ontology/names.ttl`. Disjoint with the XML 1.1 element type. A DTD still constrains the uninterpreted name |
| Namespaces in XML 1.0 | Citation, then alignment | `ontology/references.ttl` and `ontology/alignment.ttl`. Appendix D starts from the 1.0 errata as of 6 December 2002. `https://hiltonroscoe.com/ns/gufo/xmlns#` models the Third Edition of 8 December 2009. The cited edition is not the modeled edition, so this ontology does not import it |
| XML 1.0 | Citation, then alignment | `ontology/references.ttl` and `ontology/alignment.ttl`. [XML] cites the Fourth Edition. `https://hiltonroscoe.com/ns/gufo/xml#` models the Fifth Edition of 26 November 2008. No import and no subclass |
| Namespaces in XML 1.1 First Edition | Citation | `ontology/references.ttl`. Not tracks. No `modeledBy` back to this ontology |
| RFC 2119, RFC 2141, RFC 3986, RFC 3629, RFC 3987 | Citation | `ontology/references.ttl`. No import. No second URI class and no second IRI class |

The false axiom for Namespaces in XML 1.0: that edition's namespace names are URI references, and it has no prefix undeclaration. A document of this edition may use an IRI that is not a URI, and it may undeclare a prefix. `NamespaceWellFormedDocument` is not a subclass of the 1.0 document class.

The false axiom for an element type: an expanded name is the pair of a namespace slot and a local name. An element type categorizes elements that share an uninterpreted name. `ExpandedName` is disjoint with the XML 1.1 element type.

## gUFO

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. The spine declares no domain class. Each class below names the particular, then the stereotype.

| Class | Particular | Stereotype |
|---|---|---|
| Namespaces11Recommendation | object | SubKind of markup:Recommendation |
| Namespaces11Language | abstract individual | AbstractIndividualType |
| XMLNamespace, NamespaceName, AbsentNamespaceName, EmptyString, ScopeNamespace | abstract individual | AbstractIndividualType |
| RelativeNamespaceName, UriNamespaceName, NonUriIriNamespaceName | abstract individual | AbstractIndividualType. URI and non-URI IRI names are disjoint |
| LocalName, ExpandedName | abstract individual | AbstractIndividualType. ExpandedName is disjoint with the element type |
| PrefixedNamespaceBinding, PrefixUndeclaration | abstract individual | AbstractIndividualType. The two are disjoint |
| DeclarationRecognition | event | EventType |
| NamespaceWellFormedDocument | object | SubKind of the XML 1.1 document |
| NamespaceWellFormedElement | object | SubKind of the XML 1.1 element |

No quality. No direct Kind of Object. No processor class. The recognition of a declaration is an event. The processor is not that event.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine imports gUFO, markup, and the XML 1.1 documents module |
| P2 | `ontology/names.ttl` | 2.1, 2.2, 6.1, 7 |

Later productions are not leaves. They are not closed by a recorded rationale.

| Leaf | Title | Status | Addressed by |
|---|---|---|---|
| 2.1 | Basic Concepts | encoded | ExpandedName |
| 2.2 | Use of IRIs as Namespace Names | encoded | NamespaceName |
| 6.1 | Namespace Scoping | encoded | PrefixUndeclaration |
| 7 | Conformance of Documents | encoded | NamespaceWellFormedDocument |

Section 2 and section 6 are parents and are not leaves. Comparing IRI references (2.3), the qualified-name grammar, the namespace constraints, defaulting, and processor reporting are not leaves of this claim.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace.

Competency questions are `cq/foundational-cq.ttl` and `cq/names-cq.ttl`. A negative is `inconsistency` or `disjoint`. The forbidden subclasses are inconsistency probes. An expected count of 0 is not used.
