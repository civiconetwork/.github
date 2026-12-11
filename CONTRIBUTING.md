# Contributing to CIVICO

Thank you for wanting to help. CIVICO is an open protocol, and it gets better when people from different fields
take part. You do not need to write code, and you do not need permission to start.

Every contribution starts in the same place: open an
[issue](https://github.com/civicoprotocol/.github/issues) and tell us what you have in mind. We reply on the
issue and help you find the right next step.

## Ways to contribute

### 1. Shape the protocol

The rules of CIVICO are written as **CIVICO Improvement Proposals (CVIPs)**. A CVIP covers how Points are
issued and used, how nodes join, how outside systems connect, or how the process itself works. Anyone can write
one: a developer, an institution, a community group or a citizen. No fee, sponsor or membership is needed.

How a CVIP moves:

```
 Idea ─► Draft ─► Review ─► Last Call ─► Final
```

1. **Idea.** Open an issue that starts with `CVIP idea:`. Say what problem you see, who it affects and what you
   would change. Keep it short. One idea per issue.
2. **Draft.** If the idea holds up, write it in the CVIP template. Editors check that it is complete, give it a
   number and publish it as a Draft. Editors check the form, not whether the idea is good.
3. **Review and Last Call.** The Federated Council and the nodes review it in public. Last Call lasts at least
   30 days for changes to the core rules and 14 days for the rest.
4. **Final.** The Council publishes the decision with its reasons. A Final CVIP still binds no node by itself:
   each node decides whether and when to adopt it, under its own law.

The template asks for these sections, in order: summary, motivation, specification, rationale, backward
compatibility, security and privacy, and conformance tests (needed for changes to the core rules). A reference
implementation is optional.

#### Rules no CVIP can break

Every CVIP must keep these eight rules. A proposal that breaks one is not taken forward.

1. **Changes look forward.** No change may reduce Points already earned.
2. **Care comes first.** No change may disrupt clinical care.
3. **No cash, no transfer.** No sale, transfer, cash value, yield or fee tied to Points.
4. **Two keys always.** Points always need signatures from two different institutions.
5. **No personal data on any ledger.**
6. **Nobody governs by holding Points, money or keys.**
7. **Whoever pays does not control.** Funders get no say over who is eligible, what is issued or how it is
   verified.
8. **Everything is published,** including the reasons for each decision.

### 2. Review the design

Read our documents and tell us where they are wrong, unclear or missing something. Questions about
verification, privacy, fairness, governance and abuse are especially welcome. Open an issue that starts with
`Review:` and say which part you mean.

### 3. Bring your field

CIVICO is as much about people and institutions as about technology. We need help with:

- **Philosophy and ethics:** what reciprocity means, and what should never be counted.
- **Policy and law:** how a node fits local law, identity rules and financial regulation.
- **Governance:** how nodes, councils and communities make and publish decisions.
- **Research:** evidence on volunteering, care work, recognition and incentives.
- **Design and writing:** making the protocol simple to understand and to use.
- **Translation:** taking the documents to more languages.

Open an issue that starts with `Help:` and tell us what you would like to work on.

### 4. Build

Developers can help with schemas, reference tools, conformance tests and the hooks that let existing apps send
verified service records. Tell us what you would like to build before you start, so we can point you to the
right specification and avoid duplicate work.

### 5. Join a pilot

Institutions that could confirm or verify service, providers who could offer something back, and communities
that want to run a node can all take part. Open an issue that starts with `Pilot:` and tell us who you are and
what you have in mind.

## Ground rules

- **No personal data.** Never post names, phone numbers, ID numbers, health details or anyone's private
  information in an issue, a proposal or a document, even as an example. Use made-up examples.
- **Security problems stay private.** Do not open a public issue for a vulnerability. Use **Report a
  vulnerability** on this repository's Security tab instead.
- **Be kind and specific.** Criticise ideas, not people. Say what you would change, and why.
- **Show your sources.** If you state a fact or a number, link where it comes from.
- **Licence.** CVIPs are published under CC0 1.0. By contributing, you agree that your contribution can be
  published under that licence, or under the licence of the repository it goes into.

## What happens next

The core team reads every issue. We may ask questions, point you to a document, or suggest how to take your
idea forward. Decisions on the protocol are made in public, with the reasons written down, so you can always see
why something was accepted or not.
