# Task plan

| Role | Responsible for | First task |
| --- | --- | --- |
| Leader | 3.1–3.2, demo, merging the report | Build the lab once the IP table is ready |
| Member 2 | Chapter 1 | Read the suggested sources, write 1.1 and 1.3 |
| Member 3 | 2.1–2.2 | Finalize the access matrix |
| Member 4 | 2.3–2.4, Introduction, Conclusion, Abstract | Draw the topology and IP table |
| Member 5 | 3.3–3.5 | Write test cases for the 3 scenarios |

## Order of work

Tasks in the "Waits for" column must finish first.

| ID | Task | Owner | Due | Waits for | Output |
| --- | --- | --- | --- | --- | --- |
| T1 | Agree on the title and access matrix; ask about the report deadline and grading criteria | Whole team | 23 Dec | — | Agreed matrix |
| T2 | Draw the topology, build the IP and port table | Member 4 | 24 Dec | T1 | Diagram, IP table |
| T3 | Build the rule table and ACL placement; write 2.3–2.4 | Member 4 | 26 Dec | T2 | Rule table, 2.3–2.4 |
| T4 | Write ACL theory (2.1) | Member 3 | 26 Dec | — | 2.1 with figures |
| T5 | Analyze threats (2.2) | Member 3 | 26 Dec | T1 | 2.2 |
| T6 | Write the overview and related work (1.1, 1.3) | Member 2 | 26 Dec | — | 1.1, 1.3 |
| T7 | Write requirements and approach (1.2, 1.4) | Member 2 | 26 Dec | T1 | 1.2, 1.4 |
| T8 | Write test cases for the 3 scenarios | Member 5 | 25 Dec | T1 | Test case table |
| T9 | Build the lab with network and SSH, no ACLs yet | Leader | 26 Dec | T2 | Base lab file |
| T10 | Run the test cases before ACLs | Member 5, Leader | 27 Dec | T8, T9 | Baseline screenshots |
| T11 | Apply ACLs layer by layer | Leader | 28 Dec | T3, T10 | Finished lab file |
| T12 | Test with ACLs, capture rule counters | Member 5 | 29 Dec | T11 | Result screenshots |
| T13 | Write 3.1–3.2 | Leader | 30 Dec | T11 | 3.1–3.2 |
| T14 | Write 3.3–3.5 | Member 5 | 30 Dec | T12 | 3.3–3.5 |
| T15 | Write the Introduction | Member 4 | 26 Dec | T1 | Introduction |
| T16 | Write the Conclusion and Abstract | Member 4 | 31 Dec | T14 | Conclusion, Abstract |
| T17 | Merge the report, contents, References | Leader | 1 Jan | T3–T7, T13–T16 | Full report |
| T18 | Each member makes slides for their part | Whole team | 2 Jan | T17 | Slide deck |
| T19 | Practice the demo, record a backup video | Leader, whole team | 2 Jan | T12 | Backup video |
| T20 | Final rehearsal, practice Q&A | Whole team | 3 Jan | T18, T19 | Ready to present |

## Lab chain (sets the pace)

```mermaid
flowchart TD
  T1[T1 Agree scope] --> T2[T2 Topology, IP]
  T1 --> T8[T8 Test cases]
  T2 --> T3[T3 ACL rule table]
  T2 --> T9[T9 Build lab]
  T8 --> T10[T10 Baseline tests]
  T9 --> T10
  T3 --> T11[T11 Apply ACLs]
  T10 --> T11
  T11 --> T12[T12 Post-ACL tests]
  T12 --> W[T13-T16 Writing]
  W --> T17[T17 Merge report]
  T12 --> T19[T19 Demo practice]
  T17 --> T18[T18 Slides]
  T18 --> T20[T20 Final rehearsal]
  T19 --> T20
```
