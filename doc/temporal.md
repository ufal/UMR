# Temporal Relations ... Short HowTo for Czech annotations

In UMR, temporal annotation is done at both the sentence level and the document level representation.

> **Disclaimer:**  
> Note that this HowTo recaps our interpretation of the Guidelines (rather than the Guidelines themselves -- as there are many unclear points there).

## 1. Sentence level representation:

- Any (overtly present) **time expression** should be identified and annotated using the `:temporal` relation modifying the respective **event**.  

  (Examples:  *včera* "yesterday", *minulý týden* "last week", *4. dubna* "April 4th", *každý rok* "every year", *poté co dokončil školu* "after he finished the school" )

- Relations between an **event** and **its DCT** are supposed to be annotated at the sentence level as well: 

  > <u>Guidelines</u>: "The temporal relation between an event and the DCT is annotated when this temporal relation is defined in that context."

  The Guideline examples suggest that this should be the case of any finite verb if it clearly indicates whether the described event precedes the DCT or follows after DCT. 

  - [en] *In April 1998 Arab countries signed an anti-terrorism agreement ...* 

    It gets `:temporal (b2 / before :op1 (n/now))` annotation indicating that the event described by the predicate *sign* happened before the sentence were written.

  However, it seems that the released English data limit temporal annotation at the sentence level to time expressions overtly present in sentences.

> **Preliminary rule for Czech annotations:**  
>
> The temporal annotation at the sentence level is limited to time expressions expressions (or other "clues") overtly present in sentences (past/future tense is not enough). 
> We do **NOT annotate (for the time being?) temporal relations between events and DCT just on the basis of the verb tense!** 

(The temporal relation between an event and the DCT may be added later based on the tense grammateme where possible.)

---

## 2. Document level annotation:

### Pass 0: Create a timeline

First, create **a timeline**  with all detected **time expressions** and all **events** (if possible)  for (at least part of) the analyzed document. This timeline serves as a guide for the temporal annotation (it is not part of the annotation itself). 

**Example** (from the Guidelines, [Part 4-2-2-3](https://github.com/ufal/umr-guidelines/blob/master/guidelines.md#part-4-2-2-3-causally-related-events)):

- [en] *The opening of the food can prompted my cat to meow* ... first, I open a can (1), and this is a prompt (2) causing my cat to meow (3); thus the annotation should be the following:   
  timeline: open ... prompt ... meow

  ```
  :temporal ((present-reference :contained open)  
             (open :after prompt)  
             (prompt :after meow))
  ```

**Using extra-linguistic context:** When creating a timeline, we order the events and temporal expressions on an axis using the information from the document, plus possibly also information that may be left partially unspecified in the text, but it is expected that it should be known to the reader based on extra-linguistic context.

**Example:** When annotating a newspaper article talking about elections in Brazil, it is likely part of the readers' contextual knowledge that there are two rounds of elections and the temporal expression *říjnové volby* ("October elections") refers to the upcoming first round, even though it is not explicitly specified in the text. To help with creating the timeline in cases of uncertainty (i.e., despite some information not being explicitly stated in the text), the annotator can look up more information about the described events to get the contextual knowledge.

### Pass 1: Setting up the temporal superstructure

The temporal superstructure represents the top levels of the dependency structure. It contains all **temporal expressions (timexs)** in the text, **pre-defined metanodes**, and their (temporal) relations to each other. 

To set up the temporal superstructure, proceed like this:

1) Find all ***temporal expressions*** in the text. A temporal expression is an expression whose lexical semantics are related to time (e.g., *May 2015*, *today*, *two days later*, ...). Not all expressions in the text that appear in the sentence-level graph with the `:temporal` relation are necessarily time expressions -- for example, if there is an event with the `:temporal` relation in the sentence-level graph, it is not part of the temporal superstructure, but it is simply treated as an event:

   - [cs] *... řekl v  soukromém rozhovoru ...*

     '... (he) mentioned during a private conversation'

   ```
   (s5r1 / říci-009
    :temporal (s5r4 / vést-rozhovor-013
            :aspect activity
            :modal-strength full-affirmative))
   ```

2) Identify the types of the temporal expressions based on the following table and ***select the appropriate reference*** (meta)node for them. Then add the reference (meta)node to the superstructure.

