# Problem statement and user persona

## Problem statement
Cloud security engineers who manage many cloud accounts cannot quickly tell which misconfigurations are most dangerous, where they are, and who should fix them. As a result, risky settings stay open longer than they should.

**In simple words:** imagine guarding 50 buildings. Each has its own alarm panel, and every alarm sounds the same. You need one screen that says which door, in which building, to close first.

A **misconfiguration** is a cloud setting that is wrong or unsafe, such as storage open to the public or an admin login without multi-factor authentication.

## User persona
**Priya, Cloud Security Engineer** (primary user). This is a proto-persona built on assumptions, to be tested in user interviews.

| Area | Detail |
| --- | --- |
| Context | Looks after 20 to 50 accounts across AWS, Azure and GCP |
| Goal | Get the riskiest issues fixed first |
| Daily routine | Opens each cloud console or tool, exports lists, merges them in a spreadsheet, messages account owners |
| Pains | No single view, thousands of alerts, unclear priority, unclear owner |
| Needs | One list, sensible ranking, quick filters, clear fix steps |
| Success for her | Knows the top issues within a minute of logging in |

**Secondary users:** Arjun, a DevOps engineer who fixes issues, and Meera, a security manager who reports progress.

**Job to be done:** When I start my day, I want to see the riskiest open issues across all accounts, so I can get the right ones fixed first.

**Scope assumption:** a scanner already detects misconfigurations. This product helps people view, filter and act on the results.
