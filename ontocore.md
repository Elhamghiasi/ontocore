# Semantic Web Learning NoteS

This repository contains my personal notes and learning progress while studying **Semantic Web technologies**.  
The goal is to document important concepts, ideas, and tools in a simple way as I explore this field during my research.

---

## Motivation Behind the Semantic Web

The Semantic Web aims to make web data **machine-readable and meaningful**.  
Instead of only storing information for humans to read, semantic technologies allow computers to **understand relationships between data**.

The main idea is to represent knowledge in a structured form so that machines can **process, integrate, and reason over data**.

---

## Basic Terminology

Understanding the vocabulary used in Semantic Web technologies is important.  
Some common terms includE:

- **Resource** – Any identifiable entity (person, paper, dataset, etc.)
- **URI (Uniform Resource Identifier)** – A unique identifier used to name resources
- **Triple** – A basic statement in the form of *subject–predicate–object*
- **Graph** – A collection of triples representing relationships between entities

---

## RDF (Resource Description Framework)

**RDF** is the core data model of the Semantic Web.

It represents information as **triples**:

Subject → Predicate → Object

RDF provides a standard way to describe relationships between resources and allows data to be represented as a **graph structure**.

---

## RDF Schema (RDFS)

**RDF Schema (RDFS)** extends RDF by providing mechanisms to describe the **structure of RDF data**.

It allows us to define:

- **Classes**
- **Properties**
- **Hierarchies between classes**
- **Relationships between properties**

RDFS helps provide **basic semantics** for RDF data.

---

## Metadata Representation

Semantic Web technologies are widely used to represent **metadata**.  
Metadata describes information about data, such as:

- Authors of a paper
- Publication dates
- Relationships between concepts
- Dataset descriptions

Technologies like **RDF and RDFS** provide a standard way to model this metadata.

---

## OWL (Web Ontology Language)

**OWL** is a more expressive language used to define **ontologies**.

An ontology describes:

- Concepts in a domain
- Relationships between concepts
- Constraints and logical rules

OWL allows more complex modeling than RDF or RDFS.

---

## Reasoning with OWL

One important feature of OWL is **reasoning**.

Reasoners can automatically infer new knowledge from existing data.

For example:

If:
- All professors are researchers  
- Alice is a professor  

Then a reasoner can infer:
- Alice is a researcher

Reasoning helps discover **implicit knowledge** in a dataset.

---

## SPARQL Query Language

**SPARQL** is the query language used for retrieving data from RDF graphs.

It works similarly to SQL but is designed for **graph-based data**.

Example query:

```sparql
SELECT ?author
WHERE {
  ?paper ex:writtenBy ?author .
}

