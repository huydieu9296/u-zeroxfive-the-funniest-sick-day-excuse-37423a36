# The Funniest Sick-Day Excuse

[![Bounty](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)
[![Rank](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)
[![Reward](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)

One line, under 200 characters: a sick-day excuse a boss might half
believe and a coworker would laugh at. Fresh idea — no fever, no dog, no
dead grandmother — with the twist near the end: HR is the cat, and the
leave is already approved.

## Entry

> I can't come in today — my bed has filed a formal complaint about my absence, and HR (my cat) has already approved the leave.

125 characters, one line, one sentence.

## Run

```sh
node main.ts
# writes the entry to $MAKEFUN_OUTPUT_DIR/entry.txt (default /output/entry.txt)
```

`main.ts` checks the entry before writing it: 1–200 characters, a single
line, exactly one sentence, and it must agree with `entry.txt` when that
file is present.

## Why this excuse works

The excuse escalates twice: first the bed files a formal complaint, then
HR turns out to be the cat. Both halves are bureaucratic language applied
to a bedroom, so the boss hears a process — complaint filed, leave
approved — while the employee never actually leaves the bed.
