# HatsDD wiki

One page per part: what it is for, why it has the shape it has, what the measurements say about
it, and how to change it for yourself. The numbers themselves are in
[bench/RESULTS.md](https://github.com/sebesjoberg/hatsdd/blob/main/bench/RESULTS.md).

## Start here

- [The thinking behind hatsdd](Thinking): why there are so few rules.
- [Hats](Hats): one agent, a hat per job, and why.
- [Who drives](Driving): you in the loop by default, and handing over the driver's seat.
- [Extending playbooks](Extending): change one step with a plain skill of your own, or
  replace a playbook.
- [Working agreements](Working-agreements): the few hundred words every session gets.
- [Hooks](Hooks): what runs without the model deciding to.
- [Commands](Commands): `hat`, `drive`, `duck`, `grill`, `challenge`, `eli5`, `tldr`, `handoff`, `miss`.
- [Other coding agents](Agents): what installs where, and what is verified.

## Playbooks, by hat

| Hat | Playbook | Typical prompt |
| --- | --- | --- |
| product | [spec](Playbook-spec) | "spec this: ..." |
| builder | [work-item](Playbook-work-item) | "SHOP-12, go ahead" |
| shipper | [finish](Playbook-finish) | "make a pr" |
| release | [release](Playbook-release) | "release" |
| release | [backport](Playbook-backport) | "fix this cp", "take this to 8.0" |
| detective | [investigate](Playbook-investigate) | "why does X happen" |
| reviewer | [review](Playbook-review) | "review this properly" |

## Not hats

Some parts belong to no hat and apply under all of them: the
[working agreements](Working-agreements), the [hooks](Hooks), the [commands](Commands),
and three playbooks that maintain the method itself: [reflect](Playbook-reflect),
[enforce](Playbook-enforce) and [new-playbook](Playbook-new-playbook).

## How to read the evidence lines

Each page ends with what was measured. Three words are used on purpose:

- **Measured**: a behaviour case fails without the part and passes with it.
- **Routes**: a short prompt fires the playbook, checked with `claude plugin eval`. That shows it
  is found, not that it helps.
- **Unmeasured**: no case shows a difference yet. The part is a written procedure, kept because
  the job cannot be graded from one prompt, and it is the first candidate for removal.
