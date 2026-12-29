![logo](https://linkeddata.center/resources/v4/logo/Logo-colori-trasp_oriz-640x220.png)

Describing knowledge with KEES (Knowledge Exchange Engine Specifications)
==================================================================

> *For computers to work for us, they need to understand both the structure of data and what that data means.*

Imagine writing a program to answer the question “Which students attend a school in London?” One database lists students and their schools. Another lists schools and their addresses. How can your program tell whether two records refer to the same school? What should it do if the sources disagree?

KEES is an architectural design pattern for Semantic Web applications. It describes how to build systems that connect facts from different sources, explain what those facts mean and use them to answer questions.

We call what we know about a particular subject *domain knowledge*. In our example, the domain covers students, schools and locations. We can expand it to include teachers, courses and timetables. There is no fixed limit to how large a domain can grow.

With KEES, you can formally describe, share and license the methods you use to build and apply that knowledge. They address five practical questions.

- How do we collect accurate data?
- What does the data mean in this context?
- How reliable is the information?
- What can we infer from the facts we have?
- How can we use what we know to answer a specific question?

People and software can reuse this *know-how*. For example, another school could use the same methods with its own records.

**For more details, see the [KEES presentation slides](https://docs.google.com/presentation/d/1mv9XO0Q9QFxSphWzT_68Q4aXd9sgqWoY7njomH8eaPQ/pub?start=false&loop=false&delayms=5000).**


## Definitions

When two applications exchange data, they need to agree on what the terms in that data mean. KEES draws many of its definitions from the [Semantic Web Standards](https://www.w3.org/standards/semanticweb/) published by the World Wide Web Consortium ([W3C](https://w3.org/)).

### Architecture and application

Before we can describe the architecture of an application, we have to answer a surprisingly difficult question. **What counts as one application?**

Imagine a school where students check their timetables on a website and teachers record attendance on a mobile app. Both use the same database. Is this one application or two?

There is no universally accepted answer. In our view, applications are *social constructions*. Where we draw the boundaries depends on how people build, use and pay for the software.

- Developers may see an application as a collection of code they maintain as a single product.
- Customers may see it as a set of features available to them.
- Project managers may see it as a set of functional requirements and the cost of meeting them.

All three views are valid. A school might buy a single product while its developers maintain two separate applications.

People in IT also disagree about what *architecture* means. Some focus on how the main components of a system fit together. We think the following definition comes closest to capturing the full idea.

> An architecture is the shared understanding that developers have about the design of the system.

Another common definition focuses on when developers make decisions.

> The design decisions that must be made at the beginning of a project

Grady Booch emphasizes the cost of changing a decision. He describes architecture as

> the significant design decisions that shape a system, measured by the cost of change.

We can sum up the challenge in a few words.

> Architecture is about the important things. Whatever they are.

The hard part is deciding what matters. Suppose each school chooses its own way to identify students. Two schools might assign the same student number to different people. If every part of the system assumes that a student number is unique across all schools, fixing that assumption later could be expensive.

An architect needs to spot decisions like this early and keep them under review. Which decisions matter depends on the scale of the system. When we focus on one application, we call this *application architecture*.

Whatever definition we use, architecture has a practical goal.

> To meet the needs of users and stakeholders while minimizing the human effort required to build and maintain the system.


### Data

In KEES, *data* can be any sequence of symbols, such as a word, a number or a web address. A value written directly, such as `17` or `"London"`, is called a *literal*.

A *data type* tells a program how to interpret a value and which forms are valid. For example, `17` is a valid integer, while `33.22` has a fractional part.

If you find the integer `17` in a database, what does it represent? It could be a student's age, a classroom number or the number of computers in a lab. You need context to decide.

### Information

*Information* is data with meaning. A column named `ageInYears` gives us a clue about the meaning of `17`. We can make that meaning explicit by stating a **fact** such as “Jack is 17 years old.”

KEES uses the Resource Description Framework ([RDF]) to express a fact as a statement with three parts, called a *triple*. Here is how to read the triple `:jack :ageInYears 17`.

- The *subject* (`:jack`) identifies who or what we are describing.
- The *predicate* (`:ageInYears`) names a property or relationship.
- The *object* (`17`) gives the value or identifies a related resource.

You can draw a triple as an arrow from the subject to the object, with the predicate as its label. Why does the direction matter? In an [undirected labeled graph](https://mathinsight.org/definition/undirected_graph), a line labeled `teaches` between Mary and Jack would leave us guessing who teaches whom.

A **Graph Store** is a database that stores triples and lets applications retrieve them.

![a triple](architecture/triple.jpg)

### Knowledge

KEES defines *knowledge* as a graph of connected facts, also known as *Linked Data*. Consider these two triples.

```text
:jack           :attends    :LincolnSchool .
:LincolnSchool  :locatedIn  :London .
```

The object of the first triple is the subject of the second. By following the two links, we can answer our opening question for Jack. He attends a school in London. Can we also tell where Jack lives?

The names beginning with `:` are shorthand for identifiers. In RDF, a Uniform Resource Identifier (URI) lets us refer to the same resource across statements. A URI can appear as a subject, a predicate or an object.

![triples](architecture/triples.png)


### Knowledge Graph

In KEES, a *knowledge graph* is a *Graph Store with a purpose*. We organize connected facts so that applications can answer questions about a particular domain.

KEES follows the [Open-world assumption]. A missing fact may simply be unknown. The two triples above tell us where Jack goes to school. We still have no information about his home address. He might live in London or travel there from another town.

KEES distinguishes two kinds of statements. If you know object-oriented programming, think of the distinction between classes and instances.

- The **TBOX** defines the terms in the domain and how they relate to each other. For example, every student is a person.
- The **ABOX** describes individuals using those terms. For example, Jack is a student.

TBOX statements tend to change slowly. We often group them into *ontologies*, formal descriptions of the concepts and relationships in a domain. One language for writing ontologies is the Web Ontology Language ([W3C OWL](https://www.w3.org/OWL/)).

ABOX statements can change more often. Jack might move to a new school next term. Applications can load these statements from datasets on the web or derive them from other facts.

A knowledge graph uses formal logic to represent knowledge. An *axiom* is a statement we accept as a starting point. A *rule* describes what conclusion to draw when certain conditions hold. An *inference engine* is software that applies this logic to derive conclusions.

For example, suppose we accept the axiom “Every student is a person.” If we also know that Jack is a student, it follows that Jack is a person. This logical consequence is called an *entailment*. A statement we can prove from our starting points is called a *theorem*.

> KEES assumes that the knowledge graph is implemented by a [SPARQL service](https://www.w3.org/TR/sparql11-service-description) that supports the [SPARQL protocol](https://www.w3.org/TR/sparql11-protocol/).

If you have used SQL to query tables, you can think of SPARQL as a language for querying RDF graphs. An OWL reasoner can derive conclusions from axioms. You can also express a rule as a SPARQL `CONSTRUCT` query that generates triples and use SPARQL Update to store them.


### Language Profile

A school application might need the terms `Student`, `School`, `attends` and `locatedIn` to answer our opening question. It could answer that question without knowing anything about exam results.

The *Language Profile*, also called a semantic *Application Profile*, is the part of the TBOX that defines the vocabulary an application uses in its rules, questions and answers.


### Linked Data Lake

Suppose your application looks up school addresses on a public website. What happens when that website goes offline? Many open data providers offer no *service-level agreement* (SLA) guaranteeing when their data will be available.

If your application needs reliable access, you can keep local copies of external datasets in a *Linked Data Lake*. Copying the data gives you an opportunity to prepare it for use. This process is often called ETL (*Extract, Transform, Load*).

For example, you might download a file of school addresses, convert each row into Linked Data using your Language Profile and load the result into the lake. You can also record where each fact came from (its *provenance*). An *access control list* (ACL) specifies who may read the data.

KEES leaves the implementation of the Linked Data Lake to the application designer.


### Reasonings Classification

KEES supports two types of reasoning. To see the difference, suppose a school gives every student a school email account.

- **Deductive reasoning** starts with facts and draws a conclusion that must follow if the premises are true. Jack is a student, so he has a school email account. KEES uses the axioms in the Language Profile to derive such conclusions.
- **Abductive reasoning** looks for the best explanation of an observation. You see that Jack has a school email account. One possible explanation is that he is a student. He could also be a teacher. KEES uses rules to propose explanations based on the available evidence.

A third type, *inductive reasoning*, generalizes from observations. If every student you interview has a school email account, you might conclude that all students have one. A student outside your sample might prove you wrong. KEES does not currently support inductive reasoning.

> **Understanding Reasoning in Large Language Models vs. KEES**
>
> A large language model (LLM) learns patterns from large amounts of training data. It can generate a fluent explanation even when a step in the argument is wrong. It can also be difficult to trace an answer back to specific examples in the training data.
>
> A knowledge-based system built with KEES works within a defined domain. Its vocabulary, facts and rules are explicit. In the email example, you can check exactly which assumption lets you conclude that Jack has an account.
>
> *Neuro-symbolic AI* combines these approaches. For example, a language model could turn a student's question into a SPARQL query. A knowledge-based system could then use the graph to find the answer.


### Facts Classification

When you use a fact, it helps to know who collected it, who owns it and how it entered the graph. KEES distinguishes the following categories.

- **Axioms** are statements the system accepts as starting points without requiring proof.
- **First-party data** comes directly from an organization's interactions with its users. A school collects first-party data when students fill in its enrollment form.
- **Second-party data** usually means data shared directly by another organization, such as a partner school. KEES uses the term in a specific way. When a semantic rule uses only first-party data, KEES classifies the resulting deduction as second-party data.
- **Third-party data** comes from independent external sources, such as a public directory or a data broker.
- **Inferences** are conclusions drawn from existing information. Storing a conclusion as a new statement in the graph is called [materialization](https://www.oxfordsemantic.tech/glossary/materialisation).


### Trust

Under the [Open-world assumption], our knowledge may be incomplete. [RDF] also lets us combine statements from many sources. Those sources can disagree, contain mistakes or even supply deliberately false information. How much should we rely on each statement?

In KEES, **trust** is a number attached to an RDF statement as metadata. It ranges from 0 (no trust) to 1 (complete trust). KEES treats these endpoints as certainty about whether to trust the statement. The same scale applies to individual facts in the ABOX and to definitions and axioms in the TBOX.

When you draw a conclusion, its trust depends on every fact and rule you used. The trust value of an inferred fact **MUST** be less than or equal to the lowest trust value among those statements.

For example, suppose you trust Jack's enrollment record at 0.95 and the school's email policy at 0.80. How much can you trust the conclusion that Jack has a school email account? The upper limit is `min(0.95, 0.80) = 0.80`. You may assign a lower value.

KEES also classifies reasoning by comparing how much you trust the individual facts and the general statements that apply to them.

- **Deduction** applies when you trust the ABOX and TBOX statements equally.
- **Abduction** applies when you trust the TBOX statements more than the ABOX statements.
- **Induction** describes the case where you trust the ABOX statements more than the TBOX statements. This case appears in the classification even though KEES does not currently perform induction.

> **An example**
>
> Suppose you are working with a model in which each person has exactly one value for the property `:hasMom`. We call this a *cardinality constraint*. Here the required number of values is one.
>
> Two sources give you the following facts about Jack. The third line shows the axiom in shorthand.
>
> - Fact 1 from the first source is `:jack :hasMom :Mary`.
> - Fact 2 from the second source is `:jack :hasMom :Giulia`.
> - The axiom is `?restriction owl:qualifiedCardinality=1; owl:onProperty :hasMom`.
>
> Do the sources disagree? If you accept both facts and the axiom, you can deduce that `:Mary` and `:Giulia` identify the same person. Two identifiers can refer to one person.
>
> If you doubt one of the facts, check its **provenance**. Who supplied it? How did they collect it? If you trust both sources, you might instead question whether the axiom fits the situation you are modeling.
>
> The table shows possible outcomes. Each letter stands for a trust value between 0 and 1. The same letter in two columns means equal trust. For example, in the second row, you trust fact 2 more than fact 1 and trust the axiom at least as much as fact 2.
>
> | Trust in fact 1 | Trust in fact 2 | Trust in axiom | Result | Trust in result | Reasoning type |
> |-----------------|-----------------|----------------|--------|-----------------|----------------|
> | k ≤ 1 | k ≤ 1 | k ≤ 1 | Derive `:Mary owl:sameAs :Giulia` | k | Deduction |
> | x < 1 | y > x | y ≤ k ≤ 1 | Invalidate fact 1 using the axiom and fact 2 | ≤ y | Abduction |
> | x < 1 | y < x | x ≤ k ≤ 1 | Invalidate fact 2 using the axiom and fact 1 | ≤ x | Abduction |
> | k | k | z ≤ k ≤ 1 | Invalidate the axiom using both facts | ≤ z | Induction |
> | j < z | j < z | z ≤ 1 | Invalidate both facts on the basis of the axiom | z | Free will |
>
> The last row illustrates a personal decision. The logic alone does not require you to reject both facts. You have several other options.
>
> - Revise the axiom, at the risk of accepting incorrect data.
> - Discard one of the facts at random, at the risk of rejecting the correct one.
> - Check whether `:jack` actually refers to a person and whether the restriction should apply to that resource.
>
> Your choice depends on the evidence available and the consequences of making the wrong decision.


### KEES activities

KEES groups the work of building and maintaining a knowledge graph into five types of activity.

- **Booting activities** initialize an empty knowledge graph with the Language Profile.
- **Ingestion activities** load facts and apply axioms. KEES distinguishes three kinds of learning according to the source of the data.
    - **First-party data learning**
    - **Second-party data learning**
    - **Third-party data learning**
- **Reasoning activities** use existing information to draw conclusions. KEES supports two kinds of inference.
    - **Deductions**
    - **Abductions**
- **Enriching activities** use existing facts, deductions and abductions to find and add new facts. For example, a school name can help us look up its address.
- **Publishing activities** map terms in the Language Profile to terms in the ontologies that other applications use.

Each activity passes through three states.

- *pending* means the activity is defined and waiting to start.
- *started* means the activity is running.
- *ended* means the activity has finished, either successfully or with errors.


### KEES knowledge graph state

An activity has its own state. The state of the whole graph depends on the activities that work on it.

- *created* is the initial state of a graph after booting.
- *stable* means no activities are pending or running.

More specific states tell us which groups of activities have finished.

- *ingested* means all ingestion activities have ended.
- *reasoned* means all reasoning activities have ended.
- *enriched* means all enriching activities have ended.
- *published* means all publishing activities have ended.

For example, a graph can be *ingested* while a reasoning activity is still running. In that case, the graph will become *stable* once all remaining activities have ended.


### KEES Cycle

The **KEES cycle** organizes activities into five phases called *KEES windows*. The cycle starts with an empty graph and an initial set of facts. By the end, applications can query the populated graph.

1. **Boot Window** (startup) — An event, such as the arrival of a new dataset, triggers processing. KEES initializes the graph with the Language Profile.
2. **Learning Window** (population) — KEES loads known facts, often from a Linked Data Lake, and applies the axioms.
3. **Reasoning Window** (inference) — KEES applies reasoning rules to derive conclusions. If the underlying facts change, KEES may need to recompute those conclusions.
4. **Enriching Window** (fact enhancement) — KEES uses the information in the graph to find additional facts from third-party sources.
5. **Publishing Window** (optimization and publication) — KEES cleans the data, resolves conflicts in meaning, assigns a version and maps the results to the ontologies used by applications.

Steps 3 and 4 can repeat. Suppose enrichment adds the fact that Lincoln School is in London. Reasoning can now identify Jack as a student who attends a school in London. That conclusion may lead to another search for information.

This *enriching cycle* continues until neither step produces new facts or conclusions. KEES can cache the additional data and reuse it in the Learning Window (step 2).

![KEES cycle](v1/images/cycle.drawio.png)


### KEES Cycle Convergence

The process of repeating the KEES cycle until the graph becomes *stable* is called *convergence* (i.e. we reached a _fixed point_). The time between detecting new data and reaching that state is the *convergence time*.

Suppose the school register records a transfer at 10:00. KEES detects the change at 10:02 and the graph becomes stable at 10:05. The convergence time is three minutes.

Processing always takes some time. While the cycle runs, the graph may still show an earlier version of the data. You can think of the whole cycle as an ETL process that produces an *eventually consistent* copy of the data it takes in.


### KEES Agent

A *KEES agent* is a software component that understands the KEES Language Profile. One agent can run a whole cycle, or several agents can share the work.

KEES defines seven types of agents.

- *Orchestrators* manage all the activities in a cycle. They can perform the work themselves or coordinate other agents.
- *Autonomous agents* convert raw data into Linked Data or map terms between ontologies to match the Language Profile. They often supply a Linked Data Lake and have no direct contact with the knowledge graph.
- *Loaders* write Linked Data to a Graph Store. They have write-only access to the knowledge graph.
- *Publishers* query the graph and organize the results using the ontologies that other applications expect. They have read-only access to the graph.
- *Learning agents* carry out ETL operations. They act as both *fact providers* and *loaders*.
- *Reasoners* read facts, apply inference rules and write the resulting statements back to the same graph. They have read and write access.
- *Enrichers* are fact providers that use existing facts to find third-party data and supply it as Linked Data. They have read-only access to the graph.


## KEES implementations

The [working draft for a KEES implementation proposal](v1/implementation.md) describes one way to implement KEES.

LinkedData.Center's [SDaaS product](https://linkeddata.center/sdaas) is a commercial implementation of these specifications. It is also available under an open-source license.


## Contributing to this site

If you find a problem or an explanation that is hard to follow, please open an [issue](https://github.com/linkeddatacenter/kees/issues) on GitHub. You can also suggest changes directly by editing the files and submitting a pull request.


## License

KEES is an ongoing research project by [LinkedData.Center] authored by Enrico Fagnoni. It is released as open-source and can be used free of charge for non-commercial and private purposes.

[![Creative Commons License](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](http://creativecommons.org/licenses/by-nc/4.0/)

Feel free to contact me on Signal (@hdtwin.83) or by email (enrico@fagnoni.it).


[LinkedData.Center]: https://LinkedData.Center
[RDF]: https://www.w3.org/TR/rdf11-primer/
[Open-world assumption]: https://en.wikipedia.org/w/index.php?title=Open-world_assumption&oldid=871019791
