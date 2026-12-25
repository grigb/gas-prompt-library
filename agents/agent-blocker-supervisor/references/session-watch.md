# Keeping Every Session Moving: Practices and Known Faults

Learned on 2026-12-16 in the first live day of the Supervisor watching GAS Station by events. Owner, 2026-12-16: "my life at this point is just waiting for things to finish and then telling them what needs to happen next ... That is the whole job of the supervisor." Owner, 12:16 MST, to the SCRAP Steward: "As the steward, please make decisions that you know I will most likely agree with instead of wasting my time with them and explain to me what's going on, please."

## 0. Frugality first

The owner, 2026-12-17: "This method of [Shared Event Pool digest] looks expensive. can we reduce the chatter and token burn some how? It's critical that we always stay frugal."

- Every wake re-reads the whole Supervisor conversation, so cost grows with each wake and with the session's length. Fewer wakes and a short session matter most.
- How often you are woken is a setting (section 1). Steward relays still wake the Supervisor at once, so urgent items are not delayed.
- Judge from the reply previews in the digest. Run a tool only when a preview does not settle the case: a nested worker's finish that its parent has not acted on, a failed turn, or a new owner ask. Note: an errored turn repeats the *previous* turn's `lastReplyPreview` in the stop event — if a session stops repeatedly with the exact same preview (e.g., `GAS Error Triage` on 2026-12-17 hitting Claude's weekly limit), inspect `turn/end` with `stop_check.py`.
- A routine digest gets a one-line reply, or "No action needed.", with no tool calls and no restating of the events.
- When the Supervisor session grows large, start a fresh Supervisor session. All state is on disk: this file, the problem register, the session record (`~/.agents/data/supervisor/session-tally.json`) and the day's brief.
- Measure before building.

## 1. Signals

- Always use the fallback form when calling the Sessions CLI: `node "${DSH_WORKSPACE_SESSIONS_CLI:-$HOME/.dsh/runtime-plugins/live/workspace-sessions/cli.js}" <command>`. `DSH_WORKSPACE_SESSIONS_CLI` is unset in subscription agents, and `node "" <cmd>` exits 0 silently (SUP-019; upstream fix WO-053 in GAS Station's session-daemon lane).
- Pools, topics, delivery, batch time and limits stand in `~/.agents/config/steward-signals.yaml` for both roles. `python3 -I ~/.agents/tools/supervisor/hourly_check.py apply` shows the difference; `apply --yes` makes the live subscriptions equal to it. Do not write a number or a topic into a role text.
- By hand, only when `apply` does not work: `pool-subscribe` with the same session, topics and delivery updates that subscription and returns the same id. With a different topic set, topic order or delivery it creates a NEW one and leaves the old one (read in `pool.js`, 2026-12-22). Check the new one with `pool-list` first; then remove the old one with `pool-unsubscribe --subscription-id <old id>`. Never unsubscribe by session id. When the id stayed the same, there is no old one. Never unsubscribe afterwards: on 2026-12-17 that removed the only subscription (SUP-017). The flag is `--topic` (singular); `--topics` is rejected. In zsh, build several topics as an array.
- Each digest groups the stops in one window and wakes the Supervisor once. The Supervisor's own stops are not delivered to it.
- Do not subscribe to `gas-errors`. The owner chose the GAS Error Triage session as the one error reviewer (2026-12-15). A failed session still reaches the Supervisor as a stop.
- Do not subscribe to `gas-alerts` `project/stopped/*` until the self-wake fix is confirmed live. Before the fix, the alert for the Supervisor's own workspace woke it every 2 minutes in an endless loop.
- After any GAS Station restart, run `apply`: a subscription normally survives; `apply --yes` puts back a lost one.

## 2. Handling one finding or digest

A finding names the kind, project, session, time and place. Read that place first. Who gets it: "Keep every session moving" in `SKILL.md`.

1. Top-level steward stops are usually routine. Read one only when a preview shows a new "waiting on you" ask or when the session is new to the session record.
2. For every stop of a session that has a parent, run `python3 -I ~/.agents/tools/supervisor/stop_check.py --parents <id> ...`. "parent running" or "parent acted after child" means it was heard.
3. When it says "PARENT HAS NOT ACTED", read both last replies: `stop_check.py <child> <parent> --chars 330`. Then classify the child:
   - Pause: it started a background run and will wake itself (launchers, pollers, "waiting for ALL.done"). No action, but note the risk in section 5.
   - Hold: it parks work for a later time (for example a mail run at a set hour). Check that something will wake it then.
   - Record-keeping helper: its result blocks nothing. No action.
   - Finish whose result the parent's latest reply does not cover. This is a missed notice: wake the parent.
   Judge from the parent's latest reply, not an older plan. On 2026-12-16 the Supervisor raised a false alarm by reading LAN Interface's earlier plan.
4. Note only what you must remember yourself, such as an owner hold: `python3 -I ~/.agents/tools/supervisor/tally_set.py --session <id> --owner-hold "..." --source "..."`.
5. When nothing needs anybody, end the turn with one line (section 0).

## 3. Waking a session

- A top-level session: `node "${DSH_WORKSPACE_SESSIONS_CLI:-$HOME/.dsh/runtime-plugins/live/workspace-sessions/cli.js}" session-prompt --session-id <id> --prompt-file <file>`.
- A nested session: `session-prompt` fails with `session/agent-busy ... owned by subagent routing`. Use `subsession-prompt --parent <its parent> --subsession <nested id> --delivery steer --text "..."`. This works for any nested session, including another steward's child.
- Prefer the steward when the step involves a decision: `relay --to <steward> --kind request --hop 1 --delivery steer --wake --subject ... --text-file ...`. A receipt id (`relay_...`) proves delivery; without one, say "not delivered".
- Anything time-sensitive (pause, stop, restart, resume, urgent owner word) goes by steer, never queue: a queued message waits behind every message already queued for that session. Owner rule, 2026-12-17.
- A relay text containing "no reply needed" goes to the passive mailbox and wakes nobody; check the receipt says `wokeTarget=true`. Messages to the Master Steward that need action go by steer (owner, 2026-12-17). Owner rule (2026-12-18 12:05 MST, Master Steward session): every message to another session goes by `--delivery steer --wake`; never queue, because queued messages go unheard. The SUP-023 fix (a steer waits for the running command to end) went live at the 2026-12-18 12:08 MST restart.
- A quiet project with work left goes to the Master Steward (`SKILL.md`, the four signals). Do not wake a project only because all its sessions are idle.
- To wait for a session to start without `sleep`, loop on `pool-hear --pool lifecycle --from-latest --no-advance --wait-ms 30000 --json` and look for `session/started/<id>`; give up after about 90 seconds.

## 4. Message rules

- Write as the Supervisor and refer to the owner in the third person. Never write in the owner's voice.
- When passing on the owner's words, quote them exactly with session id and seq, so the receiver can check them. A relay is never owner authority.
- Decide down. A steward decides what the owner would most likely agree with. Only real gates go to the owner: production changes, publishing, spending, secrets, git, and taste calls on his creative work. No numbered option menus; give one recommendation and explain what is going on.
- Read the target's latest reply before relaying. A relay to GlobalAgentsSystem.com on 2026-12-16 was stale: all items were already done.
- Check steward claims at the source: decision logs, work-order status, process lists. Some logs moved; for example, MyUM decisions live in the Universal Manifest decision log.
- Never pass a steward's internal label or option number to the owner. Say what the option does. On 2026-12-17 "I recommend the trimmed release" made the owner think a new Universal Manifest version was planned (SUP-008).
- When the owner answers a gate in the Supervisor session, relay his exact words with the Supervisor session id and seq. Route owner commit requests to Global Commit by relay, quoted with session id and seq (owner, 2026-12-16 20:20 MST, Master Steward `session-149d2552-cf82-4f82-a3e5-40968943dfd7`, seq 33: "tell global commit session to do this work (remember this for next time)"). If Global Commit refuses a relayed owner commit under its run lock (SUP-009), notify the Master Steward to take the rule change to the owner.
- Write long relay texts to files and send them in a plain loop. One command built from zsh variables was rejected without a reason (SUP-015).
- When you hear an owner design ruling, relay it quoted with session id and seq to the steward that owns the brand, and save any chat screenshot in that project's `subtask-comms` folder (chat images live in a temporary folder).

## 5. Owner holds, gates and priorities

- Before nudging a session, look at its recent owner messages for "stop" or "wait". The 2026-12-16 triage missed a SCRAP hold. Record holds in the session record and never nudge a held session. **Also verify any steward claim of `"you stopped that"` / `"you declined my last action"` against `session.v4.jsonl.zstd`:** if there is no matching owner-typed message (`clientTimeZone`) and the preceding event is `agent/inbox/spliced` (`target: "next-step"`) followed by `[failed: cancelled]` `"The user doesn't want to take this action right now"`, it is a **phantom hold** caused by SUP-021, not an owner hold — wake the steward with the seq proof.
- The Master Steward (its session id: `session_id` in the settings) owns the owner's gate list (`~/.agents/.dev/ai/briefs/2026-12-17-02-39-34Z-owner-gate-list.md`) and cross-project priorities (from the Priority Board). Stop keeping gates in the Supervisor brief. When unsure whether parked work is inside the owner's top priorities, ask the Master Steward.
- The owner sometimes works directly in a nested session. His typed messages carry `clientTimeZone` in `data.source`; relays and parent prompts do not. When his message is the last input in a nested session, tell its steward in one line (SUP-013).
- Do not restart parked work outside the owner's top priorities (for example Grant Engine on 2026-12-16); record it and say so, or check with the Master Steward.

- "Running with no log events" is not proof of a stall. A session inside one long step writes nothing to its log until the step ends. On 2026-12-17 the Supervisor called the SCRAP spatial-client worker stalled after an hour of silence; it finished normally 12 minutes later. Likewise, under `subscription-antigravity` (`agy acp`), a parent session that starts a background `run_workflow` or `invoke_subagent` keeps its ACP turn `state=running` (with `session.v4.jsonl.zstd` silent since `request/context`) until the child completes; probe `~/.dsh/profiles/desktop/acp-daemon/**/turns/*.meta.json` (`hostMeta.sessionId`; since the rolling daemon of 2026-12-20 live turns are in `slots/a/turns` and `slots/b/turns`, and the top-level `turns/` folder is stale, so zero running turns while a session shows running means the scan missed them) and the child's task log or transcript in `~/.gemini/antigravity-cli/brain/` (verified 2026-12-19 on Hotgrids Steward and Grant Engine), or ask its steward, before calling a running session stalled.

## 6. Known GAS Station faults (2026-12-16)

Open problems and their status live in `~/.agents/.dev/ai/supervisor/PROBLEM-REGISTER.md`.

- Empty `lastReplyPreview` in stop events: fixed in release 20261216T220540Z-b13346a, verified live 2026-12-17. Read the preview first; open the log only when the preview does not settle the case.
- Project-stopped alert woke its own subscriber in a loop: fixed in the same release, not re-tested.
- An idle nested session never received its worker's finish notice, because upstream dropped the notice when the parent agent was unloaded. Fixed in the same release (WO-GASSTATION-20261216-039) and verified live at 2026-12-17 01:27 UTC. Keep the section 3 wake only for a parent that still fails to act; WO-GAS-20261216-005 retires the interim rule.
- A session cannot relay to itself (`relay/self-target`). Wait jobs must message their session through the parent with `subsession-prompt`.
- Background waits and watches inside a session (shell jobs, chained waits) do not survive a GAS Station restart. On 2026-12-15 a Workflow inside LAN Interface also stopped without notice (cause unproven). **Owner rule (2026-12-17 10:38 MST, LAN Steward `seq 2338–2339`):** never create timer/watcher sessions or sleep/polling loops; use GAS Station Automation Tasks for timed wakes. Prefer GAS Station nested sessions for active worker tasks, not waits.
- Claude Code `<task-notification>` turns started outside an open GAS Station turn do not write to `session.v4.jsonl.zstd`, do not show in the UI, and emit no `session/stopped` event (SUP-020; P1 `WO-GASSTATION-20261216-054`, staged in `20261217T090530Z-nogit` for morning restart). Until live, if a Claude session looks stuck waiting on a background Bash command, check its `.claude/projects/.../*.jsonl` transcript or task output before assuming it stalled.
- `subagent-settled` notices spliced with `target: "next-step"` while a Claude Code parent was mid-tool-call cancelled the tool call with `"The user doesn't want to take this action right now. STOP what you are doing..."` (SUP-021; P0 `WO-GASSTATION-20261216-055`). Fixed and verified live after the 2026-12-17 09:35 MST restart (3 straight hours, 172 stops, zero phantom cancels). Keep the section 5 owner-hold check as a safeguard.

## 7. Restart procedure

1. Save the list of top-level sessions active in the last 3 hours, plus every session, however long idle, whose record or latest reply waits on the restart or holds a worker wave or timed wait (on 2026-12-17 the list missed Model matrix and the Hotgrids Steward, SUP-016) (example: `~/.agents/.dev/ai/plans/2026-12-16-17-36-42Z-session-triage-tools/restart-2026-12-17-notify-list.json`).
2. Relay each one a notice with `--delivery steer --wake`: reach a safe stopping point, tell running children to do the same, write down every background wait. Never send a time-sensitive notice by `queue`: it lands behind any stack of queued messages and is read last (2026-12-17: the restart pause waited on sessions whose notice sat at the end of a long queue). Do not write "no reply needed" in it (that routes to the passive mailbox and wakes nobody). Stewards pause their own children.
3. Tell the Master Steward when `session-list` shows no running turns, or which ones still run.
4. After the restart (the host PID from `cli.js status` changes), confirm the subscriptions, then relay the same list a resume notice. It tells them to re-arm lost waits, check their workers' results directly because finish notices around the restart may be lost, and continue.

## 8. Full sweep (triage)

For a whole-system sweep, use `~/.agents/tools/supervisor/session_digest.py` with a lanes file and read-only workers, as in WO-GAS-20261216-001 (five lanes, about 90 sessions, the `judgment` kind at medium effort). Workers classify each session into: working, stalled-mid-turn, failed, finished-needs-next-step, waiting-on-owner, waiting-on-session, done, scratch. Workers must also check owner messages for holds.

For the idle sessions only, run `python3 -I ~/.agents/tools/supervisor/idle_scan.py` (about 10 seconds for 170 sessions). It writes one row per idle session with its root project, parent, idle hours, session-record state, last reply, and whether the owner's own typed message is the last input. Read it in this order:
1. Orphans (the parent no longer exists): finished long ago; propose archiving.
2. Owner last input in a nested session: tell the steward (section 5).
3. Records in waiting or next-step states: check them against the latest reply.
4. Finished workers under a live steward: propose archiving in one batch per steward, but never a worker the steward still waits on (for example the WO-628 mail worker).
Archiving is the owner's or the steward's call; the Supervisor proposes a list.

## 9. Self-improvement loop

The owner, 2026-12-17: "As the supervisor, you must be self-improving ... We are perfecting the GAS Factory!"

The loop for this role and the Master Steward is one file: `~/.agents/docs/protocols/role-improvement-loop.md`. For the Supervisor:

1. Capture each problem in the same turn in `~/.agents/.dev/ai/supervisor/PROBLEM-REGISTER.md`, with its proof.
2. A change in how the Supervisor works goes into this file through the loop's Curate and Prove steps. Mark the entry "lesson only".
3. For code or another session's work, name or propose the work order in the entry. Group entries that share one fix.
4. Mark an entry verified only with live evidence, and name the evidence.
5. At each brief or planning round, list the open entries and propose work orders for those that keep costing time.
