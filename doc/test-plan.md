# Test plan, two-digit series (proposal, not yet validated by the author)

Status: **proposed** (2026-12-01). Working document for filling the comparison sheets. It states the expected
behaviour ("Ideal") before any form is run; every "Ideal" below is a proposal of an interpretation, not a
requirement of the SHACL specification, unless a section number is given.

## 1. Frame (from the author's notes of 2026-12-01)

A test ideally contains three parts, each with a **role**:

| Role | Meaning | Elements (family) |
|---|---|---|
| D, descriptive | non-validating annotations | C0: `sh:name`, `sh:description`, `sh:order`, `sh:group`, `sh:defaultValue` (SHACL §2.3.2, non-normative section) |
| S, structural/selective | select the focus nodes and the value nodes | C1: targets (§2.1.3), C2: property paths (section number to confirm in §2.3, not verified) |
| T, tested | the element under test, the core of the test | any family; later C3 = constraint components |

Remark of the author: if a form fails on the chosen D and S elements, the constraint test is no longer observable.
**Refinement (to discuss):** this holds for S (without a root or a field there is nothing to observe). It holds for D
only when the D element is needed to *identify* the field; a missing `sh:name` just produces a fallback label.
So the basis must contain S elements that work everywhere; D elements are optional.

Protocol: creation only (task 1 = create the valid node, task 2 = observe what happens for the invalid node, `-`
when there is none). A test is **R0 plus one change**; when the observation needs another element (e.g. a
`sh:datatype`), it is added once, listed under "controlled", and written in the table of the thesis.

## 2. Reference shape R0

File `shacl/R0.ttl`: `ex:PersonShape` (`sh:targetClass ex:Person`) with one property shape `sh:path ex:firstName`.
No constraint, no C0 element. It is itself the test of `sh:targetClass` (C1) and of a predicate path (C2).
Task 1: create a node typed `ex:Person` with `ex:firstName "John"`. Task 2: `-` (nothing can be invalid).
Observe: root found from `sh:targetClass` alone? label derived from the path? widget without `sh:datatype`?
literal written as `xsd:string` or `rdf:langString`? subject IRI chosen by the user or generated?

### 2.1 The basis tests written by the author (`shacl/basis-00.ttl` to `basis-02.ttl`, 2026-12-01)

