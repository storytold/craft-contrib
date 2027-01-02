# Gate registry

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

This file is the data that [judgement.md](judgement.md) reads: the class holds, the app managers and the registered automation accounts. Agents and merge services MUST read these lists from here and nowhere else (judgement.md, paragraph 12).

## 1. Changing rows

1. A row is changed by an ordinary pull request that a maintainer approves ([RFC-0000](../rfcs/0000-decision-process.md) §1.1). Changing this file's format, or who may add rows, is an amendment under RFC-0000 §1.2.
2. A row MUST use a GitHub login and MUST NOT use a real name.
3. An app manager row, and a class hold that concerns one app only, SHOULD be proposed by that app's maintainers and MUST be approved by a maintainer. A suite-wide class hold MUST be approved by a maintainer, and any maintainer MAY propose one.
4. Removing a row, or reassigning it, MUST record on the pull request the clearance of the row's current owner: the gate owner for a class hold, or the app manager for an app manager row (judgement.md, paragraph 13). A row removed or reassigned without that clearance stays as it was.

## 2. Class holds

5. A class hold blocks Ship and Show changes in its class until its gate owner clears it (judgement.md, paragraphs 9 and 10). Each row names the class, its gate owner and the RFC or standard that defines the class.

| Class | Gate owner (GitHub login) | Defined in |
| --- | --- | --- |
| _No class holds yet._ | | |

## 3. App managers

6. An app manager is the gate owner for a class hold that concerns that app alone, and the first person asked about an Ask item in that repository. An app manager has no authority over a hold label (judgement.md, paragraphs 10 and 11). Maintainer status is not given by this table; it comes from RFC-0000 §2.1.
7. An app with no row has no app manager. Its Ask items go to the gate owners in judgement.md, paragraph 10.

| App repository | App manager (GitHub login) |
| --- | --- |
| [wordcraft](https://github.com/storytold/wordcraft) | benandez |
| [photocraft](https://github.com/storytold/photocraft) | davidmann4 |
| [vectorcraft](https://github.com/storytold/vectorcraft) | dotCooCoo |
| [stencilcraft](https://github.com/storytold/stencilcraft) | dylanmtaylor |
| [craft-anything](https://github.com/storytold/craft-anything) | justinjohn0306 |
| [soundcraft](https://github.com/storytold/soundcraft) | s0lidr0ck |
| [figcraft](https://github.com/storytold/figcraft) | bflatastic |
| [designcraft](https://github.com/storytold/designcraft) | _vacant_ |

## 4. Automation accounts

8. An automation account commits under its own identity. It is exempt from the commit-author rule in judgement.md, paragraph 31, when its row names the GitHub login of the person who operates it (judgement.md, paragraph 32). A row with no login is a placeholder and grants no exemption.

| Account (GitHub login) | Operator (GitHub login) | Purpose |
| --- | --- | --- |
| _Not yet registered._ | _operator role: merge-service operator, login to be named_ | Any automated merge service in the organisation (judgement.md, paragraph 33) |
| _Not yet registered._ | _operator role: maintainer who runs it, login to be named_ | Dependency-update bots |
