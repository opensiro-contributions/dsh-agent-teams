# DSH Agent Teams — source-native C-construction technical contract

**Canonical storage:** opensiro-contributions/dsh-agent-teams/.opensiro/issues/prospective-member-route-adaptation-20261207/ on opensiro/meta

**Level 1 / Human decision Issue:** [issue.md](issue.md)

**Canonical decision receipt:** [roadmap.md](roadmap.md)

**Stage:** PLAN_ONLY · **DRAFT — NOT PUBLISHED**

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** One approved installed plugin team at original HEAD 354129c229e5b0a1690112512e2526a739953d93; same boundary as accepted Index; exclude release infrastructure and external plugins.

**Target transition:** S4=— -> S4=C

**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** See [roadmap.md](roadmap.md); S1 receives effective route, S2 protects assignment boundary, S3 supplies current commitments and legal options, S3* independent review, S4 actor owns prospective choice, S5 policy not transferred.

**Function witness:** External future distinction, options, S3 exchange, effect and feedback; developer-composed autonomous evaluator is decisive within envelope.

**Counterfactual owner test:** Removing evaluator removes prospective selection, leaving static profiles/current retry/manual choice; two registered policies may lawfully choose differently with same input.

**Possible methodological negative control:** Generic hook or retry without prospective external evidence and closed outcome is not S4; mere user approval does not establish P.

**Contributor / maintainer priorities:** #349 continuity and #350 failure categorization; interest in extension unknown.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** [Config](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/index.ts#L124-L175), [fallback](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/members.ts#L850-L910), running plan edits in tools.ts and scheduler.ts locks; see receipt.

**Closest existing solution:** Static fallback on current provider failure, captain manual route update proposed by #351, or external roster reconstruction with continuity loss.

**Relevant original Issues/PRs:** [#349](https://github.com/NanmiCoder/dsh-agent-teams/issues/349), [#350](https://github.com/NanmiCoder/dsh-agent-teams/issues/350), [#351](https://github.com/NanmiCoder/dsh-agent-teams/pull/351) head f08c1e87d1f02e718366afa181e41305cafd4f93 (open/conflicting), #372, #343.

| Required link | Native evidence | Missing |
|---|---|---|
| Future distinction | static route/profile, current error | external observations and future task needs |
| S3 exchange and choice | captain plan, locks | evaluator input current commitments/legal options, return choice/denial |
| Operational return | proposed active route CAS | safe next assignment, actual request evidence |
| Feedback | durable team state | attributed outcome receipt to evaluator |

**On-top distinctness:** #351 mutation reusable, not prospective evaluation; no equivalent first-party constructor identified after examining configuration, captain tools, profiles and generic hooks.

**Source ambiguity / rights blockers:** #351 unmerged; accepted API unknown. No verified live provider health or runtime tests. Initial DORMANT/PAUSE.

## 3. Minimal complete S4 first-party C construction
**Required property:** Developer composes autonomous evaluator whose future-oriented choice actually changes subsequent authorized operation and receives observed result.

| Component | Native surface | Proposed delta / owner / effect |
|---|---|---|
| Registration/envelope | plugin apply/config, profiles | Opt-in typed evaluator registration; owner-approved provider/model/effort set; no permission/budget widening |
| Prospective snapshot | scheduler/member state | Future ready work, S3 commitments, route revision, bounded external capability/availability observations with provenance; unknown stays unknown |
| Decision | none identified | Evaluator chooses keep/change/defer; S3 returns constraints, denial and acceptance; out-of-envelope defer to owner, no forced manual choice inside envelope |
| Apply | member state, #351 CAS proposal | Recheck revision under team lock at idle unclaimed boundary; no active/parked attempt, pending mailbox, halt/staging; persist before applying; preserve descriptor/session/mailbox |
| Observe | state.ts, events.ts | Durable receipt: proposed vs applied route, denial, actual subsequent request model and settled task outcome; return to evaluator/captain; session event best effort only |

**Architectural C-sufficiency argument:** First-party function-specific registration and safe operational effect make developer composition reachable in plugin mode. Different authorized evaluator policies control future adaptation, not current retry. Actual future request and settled outcome close loop. Requires real external observations, not synthetic assertion. No grade claim until evidenced.

**Explicit non-goals:** Current retry, duplicate manual reroute, new S5, provider account changes, permissions, forced approval, in-flight reroute, cross-team orchestration.

**Implementation dependency graph:** Verify native reroute seam → evaluator/observation/envelope → S3 snapshot and decision → revision-checked durable mutation → request and outcome receipt → native tests. Failed persistence must fail closed.

## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** P0 full loop; P1 verify native interface, authority/evidence schema, safety and host compatibility.

**P2:** NONE

**Alternative path:** Native static profiles, error fallback/manual reroute; external archive/rebuild outside boundary.

**Stop:** Equivalent supported native construction, no valid prospective distinction, insufficient authority, unsafe closure or owner PAUSE/STOP.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** CONTRIBUTING.md and compatibility.json at pinned HEAD: pnpm install --frozen-lockfile; pnpm typecheck; pnpm build; pnpm verify; pnpm pack --out candidate.tgz; node scripts/harness-runtime-verify.mjs --host-version 0.2.2-rc.5 --artifact candidate.tgz --report-dir /tmp/dsh-s4-report. Check full compatible host matrix.

**Positive functional closure:** Provider capability change before future task; authorized alternate choice, actual next request uses it, settled outcome and route returned.

**Independent alternative (where applicable):** Distinct registered evaluators choose keep vs change on same input within same constraints.

**Negative authority and compatibility (where applicable):** Absent evaluator/owner, insufficient observations, stale CAS, forbidden route, active/parked attempt, halted/staged team, mailbox pending, failed write, cold restart; no unsafe change; baseline no-op preserved.

**Matched native alternative:** Same provider change and tasks; compare manual/fallback to proactive evaluator, continuity, actual outcomes, engineering and maintenance cost.

| Native test | Expected result |
|---|---|
| Future capability change | actual next request and outcome feedback |
| Keep vs change policies | independent lawful decisions |
| Stale/out-of-envelope/active/halted | reject/defer |
| Failed persistence/recovery | no unrecorded application or stale replay |
| No evaluator | unchanged baseline |

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO

**Research disposition:** NEEDS_EVIDENCE

**Primary falsifier:** Equivalent existing composition or missing authorized prospective choice/effect/feedback.

**Validation state:** NOT_RUN

**Ownership of truth:** Original code and native PR state owned by original; accepted grades by Index; case decision by fork metadata; owner control by owner.

**Cost status:** NOT_MEASURED

**Next permitted action:** Initial bootstrap only; after RESUME recheck source/native overlap, history and exact draft consent separately. No implementation now.

**Human backlink:** [issue.md](issue.md)

**case receipt:** [roadmap.md](roadmap.md)

**AI disclosure:** AI-assisted design; no runtime validation or measured result.
