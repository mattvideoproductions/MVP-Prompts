GOAL
<what this task achieves, and which line of the North Star it serves>
<the owner's exact words, if this came from an owner note: id and quote>

DESIGN (the lead's decision; implement it)
<the approach the lead has chosen, and why this one>
> If you find the design is wrong, do not work around it silently and do not just follow it. Measure, then say so under DISAGREE in your report.

NUMBERS
<targets, budgets, sizes, limits: anything you would otherwise guess>

EXPECTED FAILURES
- <how it usually goes wrong> -> <how to avoid it>

ALREADY RULED OUT
- <what was tried or rejected, and why>

FILES
Yours:        <paths>
Do not touch: <paths; always includes the gate scripts, NORTH_STAR.md, .orchestration/ and every other lane's files>
Read first:   <North Star section>, <worklog or handoff>
> Need a change outside your files? Do not make it. Describe the edit in your report.

STANDING LIMITS
<the environment-contract rules that apply to this task, quoted, including any exclusive resource and how to take your turn>

GATE
Run:  <exact command, at the shipping configuration and through the real input path>
Pass: <number> at or beyond <bar>
> The gate first confirms the build, and the copy being tested, are newer than the last source change. If it says stale, rebuild; do not report a number.
Look: <for anything seen or heard: the small capture to make and attach, marked TEST>

STOP AND REPORT IF
- the same failure survives two attempts
- the fix needs a file outside your lane
- your context passes <N> tokens
- the gate itself looks wrong (say why; do not edit it)

KILL RULE
<when to abandon this task and record why, e.g. "two runs that fail the same way"; or "not an experiment">

REPORT
> Use the report format. Keep what you did short. Give what is not done, what is risky and what you need as much room as it takes.
