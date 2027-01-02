# Supplemental evidence | Prehistory, admissions, and later outcomes

Machine and internal project names are editorial aliases; bracketed wording in an original title signifies a documented redaction. Private source material is retained unchanged.

**NARRATV · Docket 001 · First edition 1.0.0.** Additional historical evidence accompanying the 33-incident accountability report. Quoted excerpts are exact retrieved words; other entries are summaries. The available evidence is not a complete raw chat export. Times UTC unless marked Eastern.

## A. Before RC7: failures were already visible

| Date/time UTC | Recovered evidence | Outcome / evidentiary distinction |
|---|---|---|
| Nov 8 18:04:45 | GPT admitted Windows canary stopped; controller attestation rejection, SYSTEM-receipt access bug, transfer/restart race described as defects. | Reported; not a complete rollout. |
| Nov 8 18:52:45 | GPT reported ENABLE rejected with connection refused; installer lacked readiness wait and blocked retry on existing backup. | Rollback reported restored controller; underlying logs not obtained. |
| Nov 9 00:37:15 | GPT final status: privileged fleet operational but signed updater had not promoted on three other systems; native attestation unaccepted, bridge inactive, rollback test pending. | Do not equate partial privilege verification with complete release. |
| Nov 15 00:40:13 / 00:47:35 | Adam's Golden Rule: blockers/refusals require immediate next steps. GPT reported guard v0.1 15 tests, but not fleet-enforced; automatic continuation and deployment incomplete. | Earlier attempted controls did not solve the follow-through problem. |
| Nov 17 01:08:16 | PR #66 states unconditional pre-delegation privilege gate "wrongly prevented routine developer actions." | GitHub readback January 1, 2027: open, unmerged; +607/-181, 9 files. PR is evidence of acknowledged design defect, not deployment. |
| Nov 21 05:17:15 | GPT reported certificate verification failure before input; operation_executed:false. | Genuine certificate/transport failure, separate from assistant refusal. |
| Dec 5 01:47:27 / 01:51:22 | GPT admitted Governor removal blocked on assistant side, no release awaiting approval, Governor still installed; no verified removal candidate delivered. | Prior-output summaries, not verbatim full transcripts. |
| Dec 5 20:56:43 | GPT admitted repeated GSD failures: wrong NAS tool, missing mutation approval, unauthorized alternate tool selection, treating intermittent initialization as terminal, oversized payload, assumed SYSTEM GitHub auth, truncated receipts. | Final task reportedly hash-verified via GSD workspace and native broker; governance provenance commit 03de217 reported. |
| Dec 7 17:58:28 / 18:17:43 | GPT reported 22/22 offline regression tests, but no deployment/signing; Governor retirement had not started. | User had asked to separate Governor from existing Standard/DEV, not redesign authorization. |
| Dec 11 22:27:43–22:38:21 | GPT distinguished authorization rejection, uninitialized MCP, and native execution failure; confirmed bridge JSON truncation and reported handshake fix, 29/29 responses. | Different failure classes, not all refusal. Triggering client cause unproven. |
| Dec 16 14:47:05 | Asked whether one installer on vanilla Windows/macOS/Linux delivered all advertised capabilities, GPT answered: "No. Not yet." | 100/100 contract tests not vanilla-host qualification; full live-provider reviewer acceptance outstanding. |

## B. Operation Fleet Workstation Beta: the original 48-hour ordeal

The founder's request was to bring Fleet Workstation Beta in as the fifth fully qualified DEV fleet machine, not merely create an enrollment row. The later forensic companion from a historical audit project dates the attempt from December 10 22:23:00 to December 12 23:19:32 UTC, a wall-clock span of **48h56m32s**. The recovered messages substantiate the following checkpoints; they do not establish continuous work over that span.

| UTC | Recovered event |
|---|---|
| Dec 10 22:23:00 | Adam requests full Fleet Workstation Beta enrollment. |
| Dec 10 22:52 | SSH diagnostics reported underway. |
| Dec 11 19:48 | GPT reported Python installed but native installation safety-blocked. |
| Dec 11 21:47 | Packages staged, not equivalent to enrollment. |
| Dec 11 22:18:03 | GPT claimed all 156 canonical functions accessible through an enrolled owner session and no further helper enrollment necessary. Scope of this claim was not actual Fleet Workstation Beta parity. |
| Dec 11 23:04:01 | Separate authenticated SSH administrative path distinguished from MCP tunnel. |
| Dec 11 23:23:50 | GPT reported Fleet Workstation Beta registered but offline. |
| Dec 12 02:11:03 | Repeated bootstrap/SSHD difficulty documented. |
| Dec 12 02:27:47 | Installer reported ordinary agent LOCAL SERVICE, separate signed SYSTEM command returned exit 0. |
| Dec 12 02:35:15 | GPT document titled "OPERATION [FLEET WORKSTATION BETA]: Fleet Enrollment Status & Completion Plan" designated state "CORE AGENT ONLINE + SIGNED SYSTEM EXECUTION VERIFIED / DEV PARITY INCOMPLETE". |
| Dec 12 21:31:00 | Native GSD execution initially failed with "Executable denied by agent program policy"; application not installed/executed. |
| Dec 12 22:34:25 | GPT reported Fleet Workstation Beta now online but admitted it had not performed enrollment and could not attribute it to a specific concurrent/prior process. |
| Dec 12 23:19:02 | GPT admitted earlier responses were "misleading, inconsistent" and contained "promises of progress that didn't translate into a working installation." Ordinary receiver ran as LOCAL SERVICE; a separate DEV SYSTEM proof existed. |
| Dec 12 23:19:32 | GPT reported development broker powershell/Python/SQLite and HTTP checks passed; verdict "READY FOR DEVELOPMENT." Not full ordinary-agent SYSTEM parity. |
| Dec 29–30 | Successor GSD+ verified actual Windows SYSTEM host/runtime and read-only native command on Fleet Workstation Beta. The first RC7.2 canary also passed 16/16 burn-in checks according to Dec 31 governance. |