| type of timex         | type of the reference (meta)node                | relation                 | examples                                         |
| --------------------- | ----------------------------------------------- | ------------------------ | ------------------------------------------------ |
| **concrete absolute** | `ROOT`                                          | `:depends-on`            | *May 2015*                                       |
| **concrete relative** | `DCT`, other concrete timex (already annotated) | `:before`, `:after`, ... | *today, two days later*                          |
| **vague**             | `present-` / `past-` / `future-reference`       | `:before`, `:after`, ... | *nowadays*, *early*, *former*, *in the old days* |
| unlocatable           | NOT in the temporal structure                   | ---                      | *every month*, *for three hours*                 |

  Namely:

- Concrete absolute timexes are related to the `ROOT` metanode using the relation `:depends-on`.

- Concrete relative timexes are related to the `DCT` metanode using the appropriate relation -- typically, it is either `:before` or `:after` the time of document creation (but `:overlap` and `:contained` are also possible, cf. later for the types of temporal relations). 

- The metanode `present/past/future-reference` is only used for vague time expressions (such as _nowadays_).

Not all sentences need to necessarily have the `DCT` metanode in their superstructure, it is only there is cases where a timex or an event (see Pass 2) needs to be related to it.

### Pass 2: Adding events

Now add all events to the temporal annotation -- **each event** is annotated as **the child of either a time expression** in the superstructure **or another event** (or both). In other words, each event (child) is related to a time expression (which is already anchored) OR to other already anchored event.   

Process in the following way: 

##### 1. Update the timeline

If necessary, update **the timeline** with all detected time expressions and all events (Pass 0) and update the superstructure (Pass 1, times annotation). This will help you to select the "main" event to which you will relate the other events in the given sentence (not anchored in a time expression). 

##### 2. For each event, give it the most precise temporal location

> <u>Main principle:</u> Guidelines: All events need to receive at least one temporal annotation, but may receive two in cases where an event needs to be linked to both a time expression and another event.

**An event should be related:**

- **2.1** Primarily to the referential ***time expression***:

  (2.1a) esp. to those in <u>*the same line as the event*</u>; 
  <u>Principle:</u> However, not necessarily all events in the same sentence as some time expression need to be related to it, only in cases where the connection is actually made in the sentence.

  **Example:**

  [cs] *Obohacen o hlasy poražených kandidátů by ve volbách mohl nakonec i zvítězit a do prezidentského křesla na dalších šest let usednout sám*. 

  'Strengthened by the votes of the defeated candidates, he could ultimately win the election and take the presidential seat himself for the next six years.',

  Here, it only makes sense to relate the event _usednout_ 'take the seat' to the timex _na dalších šest let_ 'for the next six years', but not the other events (_obohatit_ 'strengthen', _kandidovat_ 'be a candidate', _porazit_ 'defeat', _zvítězit_ 'win', _volit_ 'vote').

  (2.1b) Otherwise consider <u>*time expressions in other lines in the text*</u>.

  <u>Exception:</u> When A is `:contained` within B (A is a subevent) and B is `:contained` within a time expression --> the relation of A to the time expression is NOT annotated (as it logically implies).

- **2.2** Otherwise consider ***another event in the text***: 

  > Guidelines: "*Starting with the immediately preceding event in the text and working back through the events in the preceding lines, find an event that is a good parent*". 

  <u>Principle:</u> Linear order in sentences did not turn out to be a good criterion for looking for the anchoring event. Instead: inside the sentence, the syntactic tree structure seemed to be a better clue (i.e., selecting the event that is the parent node of the node corresponding to the event being annotated). 

  Outside of the sentence, simply look at the logical progression of events and their relations in the timeline, because the text may not be narrated chronologically and it is quite common that the author jumps around and makes sidenotes, so that the linear ordering of sentences often is not indicative of a good anchoring event.

  ***The parent event must:***

  (i) The parent event must be <u>a process</u> (or finer-grained subtype) in the Aspect annotation (NOT, e.g., habitual, generic, or state aspect value).

  (ii) The parent event either has the same parent and the same modal annotation OR the parent event has a `:full-affirmative` relation to the `author` in the modal dependency.

  (iii) There is a clear temporal relation between the parent event and the child event

