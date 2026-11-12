Use this in place of the build brief when the answer is not yet known: finding a cause, reverse engineering, research. The lead's thinking goes into the suspects and the tests, not into a design.

GOAL
<the question to answer, and which line of the North Star it serves>
<what counts as an answer: the evidence that would settle it, decided before looking>

SUSPECTS
> The lead's candidate explanations, most likely first.
Yours to try to disprove: <which one>
- <explanation A> -> ruled out if <test and the result that would rule it out>
- <explanation B> -> ruled out if <test and result>
> Measure before you change anything. If the evidence points somewhere not listed, follow it and say so.

EXPECTED FAILURES
- <how this kind of search usually goes wrong> -> <how to avoid it>

ALREADY RULED OUT
- <what has been tested and excluded, with the evidence>

FILES
Yours:        <paths, including where findings are written>
Do not touch: <paths; always includes the gate scripts, NORTH_STAR.md, .orchestration/ and every other lane's files>
Read first:   <North Star section>, <findings so far>

STANDING LIMITS
<the environment-contract rules that apply, quoted, including any exclusive resource and how to take your turn>

GATE
Run:  <the command or procedure that reproduces the finding from scratch>
Pass: <yes or no: the finding reproduces, or the suspect is excluded with the stated evidence>

STOP AND REPORT IF
- two tests in a row tell you nothing new
- the next test needs a resource or file outside your lane
- your context passes <N> tokens

KILL RULE
<when to abandon this line of inquiry and record why>

REPORT
> Use the report format. Put every fact found (addresses, constants, names, versions) under FINDINGS with how it was verified, so that nobody has to find it twice.