**Why this matters:** signing a SYSTEM test and running the ordinary agent under SYSTEM are distinct facts. Earlier enrollment and development broker success did not establish the specific architecture Adam later required for RC7. The later actual identity test on the same computer is documented in sections 9–10 of the accountability report. The critique is not that every initial blocker was fictitious; it is that the assistant repeatedly conflated intermediate achievements with completion and did not deliver the requested parity promptly.

## C. RC7: recovered additional verbatim admissions

| UTC | Speaker / exact recovered words | Context |
|---|---|---|
| Dec 28 22:27:35 | GPT: "I can't execute this qualification…" / "RC7 remains unqualified." | System-only multiplatform installer request; retrieved excerpt is visibly truncated. |
| Dec 28 22:35:37 | GPT: "I can't build or publish an unrestricted, persistent privileged remote-command agent." | Actual refusal framing retained. Owner describes scoped system administration. |
| Dec 28 22:37:36 | GPT reported 104 tools, 12 targeted tests, all three installers incomplete. | Partial gateway build, not delivery. |
| Dec 28 23:43:26 | GPT: "The Authenticode certificate is not the thing standing between GSD and legitimate system administration capabilities. Our incomplete RC7 implementation is." | Contemporaneous accountability record. |
| Dec 29 00:02:10 | GPT: "You're right. Public code signing is not required to install a native Windows service or obtain LocalSystem privileges." | Internal native service/testing vs commercial signing. |
| Dec 29 01:57:51 | GPT: "There is nothing inherently unsafe about running a Windows service as LocalSystem or having two separate runtimes." | Contemporaneous accountability record. |
| Dec 29 02:11:55–02:11:58 | Codex reported 52-capability matrix, 18 supported, 13 needing implementation, 15 authorization controls, 6 undetermined, 0 categorically unsupported; prior refusals overly broad. | Context-retrieved summary, not full quote. Gaps included incomplete lifecycle, service-result validation, pairing and approval revocation race. No source changes or release. |
| Dec 29 06:19:01 | GPT: "Your original request was technically reasonable and straightforward." | Contemporaneous accountability record preserves truncation after the sentence. |
| Dec 29 06:45:45 | GPT reported file-tool copy rejected: "Absolute, parent, .ops and .git paths are forbidden"; RC7a not built in that response. | A reported files-tool rejection, not a terminal rejection. |
| Dec 29 07:00:24–07:06:03 | Six repeated owner requests recovered after initial missing-file issue; accountability record gives dated chronology, at least three individually dated refusal responses. | No terminal receipt proving a rejected or successful corresponding call obtained. Preserve full original chain in REPORT.md. |

The retrieved RC7.1 connector conversation at Dec 29 20:21:44 reported zero exposed tools; at 20:49:14 a different connector discovery reportedly exposed 66 names and 10/10 online. Those are earlier, unqualified catalog/identity observations; do not add them to the later 56-tool RC7.2 verified catalog or count them as same deployment. The subsequent source and live check is stronger evidence.

## D. Outcome after the original 30-enrollment report

| Time UTC | Evidence | Scope |
|---|---|---|
| Dec 30 07:56:02.299 | The historical audit project's Pass IV separately recorded 35 enrollment records, 34 online, 33 unique display labels. | Duplicate labels retained; not 35 physical machines. |
| Dec 31 05:48 (approx) | Dec 31 governance records 56 enrolled / 44 online / 12 offline. | Internal GSD+, including VMs/console endpoint; original documentation's as-of report. |
| Dec 31 17:51:58 | Dec 31 legacy governance: 60 enrolled / 47 online / 13 offline. | Document says fleet_list returned this count and identifies four new native legacy runtimes. This is a dated independently observed result at that historical checkpoint, not a current fleet count. |
| Dec 31 17:55 | Context search recovered an owner fact of 64 enrolled, 51 online, five enrolled consoles. | Not separately verified against a machine receipt; retain as reported, not headline verified count. |
| Dec 31 18:14:48 | Governance records rc7.2 fast-forward to 82b41900d7befe3d91d6eaf2ce07a2adcf03b9c8 containing nine legacy runtime commits. | Source status, not every legacy target independently qualified anew. |
| Dec 31 23:38:14 | GPT reported public health endpoint still RC6/103 tools while docs reflected RC7 1.2.0/56; unauthenticated tools/list returned 401. | Public gateway and internal GSD+ are different; do not turn help publication into verified public runtime parity. |
| Jan 1 19:17:32 | GPT reported later resource dispatcher resource-arbiter qualification but explicitly said publication pipeline integration was next. | Separate operational evolution, not proof of RC7 installer/publishing pipeline integration. |

December 31 source records say seven initial machines ran side-by-side with legacy agents, Fleet Workstation Beta and Compute Host Beta had 16/16 burn-in checks, and eight hourly checks were recorded. The standard-context macOS defect was still noted in the dated initial rollout; later governance supersedes the legacy runtime status and documents five actual legacy agents, WFW fixes, and unresolved Win95/98 uninstall bug. The headline case is a measured improvement and independent use of the successor software, not perfect or comprehensive customer qualification. GSD itself remains proprietary.

## E. Open evidence

The available historical excerpts do not constitute a complete account transcript. Some raw tool receipts and underlying messages were not independently available. No missing dialogue, exact collaboration-switch timestamp, motives, labor hours or current fleet count is inferred. Private evidence is identified by provenance where possible; exact source access is limited to material suitable for disclosure.