- **2.3** As a backup, use ***the `DCT` metanode***:

  > Guidelines: As a backup (no time expression, no relevant parent event), an event should be related to the appropriate tense metanode, typically `DCT` ([Guidelines](https://github.com/ufal/umr-guidelines/blob/master/guidelines.md#part-4-2-2-1-choosing-the-right-temporal-relation), point 5).

<u>Disclaimer (based on the Guidelines): Event-event relations are annotated only:</u> 

- when the temporal relations are clearly supported by morpho-syntactic clues or 

- when there is a clear temporal sequence can be inferred.

<mark>The Czech example annotation (the article on the 1994 Brazilian elections) appears to be rather excessive !!</mark>  

##### 3. Multiple temporal annotations for events

For events related to a time expression, a second annotation specifying its relationship with another event may also be added. 

> Guidelines: If an event does get a relation to a time expression, **a second annotation that specifies its relationship with another event may also be added.** 

Multiple annotation is supposed especially in the following cases:

- **3.1** In particular, if there is ***a clear temporal relation between the events***, they should be linked.

- **3.2** This is also the case when ***a set of events are all `:contained` within the same time expression.***

  > Guidelines: This is the case when a set of events are all `:contained` within the same time expression. The first event in the set of events only needs to be linked to the time expression. Subsequent events can receive two temporal annotations: one that relates it to the time expression and one that relates it to another event in the set.

- **3.3** In cases when an event overlaps with its referential expression (time or event), its temporal characteristics cannot be inferred. Thus, we should also add its relation to the metanode (typically `DCT`) to express it explicitly. Use one of the following relations: `:contained` (preferred), `:overlap`, `:after`, `:before`.

### Choosing the right temporal relation ("normal" relations)

Note that the labels characterize the relation **from a child to its parent** !!!

- `:contained` ... child is entirely contained within the parent; parent begins before child and parent ends after child; use this also for ***subevents***!

- `:contains` ... inverse relation, i.e., child contains the parent node (parent is entirely contained within the child); necessary when the child node is a state (and thus cannot serve as referential point);   

  > NOT in the Guidelines but present in English files (both `:contained` and `:contains` are used there)

- `:after`... child is after parent; use also for <u>purpose clauses</u> and <u>causally-related events</u>; for <u>modals</u> if they indicate future event (_he wants to come_).

- `:before` ... child is before parent (inverse to `:after`).

- `:overlap` ... child and parent overlap (but one is not fully contained in the other); 

  - use this also for <u>perfectly simultaneous events</u>, 

  - for some <u>semi-modals</u> (*dokázat využít*),

  - for some other (not necessarily semi-modal) light-verb constructions that are captured using two event nodes, such as _nastal zvrat_, _nezbylo než podat_,

    (however, prototypical <u>phase verbs</u> (_začít_) are merged with their lexical verbs _začít křičet_ --> *křičet* with the `:inceptive` aspect value)

  - ~~deverbal nouns captured using the result-of relation (and similar) 
    "result-of" is now used for "things" and "states", not for events -- the annotation where a deverbal noun is annotated as "event that is result-of event" is now only annotated as a single "event" -> therefore there is no issue for the temporal annotation~~

  - ML: ~~... event annotation only with verbs~~

### Special cases

##### 1 Complement-taking predicates

All events under the scope of complement-taking predicates (exemplified by *see, want*) should be linked with `:modal-predicate`  to their parent. <u>Then this parent (= the complement-taking predicate) serves as the parent/reference point for its complement.</u>  

In cases of <u>multiple events</u> under the scope of a complement-taking predicate, at least one of them must be temporally related to the parent event (typically the complement closest in time to the main predicate); others may be linked to each other.     

Examples (from the guidelines):

- [en] *I want to go to the city and visit a museum.*  
  timeline: ... ***want*** ... *go* ... *visit* ... (*want* being a complement-taking verb)  

  ```
  :temporal ((present-reference :contained want)
             (want :after go)     !!missing in the Guidelines??
             (want :after visit)) !!not city (as in the Guidelines)!!
  ```

- [en] *I saw him knock on the door.*   
  timeline: ***seeing*** and *knocking* overlap (*see* as a complement-taking verb)

  ```
  :temporal ((past-reference :contained see)
             (see :overlap knock))
  ```

- [en] *I wish she had read the book.*    
  timeline: *reading* ... ***wish*** (*wish* as a complement-taking verb)

  ```
  :temporal ((present-reference :contained wish)
           (wish :before read))  !!not city (as in the Guidelines)!!
  ```

##### 2 Reporting predicates

The same principle as for complement-taking predicates, i.e., <u>a reporting predicate serves as the time reference for at least one reported event.</u> 

With multiple reported events, annotators consider if they are ordered with respect to each other. At least one of the reported events must be linked to the reporting predicate; others may be linked to each other.  

Example:

- [en] *Magdalena said she arrived home, ate dinner, and will meet us at the theater..*   
  timeline: ... arrive ... eat ... **say** ... meet ... (*say* as the reporting verb)

  ```
  :temporal ((past-reference :contained say)
             (say :before eat)
             (eat :before arrive)
             (say :after meet)))
  ```

##### 3 Purpose clauses

<u>Always use the  `:after` temporal relation for events linked with the `:purpose` relation to the main predicate</u> (the main clause as a parent, the purpose clause/infinitive as a child).

- [en] *He went home (in order) to wash the dishes.*  
   timeline: ... **go** ... wash ...

  ```
  :temporal ((past-reference :contained go)
             (go :after wash))
  ```

##### 4 Causally-related events

<u>Always use the `:after` temporal relation for an event causally related to other event.</u>

Examples:

- [en] *the crops grew well because it rained enough*  
  timeline: ... rain ... grow ...

  ```
  (rain :after grow)
  ```

- [en] *the opening of the food can prompted my cat to meow*  
    timeline: ... open ... promt ... meow

  ```
  (open :after prompt)
  (prompt :after meow)
  ```

### Examples with (not so obvious) time expressions

- [cs] *Když **tento měsíc** dosáhla šesti procent, ...*

  -->  `(ROOT :depends-on tento měsíc)`

  [cs] *Když **za tento měsíc** dosáhla šesti procent, ...*

  **BUT:** duration --> unlocatable time expression

- [cs] *Na druhém místě je **zatím** blok Spolehlivý dům ...* .

  ... the temporal expression *zatím* 'so far/till now' means before DCT and also during DCT (although it might change in the future); based on the definitions of temporal relations, this would correspond to 

  --> `(DCT :contains zatím)`

- [cs] ***Víkendová** debata s  přítelem ...*

  ... the temporal expression *víkend* 'weekend' is an absolute concrete timex refering to one particular weekend  in September/August 1994 

  --> `(DCT :depends-on víkend)` 

- [cs] .*.. zkázu **doposud** nadějné předvolební kampaně Fernanda Henriqua Cardosa*

  ... the temporal expression *dosud/doposud* 'so far/till now' means before DCT and also during DCT (although it might change in the future)

  --> `(DCT :contains doposud)`

- [cs] *... která s ministrem **předtím** (= před debatou) natáčela interview.* 

  ... the temporal expression *předtím* means the period before *debata* 'the dabate' took place, i.e., the period delimited by the debate 

  `(debata :before předtím)` or `(předtím :after debata)`

---

### OUR Remarks

**Repeated mentions:**

Check whether **repeated mentions** of the same event got consistent annotation:

- the two (or more) mentions must have the same relation to `DCT`:
  - check that they do not specify colliding relations to `DCT`;
  - **Dan's comment:** Perhaps also check that none of them omits the relation?   
    This could be actually generalized: 
    Besides conflicts between explicit and inferred relations, we should also check that time expressions and events specify the minimally required relations
- if both of them specify their relation to a third node (or to a third and a fourth node which are coreferential), it must be the same relation.

**Mutual relations among temporal relations:**

As suggested by Dan:  

- the relations `:before`, `:after`, and `:contained` are transitive 
- `:before` is the opposite of `:after`
- `contains` and `contained` are the opposite relations
- if X is contained in Y and Z is `:before/:after` Y, then Z is also `:before/:after X`

**Dan's comments:** The validator can use the above rules to infer temporal relations between other pairs of nodes, where the relation is not annotated explicitly. And it must never happen that two information sources lead to conflicting relations between a given pair of nodes.

- `:overlap` does not provide information that can be used for inference but it is mutually exclusive with `:before`, `:after`, and `:contained`;
- `:depends-on` does not provide useful information; ~~and it should be probably avoided because usually we can use one of the more specific relations.~~ it is used only for absolute concrete timexs (e.g., *May 11, 2020*)

**TODO:** It would be nice if the validator van check a correct choice of the referential event (process), at least formally: 

(i) The parent event must be <u>a process</u>  (or finer-grained subtype) in the Aspect annotation (NOT, e.g., habitual, generic, or state aspect value),

(ii) The parent event 

- EITHER has the same parent and the same modal annotation as the annotated event 

- OR it has `:full-affirmative` relation to the `author` node in the modal dependency.