They supersede `R0.ttl` as the reference (R0.ttl has the elements of `basis-02`; keep or delete: author's call).
- `basis-00`: the minimal shapes graph (blank-node property shape, no class declaration). It tests two elements
  at once, recorded as two rows of the sheet: `sh:targetClass` (C1) and `sh:path` with a predicate (C2).
- `basis-01`: `basis-00` + `ex:Person a rdfs:Class`. Factor: the class is declared.
- `basis-02`: `basis-01` + the property shape is a named node (`ex:PersonPropertiesShape`) instead of a blank node.
  Factor: how the property shape is identified. For a star design (each test = reference + one change) it should
  drop the class declaration; as written it is a chain (100, then 101, then 102).
Ideal for the three (proposal): same output as `basis-00`; a difference is attributable to the one factor.
Observation criteria of task 1, all read in the output graph: (targetClass) the created node has `rdf:type ex:Person`,
written once, without the user typing it; (sh:path) the triple uses exactly the predicate IRI `ex:firstName`, the
object is the literal "John" (note its datatype), and there is no other triple. Task 2 is `-`.

Numbering decision of the author (2026-12-02): created tests use two digits (`basis-00`, `name-00`, `description-01`, ...);
the three-digit names (`minCount-001`, ...) stay the W3C-derived tests. `name-00`, `name-01`, `description-00` and
`description-01` are written on top of `basis-02` (class declared, named property shape).

Open question (2026-12-02): `sh:datatype xsd:string` in the basis. Observed: without it, the Beeke form shows a date
picker for `ex:firstName`, so "John" cannot be entered. It is a validating element (family V), so proposal: keep
`basis-00` to `basis-02` pure, add `basis-03` = `basis-02` + `sh:datatype xsd:string` (controlled element, documented),
and test `datatype` itself before relying on it in the other tests.

## 3. Tests

Notation: "delta" = what changes in the shapes graph compared with R0. `ex:` is
`http://example.org/authoring-test/<test>#`. Priority: **B** = candidate for the basis of later tests,
**I** = informative only, **L** = low (do it if time allows).
Task 2 is `-` everywhere in this series because no test has a validating constraint.

### 3.1 Structure shared by several tests

**property-00** (B, C2). Delta: three property shapes instead of one, declared in the order `lastName`,
`birthPlace`, `firstName` (paths only).
Purpose: one field per property shape; the order of a shapes graph is not defined (a graph is a set), so the order
shown is an engine artefact: this test gives the baseline that the `sh:order` tests compare with.
Task 1: create `ex:ValidPerson` with `ex:firstName "Ada"`, `ex:lastName "Lovelace"`, `ex:birthPlace "London"`.
Ideal: three fields, three triples, no field missing.

### 3.2 Family C1, targets

**targetNode-00** (B, I). Delta: `sh:targetClass ex:Person` replaced by `sh:targetNode ex:Node1`.
Purpose: how a form interprets `sh:targetNode` for creation (offers a form for that IRI? ignores the shape?).
The spec says target nodes are "not required to exist as nodes in the data graph" (§2.1.3, quoted from the
introduction of that section).
Task 1: create the node `ex:Node1` with `ex:firstName "John"`. Note whether the IRI can be set to `ex:Node1`.

**targetClass-01** (I). Delta: `sh:targetClass ex:Person, ex:Student` (one shape, two classes).
Purpose: ambiguity of creation: which `rdf:type` does the form write when the shape targets two classes?
Task 1a: create a node typed `ex:Person`. Task 1b: create a node typed `ex:Student`. Note whether a choice is
offered and what types appear in the output.

**targetClass-02** (B). Delta: a second NodeShape `ex:OrganisationShape` with `sh:targetClass ex:Organisation`
and a property `sh:path ex:legalName`.
Purpose: several root shapes without configuration (the form should work out the root by itself).
Task 1a: create a person (`ex:firstName "John"`). Task 1b: create an organisation (`ex:legalName "ACME"`).
Note how the root is chosen (selector, list, first shape, error).

**targetClassImplicit-00** (I). Delta: no `sh:targetClass`; `ex:Person` is both `rdfs:Class` and `sh:NodeShape`
and carries the `sh:property`.
Purpose: implicit class target (the shape IRI is the class).
Task 1: create a node typed `ex:Person` with `ex:firstName "John"`.

**targetClass-03** (L). Delta: `ex:Student rdfs:subClassOf ex:Person` added to the shapes graph.
Purpose: whether the form lets the user author an instance of a subclass of the target class. Whether SHACL treats
such instances as targeted is to be checked in §2.1.3.2 before writing the Ideal.
Task 1: create a node typed `ex:Student` with `ex:firstName "John"`.

**targetSubjectsOf-00** (L). Delta: `sh:targetClass ex:Person` replaced by `sh:targetSubjectsOf ex:firstName`.
Purpose: a target defined by a predicate, no class at all.
Task 1: create a node (no `rdf:type`) with `ex:firstName "John"`.

**targetObjectsOf**: not planned (focus nodes would be the objects of a predicate; an earlier capture found
literal focus nodes, so it needs a different protocol). To decide.

**targets-200** (complex, later). R0 with both `sh:targetClass ex:Person` and `sh:targetNode ex:Node1` (the
situation of the W3C `minCount-001`). Purpose: precedence/conflict between two target declarations.

### 3.3 Family C2, property paths

**path-inversePath-00** (B). Delta: `sh:path [ sh:inversePath ex:parentOf ]`, plus `sh:nodeKind sh:IRI`
(controlled: the value of an inverse path is a resource).
Purpose: direction of the triple written.
Task 1: create `ex:ValidPerson` and give the value `ex:Parent1`. Expected triple: `ex:Parent1 ex:parentOf ex:ValidPerson`.

**path-sequencePath-00** (B). Delta: `sh:path ( ex:address ex:city )`.
Purpose: can the form write a path of two steps, i.e. create the intermediate node?
Task 1: enter the city "Brussels". Expected: `ex:ValidPerson ex:address _:b . _:b ex:city "Brussels"`.
Note whether the field is shown, and whether the intermediate node is a blank node.

**path-alternativePath-00** (I). Delta: `sh:path [ sh:alternativePath ( ex:name ex:label ) ]`.
Purpose: which predicate is written when there are two possible ones (a design choice, not specified).
Task 1: enter "John". Note the predicate in the output.

**path-oneOrMorePath-00** (L). Delta: `sh:path [ sh:oneOrMorePath ex:knows ]` (+ `sh:nodeKind sh:IRI`, controlled).
Purpose: a path that cannot be written unambiguously: read-only, ignored, error, or treated as a predicate?
Task 1: try to give a value. `zeroOrMorePath` and `zeroOrOnePath`: same test with the other operator, only if
the result of this one is not "ignored" for all forms.

### 3.4 Family C0, non-validating properties (they need `property-00` first)

**name-00** (B). Delta: `sh:name "First name"` on `ex:firstName`.
Purpose: the name is used as the label of the field (compare with the fallback label seen in R0).
Task 1: create `ex:ValidPerson` with `ex:firstName "John"`; note the label.

**name-01** (I). Delta: `sh:name "First name"@en, "Prénom"@fr`.
Purpose: how a language is chosen among several names (browser language? first? no choice?). Note the language
of the browser used.
Task 1: as `name-00`.

**description-00** (B). Delta: `sh:description "Given name of the person, used to address them."` (written as `description-00`; `description-01` has the en/fr/de values).
Purpose: where the description is shown (help text, tooltip, not shown).
Task 1: as `name-00`; note where the text appears.

**order-00** (B). Delta (on `property-00`): `sh:order 2` on `lastName`, `3` on `birthPlace`, `1` on `firstName`.
Purpose: fields follow `sh:order`, not the declaration order. Expected: firstName, lastName, birthPlace.
Task 1: as `property-00`; note the order.

**order-01** (L). Delta: `sh:order` only on `firstName` (1) and `lastName` (2).
Purpose: where the property without `sh:order` goes. To check in §2.3.2.2 before writing the Ideal.

**group-00** (B). Delta (on `property-00`): `ex:IdentityGroup a sh:PropertyGroup ; rdfs:label "Identity"`,
`sh:group ex:IdentityGroup` on `firstName` and `lastName`; `birthPlace` ungrouped.
Purpose: fields of a group are shown together under its label; where the ungrouped field goes.
Task 1: as `property-00`.

**group-01** (L). Delta: two groups with `sh:order` on the groups. Purpose: order of the groups.

**defaultValue-00** (B). Delta: `sh:defaultValue "John"`.
Purpose: the default is shown in the empty form, and is (or is not) written if the user does not touch it.
Task 1: save without typing anything; compare what is displayed with what is produced.

**defaultValue-01** (I). Delta: `sh:path ex:age ; sh:datatype xsd:integer ; sh:defaultValue 18` (controlled:
`sh:datatype`, to get a typed widget). Purpose: typed default: widget and datatype of the output.
Task 1: save without typing.

**shapeLabel-00** (L, to classify). Delta: `rdfs:label "Person"` on `ex:PersonShape` and on `ex:Person`.
Purpose: does a form take its title from them? These labels are not in §2.3.2; they come from other
vocabularies. Decide whether this belongs to C0.

Not in this series: `sh:message`, `sh:severity`, `sh:deactivated` (not in §2.3.2; they act on validation and need a
validating constraint to be observed: first tests of the C3 stage).

## 4. Suggested order

1. `R0`, then `property-00` (everything else needs a form with one then several fields).
2. C1: `targetNode-00`, `targetClass-02`, `targetClass-01`, `targetClassImplicit-00`, then the L ones.
3. C2: `path-sequencePath-00`, `path-inversePath-00`, `path-alternativePath-00`, then the L ones.
4. C0: `name-00`, `description-00`, `order-00`, `group-00`, `defaultValue-00`, then the others.

C0 comes last only because it needs `property-00` and a stable S part; if you prefer C0 first, run `R0` and
`property-00` before it anyway.

## 5. From the tests to the basis

After steps 1 to 4, choose the elements that form the basis of the C3 tests (provisional name "basis" rather than
"R0 requirements"). Proposed criteria: (1) the element works in the five forms, or its failure is documented per
form; (2) it is needed to observe the constraints (e.g. several fields, a datatype for the widget, a name to find a
field). An S element that fails in a form makes the following tests of that form "not observable", reported as
such and not as failures. A D element that fails does not by itself (see section 1).

## 6. Existing files

`name.ttl`, `order.ttl`, `defaultValue.ttl` (created) each add a `sh:minCount` only to get an invalid node and mix
several purposes: they would be split into the tests above, without the `minCount` (this keeps R0 plus one change).
`description.ttl`, `group.ttl` and `path-predicatePath.ttl` are stubs ("Todo") replaced by `description-00`,
`group-00` and `R0`. `minCount-100.ttl` is currently a copy of `minCount-001` (with `sh:datatype` and a
`rdfs:label` in the data): to rebuild on R0 at the C3 stage. The W3C-derived `-00x` files stay as they are.

## 7. Status of 2026-12-07 (names changed since section 2; the author's files are the reference)

The plan above used the names `basis-100` to `basis-102`, `property-00`, `R0`. The author's files now are `basis-00` to
`basis-04` (`basis-03` = class declared + named property shape + `sh:datatype xsd:string`, the basis of the later tests),
`basis-multiple-00` (= `property-00`), `path-predicatePath-00` (= `R0`/`basis-00`). `R0.ttl` is therefore redundant (author's call).

**Written by the author** (two digits): `basis-00..04`, `basis-multiple-00`, `class-00/01`, `datatype-00`, `deactivated-00`,
`defaultValue-01`, `description-00/01`, `group-00`, `group-order-00`, `maxCount-00/01`, `message-00/01`, `minCount-00/01`,
`name-00/01`, `nodeKind-00`, `order-00`, `path-alternativePath-00/01`, `path-predicatePath-00`, `path-sequencePath-00/01`,
`rdfs-comment-00`, `rdfs-label-00`, `severty-00`, `targetClass-00`, `targetClass-subClassOf-00`, `targetClassImplicit-00/01`,
`targetNode-00`, `targetObjectOf-00`, `targetSubjectOf-00`.

**Suggested by Claude on 2026-12-07 (proposal, not yet reviewed by the author)**, written in the same layout (`basis-03` + one
change, controlled changes stated in the header, commented `ex:ValidResource` / `ex:InvalidResource`): 34 new files and 4 stubs filled
(`and-00`, `nodeKind-01`, `path-inversePath-00`, `defaultValue-00`; the previous text of the stubs is kept in the session scratchpad).
Each file was parsed with rdflib and checked with **pyshacl 0.40.1** (independent of `shacl-engine`): the valid nodes are targeted and
conform, the invalid nodes violate (38 files, 0 mismatch). This checks the data, not the expected behaviour of any form.
- C1: `targetClass-01`, `targetClass-02`, `targetSubjectsOf-00`, `targetObjectsOf-00`, `target-multipleTargets-00`.
- C2: `path-inversePath-00` (filled), `path-oneOrMorePath-00`, `path-zeroOrMorePath-00`, `path-zeroOrOnePath-00`.
- C0: `order-01`, `defaultValue-00` (filled).
- C3: `class-02`, `nodeKind-01` (filled), `and-00` (filled), `or-00`, `xone-00`, `not-00`, `node-00`, `minLength-00`, `maxLength-00`,
  `pattern-00/01`, `in-00`, `hasValue-00`, `languageIn-00`, `uniqueLang-00`, `minInclusive-00`, `minExclusive-00`, `maxInclusive-00`,
  `maxExclusive-00`, `equals-00`, `disjoint-00`, `lessThan-00`, `lessThanOrEquals-00`, `closed-00`, `ignoredProperties-00`,
  `qualifiedMinCount-00`, `qualifiedMaxCount-00`.
Not drafted: `qualifiedValueShapesDisjoint`, `sh:flags` beyond `pattern-01`, tests of the RDF/RDFS/XSD terms (TODO line "SHACL vocab").

**Defects found in the author's files** (read-only check with rdflib/pyshacl, 2026-12-07; files not modified): see the TODO list.

## 8. Basis changed to `basis-04` (decision of the author, 2026-12-07)

The tests derived from `basis-03` are now derived from `basis-04` = `basis-03` + `sh:name` and `sh:description` on the property shape
(non-validating, family C0). **`sh:message` is not in the basis**: checked with pyshacl, a `sh:message` on a shape replaces the default
message of every violation of that shape, so it would hide the message of the constraint under test in task 2. It stays in `message-00/01`.
- Converted: 43 files whose header said `basis-03` (header now says `basis-04`; `sh:name`/`sh:description` added to each property shape
  referenced by a `sh:property`, wording derived from the path, e.g. `ex:age` gives "age" / "The person's age in years"). Not converted:
  `name-00/01` and `description-00/01` (they test those elements) and the files that did not name `basis-03`.
- `basis-04.ttl` itself: `sh:message` line removed, tab indentation replaced by spaces.
- Not touched: `class-01` (its own `sh:message` hides the `sh:class` message; to decide), `class-00` and the other files without `basis-03`.
- Check: rdflib + pyshacl on the 83 two-digit files before and after the conversion gave identical results (same 12 files with an open problem).
