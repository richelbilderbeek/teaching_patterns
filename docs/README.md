# teaching_patterns

My collection of teaching patterns.

## Intro

All patterns and anti-patterns have different examples,
to make them easier to remember.

```mermaid
flowchart TD
  subgraph patterns
  backwards_design
  car_engine
  teaching_cycle
  scheduling_to_breathe
  hatching_the_egg
  conclude_the_race_won
  car_engine -.- teaching_cycle
  scheduling_to_breathe -.- |prerequisite for| hatching_the_egg
  end

  subgraph anti_patterns
  subgraph too_much_talk
    deluge
    fishing_expedition
    history_class
    subatomic_teaching
  end
  subgraph bloom_mismatch
    submarine_in_river
    no_rope
  end
  subgraph wrong_timing
    horse_without_carriage
    spell_class
    nostradamus_teaching
    scheduling_an_extra_meter
    smelling_the_air_in_the_oven
  end
  subgraph teacher_mismatch
    dark_cave
    forwards_design
    wrong_lighthouse
    fata_morgana
    declaring_the_race_won
    work_comes_first
  end
  end
  backwards_design --- |opposite| forwards_design
  spell_class --- |co-occur often| fata_morgana
  scheduling_to_breathe --- |opposite| scheduling_an_extra_meter
  scheduling_an_extra_meter --- |prevents| hatching_the_egg
  dark_cave --- |process vs endpoint| declaring_the_race_won
  conclude_the_race_won --- |opposite| declaring_the_race_won
  dark_cave --- |general vs by choice| work_comes_first
  scheduling_an_extra_meter --- |both cut thinking time| smelling_the_air_in_the_oven
```


## Patterns


## Backwards design <!-- Alternative name: Summit-first planning -->

=== "Google Gemini"

    ![Backwards design image](backward_design_phases_nature.png)

=== "Claude"

    ![Backwards design image](claude_backwards_design.svg)

When designing a new lesson, starting with the goal
in mind.

Related patterns: 

