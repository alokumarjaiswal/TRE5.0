# Day 1 · Diagnostic answer key

Open this after attempting [all 40 questions](Day-01-Diagnostic.md). Award one point for each correct answer and zero for each wrong or blank answer. Flag correct guesses for review even though they earn a point. This mixed practice score cannot predict a qualifying result.

| Section | Record your raw score |
|---|---|
| Computer Science, Q1–20 | ___ / 20 |
| TRE General Studies, Q21–30 | ___ / 10 |
| STET teaching, Q31–36 | ___ / 6 |
| STET other skills, Q37–40 | ___ / 4 |
| STET teaching and other skills combined | ___ / 10 |
| Total, CS + GS + combined STET skills | ___ / 40 |

## Computer Science

| Q | Answer | Topic and check |
|---:|:---:|---|
| 1 | C | Signed integers. The unsigned value is 235. Subtract 256 because the high bit is set, giving −21. |
| 2 | A | Boolean algebra. Factor out A. The remaining expression is B OR NOT B, which always equals 1. |
| 3 | D | Memory. 2¹⁸ bytes divided by 1,024 gives 256 KiB. |
| 4 | B | Arrays. The element offset is 2 × 5 + 3 = 13. Its address is 2048 + 4 × 13 = 2100. |
| 5 | B | C++ references. `y` aliases `x`, so both become 7. The separate copy `z` doubles to 6. The final sum is 13. |
| 6 | D | Python lists. The slice creates a separate three-item list. Appending through `c` changes `a`, whose sum becomes 21. |
| 7 | A | Queues. The first two removals take 4 and 7. The remaining queue is 9, 2 in that order. |
| 8 | C | Graphs. BFS processes vertices by increasing distance in edges from the source. |
| 9 | D | Recurrences. Each internal level costs n across all calls, with log₂ n such levels and n leaves. |
| 10 | B | Scheduling. Run the bursts in order 2, 4, 8. The waiting times are 0, 2 and 6 ms, averaging 8/3 ms. |
| 11 | C | Paging. The sequence gives fault, fault, fault, hit, fault, fault. A FIFO hit leaves the insertion order unchanged, so 4 evicts 1. |
| 12 | A | Normalization. A one-attribute key precludes partial dependency. B determines the nonprime attribute C without being a superkey, violating 3NF. |
| 13 | D | SQL. Three X rows match. The distinct non-null marks contain only 7. |
| 14 | C | Subnetting. Six host bits give blocks of 64. The block containing 146 runs from 128 through 191. |
| 15 | A | Networking. DNS resolves a host name to an IPv4 address through an A record. |
| 16 | D | Testing. Branch coverage checks whether each decision outcome has been exercised. |
| 17 | B | C++ polymorphism. Virtual dispatch through the base reference calls the child override, which returns 5. |
| 18 | C | Automata. Track the number of ones modulo 3. Each pair of remainders can be distinguished by appending enough ones to make one remainder zero. |
| 19 | B | A* search. Add g and h. The costs for P, Q, R and S are 10, 8, 9 and 12. Q has the minimum. |
| 20 | A | Multimedia. MIDI describes musical events that a synthesizer can render using different sounds. |

## TRE General Studies

| Q | Answer | Topic and check |
|---:|:---:|---|
| 21 | B | Maths. A price of 100 becomes 120 and then 96, a 4% fall. |
| 22 | C | Maths. Two ratio units equal 12 students. Eight units originally totalled 8 × 6 = 48. |
| 23 | A | General awareness. Article 324 assigns state legislature elections to the Election Commission of India. State election commissions handle local body elections. |
| 24 | D | General awareness. Articles 148–151 cover the Comptroller and Auditor General and audit reports. |
| 25 | D | Science. The branch currents are 12/6 = 2 A and 12/3 = 4 A. They sum to 6 A. |
| 26 | B | Science. A drop of two pH units increases hydrogen ion activity by 10² = 100. |
| 27 | A | National movement. The Champaran struggle addressed forced indigo cultivation under the tinkathia system. |
| 28 | C | National movement. The Lahore session adopted complete independence in December 1929. |
| 29 | B | Geography. The Son flows into the Ganga from the south near Patna. The other three approach from the north. |
| 30 | D | Geography. Rivers deposit sand, silt and clay across floodplains, building alluvial soils. |

## STET teaching and other skills

| Q | Answer | Topic and check |
|---:|:---:|---|
| 31 | C | Objectives. Conversion is observable and four correct out of five defines success. |
| 32 | A | Assessment. The teacher uses evidence of learning to adjust the next lesson. |
| 33 | B | Bloom’s taxonomy. Separating steps and relating them to performance is analysis. Evaluation would require judging against criteria. |
| 34 | D | Microteaching. Feedback informs replanning, followed by reteaching and further feedback. |
| 35 | C | Assessment. Everyone is measured against the same preset standard of eight correct. |
| 36 | A | Teaching methods. Support is gradually withdrawn as learners become independent. |
| 37 | D | General knowledge. UNESCO’s headquarters are in Paris, France. |
| 38 | B | Environmental science. Excess nutrients promote algal growth. Decomposition consumes dissolved oxygen. |
| 39 | A | Aptitude. The two legs take 2 hours and 1 hour. Average speed is 120/3 = 40 km/h. |
| 40 | C | Reasoning. Every wireless router mentioned in the premise is also a device, establishing that some devices are wireless. |

## Next review

1. Record the three section scores, time used and number of confident errors. Keep this mixed diagnostic separate from full mock scores.
2. In the workbook’s **Error Log**, enter one priority miss or uncertain guess from each section. Write the rule you missed and one change that would produce a new question. For Q4, for example, change the number of columns and recompute the address.
3. Retest these without notes on **2, 8 and 15 January 2027**. Keep a topic on the review list if you still need the original answer to explain it.
