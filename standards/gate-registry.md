# Gate registry

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

This file is the data that [judgement.md](judgement.md) reads: the class holds, the app managers and the registered automation accounts. Agents and merge services MUST read these lists from here and nowhere else (judgement.md, paragraph 11).

Changing a row is an ordinary pull request that a maintainer approves ([RFC-0000](../rfcs/0000-decision-process.md) §1.1). Changing this file's format, or who may add rows, is an amendment under RFC-0000 §1.2. A row MUST use a GitHub login and MUST NOT use a real name.

## Who may add rows

- An app manager row, and a class hold that concerns one app only, SHOULD be proposed by that app's maintainers and MUST be approved by a maintainer.
- A suite-wide class hold MUST be approved by a maintainer. Any maintainer MAY propose one.
- An automation account row MUST be approved by a maintainer and MUST name the operator, who is a person.

## Class holds

A class hold blocks Ship and Show changes in its class until its gate owner clears it (judgement.md, paragraph 9). Each row names the class, its gate owner and the RFC or standard that defines the class.

| Class | Gate owner | Defined in |
| --- | --- | --- |
| _No class holds yet._ | | |

## App managers

An app manager is the gate owner for hold labels set on that app's pull requests (judgement.md, paragraph 10). Maintainer status is not given by this table; it comes from RFC-0000 §2.1.

| App repository | App manager (GitHub login) |
| --- | --- |
| _No app managers yet._ | |

## Automation accounts

An automation account commits under its own identity. It is exempt from the commit-author rule in judgement.md, paragraph 29, and its operator is named here (judgement.md, paragraph 30).

| Account (GitHub login) | Operator (GitHub login) | Purpose |
| --- | --- | --- |
| _No automation accounts yet._ | | |