- Opposite: [Forwards design](#forwards-design).

## Teaching cycle <!-- Alternative name: The learning loop -->

=== "Google Gemini"

    ![Teaching cycle](teaching_cycle.svg)

=== "Claude"

    ![Teaching cycle](claude_teaching_cycle.svg)

E.g. the evidence-based teaching cycle from Bell:

```mermaid
classDiagram

    Phase

    Prior
    Present
    Challenge
    Feedback
    Repeat

    Phase <|-- Prior
    Phase <|-- Present
    Phase <|-- Challenge
    Phase <|-- Feedback
    Phase <|-- Repeat

    Prior --> Present
    Present --> Challenge
    Challenge --> Feedback
    Feedback --> Repeat
    Repeat --> Prior
```

## Car engine <!-- Alternative name: All pistons, one crankshaft -->

=== "Google Gemini"

    ![Car engine](car_engine.svg)

=== "Claude"

    ![Car engine](claude_car_engine.svg)

When all the phases of a teaching cycle are about the same learning
outcomes at the same Bloom level, similar to a car engine in which each
piston does a similar thing.


```mermaid
classDiagram

    Phase

    Prior
    Present
    Challenge
    Feedback
    Repeat

    Phase <|-- Prior
    Phase <|-- Present
    Phase <|-- Challenge
    Phase <|-- Feedback
    Phase <|-- Repeat

    Prior --> Present
    Present --> Challenge
    Challenge --> Feedback
    Feedback --> Repeat
    Repeat --> Prior

    Prior --> LearningOutcome
    Present --> LearningOutcome
    Challenge --> LearningOutcome
    Feedback --> LearningOutcome

    LearningOutcome

    LearningOutcome: level
```

## Conclude the race won <!-- Alternative name: The photo finish -->

![Conclude the race won](claude_conclude_the_race_won.svg)

When you observe that you have achieved
your teaching goals. This can be
in any way and at any time.

Related patterns:

- Declaring the race won: this anti-pattern is about
  assuming your teaching goals, without any
  observations or measurements

## Hatching the egg <!-- Alternative name: The patient hen -->

![Hatching the egg](claude_hatching_the_egg.svg)

A hen takes the time to hatch an egg;
it cannot be speed up or rushed.

When a teacher waits for learning to occur,
by being available, yet without disturbing.

Related patterns:

- Scheduling to breathe: the prerequisite for this
  pattern
- Scheduling an extra meter: in this anti-pattern,
  content is crammed, so this pattern will never
  occur

## Scheduling to breathe <!-- Alternative name: Room to think -->

![Scheduling to breathe](claude_scheduling_to_breathe.svg)

Scheduling in such a way that learners can
focus long enough, without feeling rushed.

Related pattern:

- Scheduling an extra meter: in this anti-pattern,
  content is crammed

## Anti-patterns

## Dark Cave <!-- Alternative name: Painting blindfolded -->

=== "Google Gemini"

    ![Dark Cave](dark_cave.svg)

=== "Claude"

    ![Dark Cave](claude_dark_cave.svg)

When you teach without monitoring your effectiveness,
similar to teaching painting in a dark cave: you cannot see
and are hence 'teaching in the dark'.

Example monologue:

- Teacher: [60 minutes monologue].
  I see I have run out of time, so I will skip the exercises.

Problem:

- There is no feedback if the learners understood what you tried to teach

Solution:

- Make the learning of the learners visible, so you can conclude how
  effective your teaching was

Related patterns:

- Declaring the race won: this is assuming the teaching has
  been effective at the end, without monitoring
- Work Comes First: this is the choice of a teacher
  to not actively monitor the progress of the learners
  to do his/her own work

### Declaring the race won <!-- Alternative name: The premature victory lap -->

![Declaring the race won](claude_declaring_the_race_won.svg)

When the teacher declares that the learners have learned
something.

Example monologue:

- Teacher: [One hour monologue] Now you have learned
  advanced quantummechanics.
- Teacher: [One hour monologue] Now I have taught you
  advanced quantummechanics.

Problem:

- It is unknown if the learners have actually learned what
  what just being taught. 

Solution:

- Monitor the progress of the learners
- Use correct language: 'Now you have heard me talk about
  quantum mechanics' or 'Now I have talked about
  quantum mechanics'

Related pattern:

- Conclude the race won: this pattern is about
  measuring/observing that the learning
  outcomes are reached
- Dark Cave: this is the process (i.e. not the endpoint)
  of unmonitored teaching 

### Deluge <!-- Alternative name: A firehose for a sip -->

=== "Google Gemini"

    ![Deluge](deluge.svg)

=== "Claude"

    ![Deluge](claude_deluge.svg)

If the exercise is to lift a foot,
there needs to be little talk: just lift that foot!

Example monologue:

- Teacher: a human foot has many bones, joints and muscles.
  It is connected to the lower leg.
  The lower leg has two bones, the thigh bone and the shin bone.
  The lower legs are connected via the knee to the upper leg.
  The upper leg is only one bone.
  Via a so-called 'ball and socket joint' in the hip,
  we can lift our upper leg. As the lower leg is attached to the
  upper leg, and the foot is attached to the lower leg,
  we can lift our foot from our hips.
  Now for the exercises: lift you foot

Problem:

- Not all information is relevant to the exercise

Solution:

- Limit the amount of details added beyond what is needed to be able to
  do the exercise

## Fata Morgana <!-- Alternative name: The spoken spreadsheet -->

![Fata Morgana](claude_fata_morgana.svg)

When many things are compared, without the visual aid of a table or graph.
Like a Fata Morgana, it is only air (i.e. sound).

- Teacher: to store many objects, one can use, among others
  `array`, `stack` and `vector`.
  `array` allows for random access of its elements, yet it has a
  fixed size.
  `stack` and `vector`, however, these can grow in size,
  `stack` allows access and growth only at the top position,
  where `vector` allows random-access and growth at the top position.

Problem:

- This is too much info to keep in mind

Solution:

- Display a table

Container|Size    |Access       |Add elements
---------|--------|-------------|------------
array    |Fixed   |Random-access|Impossible
stack    |Can grow|Only top     |Only at top
vector   |Can grow|Random-access|Only at top

Related patterns: 

- Co-occurs easily with [Harry Potter spell class](#harry-potter-spell-class).

## Fishing expedition <!-- Alternative name: Casting lines everywhere -->

=== "Google Gemini"

    ![Fishing expedition](fishing_expedition.svg)

=== "Claude"

    ![Fishing expedition](claude_fishing_expedition.svg)

```mermaid
classDiagram
    Pet <|-- Cat
    Pet <|-- Dog
    Pet <|-- Turtle

    BodyTemperatureRegulation <|-- Homeotherm
    BodyTemperatureRegulation <|-- Ectotherm

    Pet : n_limbs
    Pet : BodyTemperatureRegulation
    Cat: 4 limbs
    Cat: Homeotherm
    Dog: 4 limbs
    Dog: Homeotherm
    Dog: Good smell
    Dog: Can be trained
    Turtle: 4 limbs
    Turtle: Ectotherm
```

If the topic is X, stick to talking about X.

Example monologue:

- Teacher: the topic of today is the cat. The cat is a pet.
  There are many other pets, for example dogs and turtles.
  Both cats and dogs and turtles have four limbs. 
  <span style="color:red">
  Turtles are ectotherm, or 'cold-blooded', which means that they
  need to be in a warm environment to stay warm.
  </span>
  Dogs and cats are
  homeotherm, or 'warm-blooded', so they can survive in a wide
  range of temperatures. 
  <span style="color:red">
  Dogs have a good smell and can be trained,
  so the police uses this to find things such as corpses or drugs.
  </span>

Problem:

- Not all information is relevant for the topic.

Solution:

- Consider if the content is a part-of the topic.
  If needed, increase the scope of the topic.

## Forwards design <!-- Alternative name: Packing without a destination -->

=== "Google Gemini"

    ![Forwards design image](forward_design_phases_nature.png)

=== "Claude"

    ![Forwards design image](claude_forwards_design.svg)

When designing a new lesson, starting with the core of the course content.

Problem:

- Without a goal in mind, your design will be chaotic, such
  as going in circles, losing overview, too much content

Solution:

- Use backwards design instead

Related patterns: 

- Opposite: [Backwards design](#backwards-design).

## Harry Potter spell class <!-- Alternative name: Jargon avalanche -->

=== "Google Gemini"

    ![Spell class](spell_class.svg)

=== "Claude"

    ![Spell class](claude_spell_class.svg)

When too many new technical terms are used at the same time,
making it sound as if in an Harry Potter spell class.
 
Example monologue:

- Teacher: Right, I just explained these, now let's compare them.
  In a duel, Protego feels steadier than Expelliarmus,
  Stupefy sounds sharper than Impedimenta, and Petrificus Totalus
  is more decisive than Confundo.
  Finite Incantatem has a cleaner finish than Protego,
  while Expelliarmus is bolder than Stupefy.
  What do you think: does Impedimenta feel more measured than Confundo,
  or is Petrificus Totalus the more decisive choice?
- Teacher: to store many objects, one can use `list`, `array`, `vector`
  and `deque`. `vector` is the default choice for a collection
  of objects. If you want to express the size of this collection, consider
  using `array`. `list` is a `vector` that may be better when you
  need to do many insertions; `vector`
  only allows adding items at the end. If you want to add items at the
  end and beginning, the `deque` may be superior.

Problem:

- Learns can only remember a couple of new terms at the same time

Solution:

- Cut up the theory by exercises in which the learners familiarizes
  him/herself with a smaller set of new terms at the same time

Related pattens:

- Co-occurs easily with [Fata Morgana](#fata-morgana)

## History class <!-- Alternative name: Museum tour -->

=== "Google Gemini"

    ![Archeology class](archeology_class.svg)

=== "Claude"

    ![Archeology class](claude_history_class.svg)

If the theory discusses things that are now longer relevant.

Example monologue:

- Teacher: we used to do A. Doing A was a lot of work.
  Nowadays we do B, which is way easier. In the exercise, do B.

Problem:

- Unless teaching history, the past is irrelevant to solve
  problems in the present

Solution:

- Remove all references to the past that have no relevance
  to the exercises

## Horse without carriage <!-- Alternative name: The runaway lecturer -->

=== "Google Gemini"

    ![Horse without carriage](horse_without_carriage.svg)

=== "Claude"

    ![Horse without carriage](claude_horse_without_carriage.svg)

If you start teaching without building rapport (i.e. a connection with the
learners).

Example monologue:

- Teacher: [1 hour monologue].
  Any questions?
- Learners: [silence]

Problem:

- Without building rapport with the learners and taking them with you,
  you will loose them

Solution:

- Build rapport
- Interact with the learners to make sure they follow along


## No rope <!-- Alternative name: The missing ladder -->

=== "Google Gemini"

    ![No rope](no_rope.svg)

=== "Claude"

    ![No rope](claude_no_rope.svg)

When you teach at a lower Bloom level than the exercises
require: the teacher provides no rope to climb a mountain

Example monologue:

- Teacher: there are many mountains. The Himalayas are mountains.
  The Andes are mountains. The Rocky Mountains are mountains.
  Now for the exercises. Explain the differences between these three
  mountains using plate tectonics.
  
Problem:

- There is a gap between the too-simple explanation and the high-level
  exercise.

Solution:

- Match the level of explanation with the level of the question

## Nostradamus teaching <!-- Alternative name: The IOU explanation -->

=== "Google Gemini"

    ![Nostradamus teaching](nostradamus_teaching.svg)

=== "Claude"

    ![Nostradamus teaching](claude_nostradamus_teaching.svg)

When you forward your own teaching to the future.

Example monologue:

- Teacher: We will talk about A, B and C. I will talk about A later.
  B is easier than A, where C is more complex than A.
  
Problem:

- The learners need the postponed concepts now to understand what this is
  about.
- This is not a problem when this is about course logistics (e.g. 'Later today,
  we will have an evaluation' or 'This will be explored in more detail
  in the exercise')

Solution:

- Reorder your talk.
  Discuss the concepts at the right time, limit moving things to the future.

## Scheduling an extra meter <!-- Alternative name: Just one more slide -->

![Scheduling an extra meter](claude_scheduling_an_extra_meter.svg)

In sprinting, there are certain fixed distances
that are practiced, e.g. 100 meter and 1000 meter.
This pattern is similar to practice sprinting 101
meter instead.

In teaching, this is scheduling a bit more time,
to teach 'just that little bit extra content'.
This could still be valid if scheduled well.
However, this is an anti-pattern as this ends
up into cramming too much content in one session.

Examples:

- Scheduling 5 minutes more than a typical session length,
  because 'that may just be enough'

Problems:

- During sessions, either exercises (where the actual
  learning happens) are skipped or given too little time.

Solutions:

- Reduce the amount of content
- Schedule a full extra session

Related patterns:

- Scheduling to breathe: this is scheduling enough time
- Smelling the air in the oven: instead of interrupting the
  learning by a break, you interrupt by breaking the focus
  needed for learning

## Smelling the air in the oven <!-- Alternative name: Opening the oven too early -->

![Smelling the air in the oven](claude_smelling_the_air_in_the_oven.svg)

<!-- Metaphores that are more self-defeating: -->
<!-- Blowing out a candle to see how bright the room was -->
<!-- Unplugging a refrigerator to hear if the motor is running -->

When one is baking a cake and one likes the smell of cake,
it is tempting to open the oven mid-bake. Smelling the cake,
however, gives no information if the cake is done (for that, you need to
**look** inside the oven), but it may ruin this process.

When you interrupt the learners' thinking by starting to talk.
This can be for many reasons, such as the teacher
feeling uncomfortable with silence or the teacher being bored.

Problem:

- Learners need time to think

Solution:

- Schedule time for the learners to think.
- Provide mechanisms for the learners to
  initiate a question to you if they have any.

Related patterns:

- Scheduling an extra meter: here the learners are interrupted
  by a break or end of a session, hence they also never get
  the proper time to think

## Subatomic teaching <!-- Alternative name: Microscope at the playground -->

![Subatomic teaching](claude_subatomic_teaching.svg)

In our human experience, we rarely need to know how reality
behaves at a sub-atomic level. For example, parents never tell their kids
which sub-atomic processes to watch out for when going outside and play.
Our teaching should also be at the right level of detail.

When you teach in more detail than is relevant.

- Teacher: the water molecule consists out of hydrogen and
  oxygen atoms.
  <span style="color:red">
  Hydrogen has one proton and one electron,
  but it can also have one or two more neutrons.
  Oxygen has 8 protons, 8 electrons and 8-10 neutrons.
  </span>
  What kind of gases can theoretically form from water?

Problem:

- The details are irrelevant

Solution:

- Remove the irrelevant details 

## Submarine in a shallow stream <!-- Alternative name: Scuba gear for a puddle -->

=== "Google Gemini"

    ![Submarine in river](submarine_in_river.svg)

=== "Claude"

    ![Submarine in river](claude_submarine_in_river.svg)

For diving in a shallow stream, one does not need a submarine:
simply holding your breath will do.

When you teach at a deeper Bloom level than the exercises
require: one takes a submarine to dive to the bottom of a river.

Example monologue:

- Teacher: [monologue that evaluates the pros and cons of multiple
  types of submarines].
  Now for the exercises. Which types of submarines are there?
  
Problem:

- There is a gap between the too-complex explanation and the basic
  exercise.

Solution:

- Match the level of explanation with the level of the question

## Work Comes First <!-- Alternative name: Headphones on -->

![Work Comes First](claude_work_comes_first.svg)

When a teacher gives an exercises and
starts to work on his/her own work directly.

Problem:

- It suggest the teacher is not available and/or does
  not care about the learners

Solution:

- Be there for the learners during your own exercise

Related pattern:

- Dark Cave: this is not monitoring the progress of the
  learners in general

## Wrong lighthouse <!-- Alternative name: Steering by applause -->

=== "Google Gemini"

    ![Wrong lighthouse](wrong_lighthouse.svg)

=== "Claude"

    ![Wrong lighthouse](claude_wrong_lighthouse.svg)

When you listen to the wrong information to improve your teaching,
similar to a boat going to the wrong lighthouse.

Examples:

- 'Rate the course' asked to learners: there is no evidence for
  correlation with course quality
- 'How satisfied are you with the course?' asked to learners:
  there is no evidence for
  correlation with course quality
- 'Would you recommend this course?' asked to learners:
  correlates most strongly with the help provided by the
  tutors
- 'How confident are you in [learning outcome]?' asked to learners:
  learners cannot assess their own skill, hence this question cannot
  be used to assess to which extent the learning outcomes have been
  achieved

Solutions:

- To grow as a teacher: do peer observation with another teacher
- To assess to which extent the learning outcomes have been
  achieved: use tests



  
<!-- 

Misc notes

- What are the equivalent to functions, classes, variables?
  I feel the Bloom verbs are functions.

-->


