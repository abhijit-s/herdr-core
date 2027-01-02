# Fork changes

This fork of [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core) is the hc build used day to day with the herdr-app fork. It tracks upstream by merging upstream releases or `upstream/master` into `master`. This file is the inventory of what diverges from upstream.

## Changes

### Build identifier

`feat/build-tag` (fork only): a fork build says which commit it is, beside an unchanged version. `crates/herdr-core/build.rs` runs git (`crates/herdr-core/fork_build.rs`) and sets `HERDR_FORK_BUILD` to `fork.<short sha>`, with `.dirty` when tracked files differ from HEAD; without git (a tarball) it is unset. No `Cargo.toml` edit, so upstream syncs stay clean.

- Shown: `hc --version` prints `hc 0.1.20 (fork 8cc5ec1)`; `hc server status` (`server.status`) carries `"build": "fork.8cc5ec1"` next to `"version": "0.1.20"`, or `"build": null` without git. `schema/hc.openrpc.json` gains the field; `schema/released.openrpc.json` is upstream's and stays as it is.
- The version stays upstream's everywhere it is compared or sent: `hello` (apps' compatibility check, remote machines and mirrors), `server.status`'s `version`, the OpenRPC document, `hc update` (`older`, release manifests and downloads), machine installs and `distribution/macos-Info.plist`. Readers of a `--version` line cut a fork build's ` (fork …)`: `cli/update.rs`'s `version_of` (`hc update --from`) and `scripts/mac-bundle` (the bundle's `Info.plist`). `distribution/install.sh` compares only the numbers, and `install.ps1` only prints the line. `hc machine add` and `hc machine update` print the remote hc's whole `--version` line, fork part included: display only, nothing compares it.
- Rebuilds: build.rs reruns when HEAD, its reflog, its branch or `packed-refs` change (paths from `git rev-parse`, so worktrees work), and on edits under `crates/herdr-core/src`. Not on index changes: editors and `git status` rewrite the index, and each rerun recompiles the crate. So an edit elsewhere in the workspace, or a staged-only change, does not mark the build `.dirty` until something else reruns it. Worktrees need their own target dir (the default): Cargo hashes a package by its path within the workspace, so a shared `CARGO_TARGET_DIR` could keep another worktree's build.
- Tests: `fork_build::tests` (the `--version` line, a well-formed build, git in a temporary repository: no git gives none, a commit gives its sha, an edit adds `.dirty`, untracked files do not), `tests/m0.rs` (`server status` keeps the version and has a `build`).
- Files: `crates/herdr-core/{build.rs, fork_build.rs, src/fork_build.rs, src/lib.rs, src/api.rs, src/api/types.rs, src/cli.rs, src/cli/update.rs, tests/m0.rs}`, `schema/hc.openrpc.json`, `scripts/mac-bundle`

### A piped observer keeps recording at end of input

Fork fix, replacing `fix/observe-eof` (upstream PR #184) in the 2026-12-30 sync. `hc attach --observe` with a stdin that is not a terminal and reaches end of input (`< /dev/null`, a closed pipe) spins at about 100% CPU on upstream: at EOF stdin stays readable, so `read_stdin` returns None at once on every turn and the attach loop's `None => {}` asks it again. The loop now stops reading stdin at that point (`stdin_open`) and waits its usual 100 ms per turn instead, so the observer keeps receiving output without spinning. A closed window (`None if tty`) still detaches, as upstream has it, and a detach key, the terminal's end, a lost core or a signal still end the observer. One loop serves Unix and Windows, whose `read_stdin` also returns None at end of input.

- Why not end the observer, as `fix/observe-eof` did: upstream's #746 (`5102f7d`) records a terminal with `hc attach --observe b > file </dev/null &` and expects the recording to go on (`tests/m2.rs` `recording_to_a_file_does_not_close_an_attach_loop`). Ending at EOF broke that, so the fork follows upstream's meaning and fixes only the spin.
- Upstream PR #184 (branch `up/observe-eof`) still ends the observer at EOF, so it no longer matches the fork and contradicts upstream's #746. The branch and PR are left as they are.
- Tests: `tests/m2.rs` `a_piped_observer_keeps_recording_after_its_input_ends` (a `</dev/null` observer records output sent over a second after its input ended, ends when the terminal is killed, and used under 500 ms of CPU in that time; it fails on `fix/observe-eof`, which stops recording, and on upstream's loop, which used about 1.3 s). Upstream's `recording_to_a_file_does_not_close_an_attach_loop` passes.
- Files: `crates/herdr-core/src/attach.rs`, `crates/herdr-core/tests/m2.rs`

### A launch task ends when its agent exits to the shell

Upstream (`72ab4ae`, #166, in 0.1.20) resets a terminal's status when its root interactive shell is back in front (`watch_foreground` in `crates/herdr-core/src/foreground.rs`): an agent typed at a prompt, or started by Herdr's `"$@"; exec "$0" -li` wrapper, no longer leaves its last word (often `blocked`) on the terminal after a crash or Ctrl-C. That reset also drops a pending launch task (`first_task_turn`) but tells nobody, so a parent's `hc wait --children --any` kept waiting when the agent given that task exited without ending a turn.

Fork fixes on upstream's reset, all upstream candidates:

- News (`c01e095`): as when the program exits, a launch task let go without an ended turn is news, so the parent's wait returns.
- No status left: upstream resets only while a status or record remains, so an agent that cleared its status (`state=clear`) before exiting kept its launch task pending for good. The reset also runs when a launch task is pending on a terminal that has reported. A program that never reports, a plain shell given a task, keeps its task until it ends, as upstream does: the shell is in front between its commands, and would let the task go at once.
- Crash replay: adopting a holder after a crash replays its tail's OSC 7501 reports, which still hold an ended job's last word. With the shell in front, the next poll reset it again and counted a second turn for one job, with `status` and `turn` events in between. When the saved record has its root shell in front (`foreground::at_root_shell`, the same test as the reset), the saved foreground can be stale: a job may have started and reported after the last save (a sub-record or a repeated word waits up to 2 s for it, and the core may stay down longer). So adopt keeps that tail in memory (`State.crash_tails`, not saved) and the first foreground poll that gets an answer from the holder decides: the shell still in front drops it (its job ended and was reset); a job in front replays it as any crash tail (`Core::replay_crash_tail`, the same turn and event rules). A holder that can't say (no link yet, a busy holder past the 1 s query timeout right after an adopt, a relink in progress, or `about` failing) leaves the tail for the next poll; after 3 s without an answer (`CRASH_TAIL_WAIT`) it is replayed anyway. A newer report drops a waiting tail, and so does the terminal's end. Until that poll (`HC_FOREGROUND_MS`, 500 ms by default) the record shows what was saved. A dropped tail's side facts (`reported`, sub-records) go too: `reported` is already saved from before the crash, and the reset clears sub-records anyway.
- Crash-replay limits, accepted: if a different job is in front at that first poll (`less`, `make`, or an agent that hasn't reported yet), the ended job's tail is replayed onto it, so it can show the old job's last word and count a turn when it exits. A job that starts, reports and ends entirely while the core is down is not counted.
- Behaviour change accepted with upstream's rule (the fork's own reporter tracking is dropped, see the 0.1.20 sync): an agent inside a nested shell in a tab (`bash`, `nix develop`, `poetry shell`) keeps its last status after it exits, until that shell exits; a job stopped with Ctrl-Z at a plain prompt has its status cleared, as does a status the shell itself reported.
- Tests: `tests/m7.rs` `a_launch_task_ends_when_the_agent_given_it_exits_to_its_shell` (Herdr's wrapper shape: the agent, then `exec sh -i`; with its status left, and cleared before it exits, which fails without the no-status fix); `tests/m5.rs` `a_job_that_exits_to_its_shell_takes_its_status_with_it` (the `status` and `turn` events of the reset), `a_jobs_status_survives_a_core_restart_or_crash_and_still_ends_with_it` (a restart or crash keeps a running job's status, and after its reset a restart or crash leaves it reset), `a_crash_replay_does_not_bring_back_a_job_that_ended_at_its_shell` (it waits for the reset on disk, then: no status right after adoption and no second turn; without the crash-replay fix it reads `working` after adoption), `a_job_started_after_the_shell_was_saved_adopts_with_its_status` (polls 5 s apart: a job reports a sub-record that isn't saved yet, the core dies, and the new core's first poll brings it back; dropping waiting tails fails it). On Linux both check the new core's `HC_FOREGROUND_MS` in `/proc/<pid>/environ`. A macOS core started through launchd gets its environment over a socket, which `ps` doesn't show, so there the 5 s test's timing is the check: no replay 1.5 s after adoption, then the replay. A possible CI flake in that test: it relies on the old core's next poll being 2–3 s away when `crash()` runs (the shell was saved about 2 s after a poll). A loaded runner that delays the job's report by that much lets a poll see the job and save it, and the "saved with the shell in front" assertion fails. The holder-can't-say wait has no test: making the foreground query fail on cue needs a fault hook in the holder.
- Files: `crates/herdr-core/src/{foreground.rs, runtime.rs, runtime/holders.rs, viewers.rs}`, `crates/herdr-core/tests/{m5.rs, m7.rs}`

### An adoption announces the status it changed

`15f9f14` (fork fix, upstreamed as herdrdev/herdr-core #183, `63de05a`, in 0.1.21; the code and tests are upstream's). The fork's only addition is that the deferred crash-tail replay above goes through the same `Core::replay_crash_tail`, so it announces too. Adopting a holder without a handover (a core start after a crash, or the relink after reading a holder fails) replayed the tail's OSC 7501 reports into the record but never told subscribers, so `hc get` said one word while event streams kept the old one until they resubscribed. The relink case happens inside a live core with subscribers attached. The core compares the status facts before and after the replay and emits one `status` event with the final facts when they differ, none when the tail only repeats what subscribers already heard. Turn counting and `status_ms` are unchanged.

- Tests: `runtime::tests::adopting_a_holder_announces_a_status_its_tail_changed`, `adopting_a_holder_whose_tail_repeats_the_status_announces_nothing`.
- Files: `crates/herdr-core/src/runtime/holders.rs`, `crates/herdr-core/src/runtime/tests.rs`

### The holder gathers a burst of small reads into one frame

`perf/pump-coalesce` (fork change, upstream PR herdrdev/herdr-core #246, branch `perf/holder-gather`, for #201; the fork carries that branch's `holder.rs` and platform code as they are): holder CPU followed the program's write count, not bytes. `yes` writes 2 bytes at a time, and the holder paid a poll, a read of a few bytes, a hand-off to its writer thread and a `sendto` for each, about 2.3 µs; the core and every viewer then paid a frame each. `Gather::read` (`crates/herdr-core/src/holder.rs`): a read under 512 bytes (`SMALL_READ`) that comes within 1 ms (`BURST_GAP`) of the last such read sleeps (`GATHER_WAIT`, 200 µs), then takes what arrived without waiting (`PtyOutput::read_now`) up to one turn of upstream's output queue (`TURN`, 8 KiB, `holder/output.rs`, #577), as one frame. The gather sits in front of that queue: `pump` reads through `Gather` into a `TURN`-sized buffer and hands the frame to `OutputQueue::push_output`, so fair scheduling across terminals and backpressure stay upstream's. The first read after a quiet spell or after a big read (a keystroke echo, the prompt after a `cat`) goes at once. The wait halves, down to 16 µs (`GATHER_WAIT_MIN`), while 512 bytes or more arrive during it, since a writer that fast would fill macOS's 1 KiB PTY queue and stall, and doubles back otherwise. An end or error found while gathering is left for the next read, after the gathered bytes went out. Unix only (`GATHERS`): Windows' ConPTY batches its output already, and the wait there is unmeasured. Measured on macOS only.

- Cost: a write within 1 ms of a small one waits one sleep (macOS: 200 µs asked, about 270 µs taken; see the PR for latency percentiles).
- Tests: `holder::tests` (a lone write and a small write after a big read take nothing after them; a burst arrives in far fewer frames with the same bytes in order; the cap; the wait shrinking and growing back; an end or error after gathered bytes), `tests/m1.rs` `a_burst_of_tiny_writes_arrives_gathered_and_whole` (20000 five-byte writes: every byte in order before the exit, under a tenth as many frames), `releasing_a_terminal_mid_burst_stops_it_cleanly`.
- Files: `crates/herdr-core/src/{holder.rs, platform/mod.rs, platform/unix.rs, platform/windows_pty.rs}`, `crates/herdr-core/tests/m1.rs`

### An autostarted core takes the service manager's environment (superseded)

`fix/autostart-service-env` (fork PR #7) is superseded by upstream `c0a21b9` (fix: isolate core autostart environment), taken in the 2026-11-28 sync of `04b6df6..c0a21b9`. The fork runs upstream's rule: on Linux and macOS a core that starts on its own takes a non-interactive login shell's exports (`platform/unix_login.rs`), with the service manager's settings (launchd, the systemd user manager) under them and the caller's PATH directories the login lacks appended; on Windows, the user and system environment. `hc server start` and `hc server restart --fresh` hand over the caller's environment.

- Dropped: `platform::starter_setting`, `macos_launchd.rs` `Inherited::settings`, `systemd.rs` `starter_env` and `command_var_reaches_core`, `windows_env.rs` `service_base`, `cli/server.rs` `start` and `handed_over`, the fork's wording in `README.md`, `crates/herdr-core/src/SKILL.md` and `docs/commands.md`, and their tests (`tests/environment.rs`'s four, `macos_launchd::tests::an_autostart_hands_over_only_hc_settings_and_an_older_core_takes_the_whole_environment`, `systemd::tests::{a_core_takes_the_managers_environment_but_a_holder_takes_its_cores, a_core_takes_only_what_an_ssh_logins_profile_changed}`, `cli::tests::a_start_hands_over_the_shell_without_the_login_capture_mark`).
- Also dropped: the explicit `hc server start` calls the fork added to tests for its rule (`tests/keep.rs` two, `tests/m1.rs` two, `tests/distribution.rs`, `tests/reconnect.rs`, `tests/settings.rs`); those tests pass with an autostarted core under upstream's rule. Where upstream's tests start the core explicitly (`tests/resume.rs`, `tests/keep.rs`, `tests/environment.rs`, `tests/update.rs`, `tests/macos.rs`), upstream's calls stand.

### The title stack

`fix/title-stack` (fork fix, upstream candidate): a program that saves the title, sets its own and restores it on exit left its own title behind. libghostty-vt parses XTWINOPS 22 and 23 but keeps no stack (`stream_terminal.zig`: "no terminal-modifying effect"), and Ghostty's own app layer (`termio/stream_handler.zig`) ignores them too. So the terminal's `title`, its `title` event and a viewer's screen all kept the program's title.

- Who sends it: Neovim 0.12 under `xterm-256color` (the `TERM` the core sets) sends `CSI ?1049h CSI 22;0;0t` as it enters the alternate screen and, with `title` set, `CSI 22;0t` and `OSC 0;<file> - Nvim`; at exit `CSI 23;0t`, then `CSI ?1049l CSI 23;0;0t` (with `titleold` set, an `OSC 0;<titleold>` before the first restore). Claude Code's prompt editor runs it so. Recent ncurses' `xterm-256color`, as Linux distributions ship it, puts the same 22/23 pair into smcup and rmcup (not checked on a Linux machine here), so there every full-screen program (`less`, `htop`, `man`) saves and restores the title too, and each such exit now sends a `title` event even when the title doesn't change, as any OSC title does. macOS's own terminfo has a plain smcup.
- The stack: `ghostty_vt::Terminal` keeps it beside the screen (`push_title`, `pop_title`), following xterm. `which` 0 or 2 saves and restores the window title; 1 saves only the icon title, which takes a slot but restores no window title (a terminal here has no icon title); other values take an empty slot, as in xterm. A missing parameter is 0. Index 0 pushes or pops; index n replaces or reads the nth entry from the bottom without popping. It holds 10 entries, and a push past them drops the oldest. A pop on an empty stack does nothing. A program killed inside a full-screen program leaves its entry, which the next unmatched restore takes, as in xterm.
- Differences from xterm, only reachable by misusing the stack: a window restore from an icon-only entry restores nothing (xterm looks further down for a window title), an index past the entries does nothing, and after a push past 10 entries an index counts from the oldest kept one (xterm counts ring slots). A title never set saves as empty, where xterm saves its window name.
- No vendor patch: the relay (`relay.rs`), which already holds each escape sequence until it can judge it, recognises `CSI 22/23 ; which ; index t` (`title_stack`) once the screen has taken it. The app's own screen keeps no stack either, so the title has to travel in the output regardless.
- A restore reaches every client as an OSC title change does: after the program's `CSI 23 t` the relay passes `OSC 2;<title> ST` to the screen and to viewers. The screen's title hook then sets the terminal's `title` and emits its `title` event (`viewers.rs` `output`), and a viewer's own screen (the app's tab, `hc attach` in another terminal) takes the title whether or not it keeps a stack. A viewer with a stack of its own, attached before the save, restores the same title first; one attached later restores whatever it had, and the OSC 2 then corrects it. Viewers still get the program's 22 and 23 unchanged.
- Restarts: a planned restart (handover) saves each stack in the registry (`Registry.titles`) beside the screen snapshot it belongs to, and the new core sets it on that screen before replaying the tail; a terminal whose holder hasn't come back since an earlier handover keeps its saved stack. A title with a control character (C0, DEL or C1) in a saved stack restores nothing after the restart, so an edited registry can't send escapes to viewers. A terminal whose screen wasn't saved gets none. A crash or a relink rebuilds the screen from the holder's tail, and the stack from what that tail pushes: a push older than the tail is lost, so its restore does nothing and the title stays as the program left it.
- Not seen by the relay: a `CSI 22/23 t` with a control character inside it, or right after an OSC that ESC cut short (the relay holds that OSC whole); one inside the bytes `feed_to_ground` hands the screen directly, which finish an oversized string a recovering viewer missed; and one a handover cut in half (its start goes to the screen with the snapshot, and the new core's relay sees only the rest). The screen acts on each, so only the restore is missed.
- Also kept as before: a viewer that fell behind is repainted with a title only when the title isn't empty (`paint`), so an empty title restored during that backlog leaves its screen's old one. The terminal's `title` and event are right.
- Upstream's three questions: does the app act on it? No: the core keeps terminal state, and the app shows the title the core reports and the one its own screen parses. Can only the app see it? No: the core sees the program's output. Can a mod not do it? Yes: no mod can know the title a program saved. Verdict A (as is).
- Tests: `ghostty_vt` `the_title_stack_pops_in_order_and_an_empty_pop_restores_nothing`, `an_icon_title_entry_takes_a_slot_but_restores_no_window_title`, `the_title_stack_keeps_the_newest_ten`, `an_index_reads_or_replaces_a_saved_title_in_place`, `a_restored_title_stack_keeps_the_newest_ten_and_no_control_characters`; `relay::tests::a_restored_title_reaches_the_screen_and_viewers_as_an_osc_title` (Neovim's whole trace, at once and byte by byte, and restoring an empty title), `a_restore_with_nothing_saved_or_no_window_title_changes_nothing`, `title_stack_sequences_follow_xterms_parameters`; `runtime::tests::a_restored_title_is_announced_like_any_title_change`; `tests/m1.rs` `a_title_a_program_saved_comes_back_when_it_restores_it_even_after_a_restart` (fails if the new core doesn't set the saved stack).
- Files: `crates/ghostty-vt/src/{lib.rs, tests.rs}`, `crates/herdr-core/src/{relay.rs, runtime.rs, runtime/holders.rs, runtime/tests.rs, terminals.rs}`, `crates/herdr-core/tests/m1.rs`

### A read can give the screen first

`feat/two-answer-read` (fork change, upstream candidate): a history read of an idle full-screen app (`terminal.read` with `lines` > 0 on the alternate screen) scrolls it with the mouse wheel and stitches the pages (`Core::stitch`), 2.5 to 5.4 s on a first read here, holding the terminal's input meanwhile. A caller that wants something on screen at once had to read twice (`--lines 0`, then `--lines N`). `screen_first: true` (`hc read --screen-first`) answers at once instead.

- RPC: `terminal.read` takes `screen_first` (default false, so existing callers are unchanged). For an app that would be stitched, with no stitched read in memory that covers it: the screen (`how: "screen"`, `complete: false`) with `pending: true`, and the stitch starts in the background (`Core::stitch_soon`, `crates/herdr-core/src/stitch.rs`). A read once it is done (with or without `screen_first`) answers from memory; a read without `screen_first` while it runs queues behind it on the input queue and then answers from memory too. `pending` is only sent when true. Plain terminals, busy apps (`working`, `blocked`, `error`), apps without the wheel and cached reads give the same single answer as without the flag. A stitched answer from memory (`Soon::Ready`) carries the same `why` as `stitch` (`gap`, `unaligned`).
- One background stitch per terminal: `stitch_soon` marks the terminal (`State::stitch_soon`) under the state lock before spawning, and a drop guard clears it on every exit. It is a set of its own, not `stitching`, which pauses viewers and so is set only while the wheel turns, not while the stitch waits behind input. A blocking read that comes meanwhile waits behind it on the input queue and answers from memory (the existing re-check). The stitch itself, its input hold, scroll-back and cache are unchanged.
- No background rescroll for 30 s (`SOON_EVERY`) after one ends: while its cache holds, reads answer from it; once it is gone (a key cut the stitch short, the pages didn't line up, or the app printed, as a clock or spinner keeps doing) `screen_first` answers with the screen, not pending. A plain time window rather than one keyed on `output_seq`, since a redrawing idle screen moves `output_seq` all the time. Cost: new output within those 30 s isn't stitched by `screen_first`; a read without it still is. The default read is unchanged.
- The background stitch covers the lines asked for, not more: scrolling further would hold the terminal's input longer for every peek.
- CLI: `hc read t --lines N --screen-first` prints the screen with `[hc] its screen; reading its history...`, then asks again with `screen_first` every 100 ms until nothing is pending, and prints that: the stitched read, or the screen marked incomplete when the background stitch left none (so the CLI never scrolls twice). `--json`: one object per line, the first with `pending: true`. One answer when nothing is pending.
- Why a flag and not a streaming read: it fits the plain request/response every client already speaks (no channel, framed mode or credit), the warm cache is useful on its own (a client can prefetch), and the second answer is an ordinary read. A client wanting a push instead can wait on the read it makes next.
- Tests: `tests/stitch_screen_first.rs` (`the_screen_comes_at_once_and_the_history_from_memory_after`, `many_screen_first_reads_scroll_only_once`, `the_cli_prints_the_screen_then_the_whole_read`, `plain_and_busy_terminals_give_one_answer`, `an_idle_screen_that_keeps_redrawing_is_scrolled_once`, `a_background_stitch_a_key_cut_short_is_not_tried_again_at_once`), `runtime::tests::screen_first_reads_start_one_background_stitch_per_terminal` (counts tasks with the input queue held; 5 without the guard).
- Files: `crates/herdr-core/src/{stitch.rs, runtime.rs, runtime/tests.rs, api.rs, api/types.rs, api/run.rs, cli.rs}`, `crates/herdr-core/tests/stitch_screen_first.rs`, `docs/commands.md`, `schema/hc.openrpc.json`

### A named local signing identity

`fix/stable-local-signing` (fork only): macOS keys an ad-hoc signed build's privacy grants (Calendars, Reminders, files) to its content hash, so every local rebuild asked for them again and left a new entry in System Settings. With `HC_SIGN_IDENTITY` set to a certificate in the login keychain, `scripts/mac-sign` signs local builds with it instead of `-`, and macOS keeps the grants across rebuilds. Unset, local builds stay ad-hoc. Release signing (`APPLE_CERTIFICATE_P12`) is unchanged.

- Verification: `platform::macos_bundle::verify` accepts a local build with no team identifier (ad-hoc or self-signed) when its identifier is `dev.herdr.core`; a signature from another team is still refused.
- Setup: a self-signed code-signing certificate named `herdr-dev` in the login keychain, and `export HC_SIGN_IDENTITY=herdr-dev` (dotfiles `zsh/env-osx.zsh`).
- Tests: `tests/macos_distribution.rs` `mac_sign_uses_a_named_local_identity_when_given`; the other tests clear `HC_SIGN_IDENTITY` so a developer's setting cannot change them.
- Files: `scripts/mac-sign`, `crates/herdr-core/src/platform/macos_bundle.rs`, `crates/herdr-core/tests/macos_distribution.rs`

### Test waits

`fix/tests-launchd-env` and `fix/ssh-agent-test-env` (fork PRs #10 and #12) are upstream as herdrdev/herdr-core #251 (`e524219`) and #253 (`0802e7c`), in 0.1.21: `tests/foreground.rs`'s exec'd-agent tests wait for the agent's first report before checking its status, and `platform::environment_tests::a_restart_refreshes_only_a_dead_saved_ssh_agent_socket` waits until the dead socket refuses connections. Fork only: tests run the runner's own `python3` by its full path (`tests/common/mod.rs` `python3()`).

### macOS login-session test builds with the IPC listener (adopted upstream)

Upstream took both fixes, the test as `3ecbc6a` and the CI step as `8d61ce7`, in the 2026-12-11 sync: the fork's `31abf63` and `e661f21` retire, and both files equal upstream's. What they fixed: `31abf63`: upstream's `platform::Listener` (`crates/herdr-core/src/platform/unix_ipc.rs:103`) wraps a Unix socket or a loopback TCP listener and offers only `incoming()`, so upstream's `macos_session::tests::the_last_repair_is_observed_after_interrupted_handshakes`, which calls `accept()`, does not compile on macOS (`cargo test` and clippy `--all-targets` there fail at `listener.accept()`). Its three accepts take the next incoming stream instead (`listener.incoming().next().unwrap().unwrap()`); the stream is the platform `Stream`, whose `set_read_timeout` and `Read` the test already uses. Upstream's macOS CI job (`.github/workflows/ci.yml`, clippy `--all-targets` on `aarch64-apple-darwin`) fails on it too.

- Also `e661f21`: the macOS CI test step names `--test network` where upstream's names `--test home`, which has no target (`tests/home/` is gone).
- Files: `crates/herdr-core/src/platform/macos_session.rs`, `.github/workflows/ci.yml`

## Not carried

### Blocking PTY reads with a signal wake (upstream #202)

The fork runs upstream's `PtyIo` (`de6cc39`, 0.1.19): the holder's master is non-blocking, and each read and write polls the master and the `Pty`'s stop socket first. Apart from the gathered reads above (`Gather`, `PtyOutput::read_now`, `pump` reading through them), `crates/herdr-core/src/platform/unix.rs` and `crates/herdr-core/src/holder.rs` are upstream's; at each sync, `git diff upstream/master -- crates/herdr-core/src/platform/unix.rs crates/herdr-core/src/holder.rs` shows only those.

- What #202 was: `up/ptyio-blocking-wake` (`12a1cb1` to `2fe4214`) made the master blocking again, so a read was one syscall per chunk, and ended a release's IO with `SIGURG` sent to each thread inside a read or write. The fork merged it (`edc6263`) with a follow-up (`ba309fa`, `76dc61b`: each IO thread unblocks `SIGURG` before its first call). Both are reverted (`2d270ab`, `c7e4153`).
- Why not: upstream declined #202 (closed 2026-11-11): on its Linux runs the CPU difference was within noise, about 1% either way on most workloads, not worth trading the simple poll-based stop for a signal-based one. Its review also found a leak the fork's follow-up fixed: with `SIGURG` blocked in the IO threads, a release timed out and the program could still read input. On macOS, 7 interleaved passes per side, each with a fresh isolated core, over the five workloads of upstream #201, poll against blocking: holder syscalls +16–20% (+49% for a no-viewer 15 MB `cat`), instructions +12–14% (+30%), holder CPU +4–6% (+20% for the `cat`: 197 ms against 163 ms). Poll's CPU was higher in 32 of 35 pass pairs, and its syscalls and instructions in all 35, so the cost is consistent but small; each workload's CPU min–max ranges overlap. The machine ran at a 1-minute load of about 7 with other builds and benchmarks alongside, which widens every range. Carrying a signal-based wake, its thread bookkeeping and the signal-mask rule for that is not worth diverging from upstream on the holder's IO path.
- Correctness: going back to poll gives up no behaviour. A release still ends the reader and writer of a terminal a detached program holds, through the stop socket (upstream's `tests/ghosts.rs` `closing_detached_terminals_releases_the_holders_pty_masters`, Linux only), and poll never opens the slave, so a terminal its program made exclusive (`TIOCEXCL`) is no special case. The stray-`SIGURG` `EINTR` rule and the drop outside the holder lock go with #202.

## Upstream syncs

**Branch bases.** Fork feature branches start from fork master, and fork master tracks `upstream/master` through these syncs. A branch for an upstream PR starts from `upstream/master` and holds only that change, since a PR offers every commit upstream lacks. Each sync also checks every open upstream PR branch against `upstream/master`: one that conflicts gets `upstream/master` merged in, its build and tests rerun, and is pushed; one that still merges cleanly is left alone, so the PR gets no noise commits.

### 2027-01-02: `f53993c..5276397` (`upstream/master`)

Merged 2 upstream commits into the fork's `3781d72` (merge `39c2ad3`). No conflicts.

- `1a7b837` client-only network joins, `5276397` departing admins removed from the herd (`network/rpc/leave.rs`, `hc network leave --local-only`). Taken as written. herdr-app's 2027-01-02 sync ports the matching Settings change, whose "Remove from this computer anyway" runs `--local-only`: install this core with or before that app build.
- Auto-merged, checked: `api.rs`, `api/types.rs`, `schema/hc.openrpc.json`.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): #265 (`up/title-stack`), #246 (`perf/holder-gather`) and #184 (`up/observe-eof`) merge cleanly and are left alone.

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` (Rust 1.95.0) | pass |
| `cargo test --locked --no-fail-fast` | 822 passed, 1 failed, 4 ignored (52 result lines) |
| the failures alone | `distribution` `a_machine_of_another_cpu_gets_the_released_build_for_it` passed; an earlier run's `stream::tests::loopback_prefers_v4_then_retries_only_when_unavailable` passed |

### 2026-12-30: `d8bfa75..d9b3e0d` (`upstream/master`)

Merged 7 upstream commits into the fork's `e4679ee` (merge `20e4862`). No textual conflicts. One fork patch changed to follow upstream's meaning.

- `5102f7d` (#746) refuses an attach that would loop through other terminals, and records a terminal with a piped observer (`hc attach --observe b > file </dev/null &`) that must keep recording. That contradicted the fork's `fix/observe-eof`, which ended a piped observer at end of input (`recording_to_a_file_does_not_close_an_attach_loop` failed every run). The owner chose upstream's meaning: the observer keeps recording, and the fork fixes only the spin (see A piped observer keeps recording at end of input). The fork's `a_piped_observer_ends_when_its_input_does` is replaced by `a_piped_observer_keeps_recording_after_its_input_ends`.
- `d9b3e0d` stable machine route ids and exact selectors, `9649427` (#684) a rename fallback on NFS, `60d98ae` the relogin warning, `0067371` (#631) the remote address in removal hints, `83dd504` (#382) `windows32` from `uname`, `59d586a` (#691) SSH logins whose shell startup exits non-zero. Taken as written.
- Auto-merged, checked: `api.rs`, `attach.rs`, `platform/unix.rs`, `runtime/tests.rs`, `viewers.rs`, `tests/common/mod.rs` (the fork's `python3()` kept), `tests/m2.rs`, `tests/remote.rs`, `schema/hc.openrpc.json`. `git diff upstream/master` on `holder.rs` and `platform/unix.rs` shows only the gather patch.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): #265 (`up/title-stack`), #246 (`perf/holder-gather`) and #184 (`up/observe-eof`) merge cleanly and are left alone. #184 no longer matches the fork (above).
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 805 passed, 2 failed, 4 ignored (49 result lines) |
| the two failures alone | `network::store::tests::lock_contention_blocks_second_holder_until_drop` passed, `distribution` `a_machine_of_another_cpu_gets_the_released_build_for_it` passed |

- Both failures are known flakes under the full suite's load. A run before the attach change also failed `stream::tests::loopback_prefers_v4_then_retries_only_when_unavailable` and `remote` `a_reverse_send_waits_for_a_draft_but_bounds_a_stuck_peer`; both passed alone.
- Not run: master's suite (the flakes above are the known ones), Linux and Windows suites.

### 2026-12-28: `b7a5ad1..d8bfa75` (`upstream/master`)

Merged 2 upstream commits into the fork's `c1675c7` (fork PR #41, merge `15b8aae`). No conflicts. Recorded from git history after the fact.

- `342a780` keeps the remote environment when a connection starts the core (`platform/unix_login.rs`, `platform/mod.rs`, `machines.rs`, `tests/login_environment.rs`). `d8bfa75` bounds unfinished kitty image uploads by the image storage limit (`ghostty-vt/kitty-upload.patch`, applied in `ghostty-vt/build.rs`). Both taken as written.

### 2026-12-23: `8789776..b7a5ad1` (`upstream/master`)

Merged 3 upstream commits into the fork's `2edd8cc` (fork PR #40, merge `00cfd61`). No conflicts. Recorded from git history after the fact.

- `fae26f2` negotiates size control so mode 2048 resizes reach programs (`attach.rs`, beside the fork's end-of-input handling at the time). `cd34039` finishes interrupted stitch probes without waiting a quiet second (`stitch.rs`, beside the fork's screen-first reads). `b7a5ad1` defaults inbound-restricted network invites to member. All taken as written.

### 2026-12-20: `6ce331d..8789776` (`upstream/master`)

Merged 1 upstream commit into the fork's `878fb62`. No conflicts, no fork fix needed.

- `8789776` keeps Codex's pasted messages whole on Windows. Under ConPTY (`platform::CONPTY`), the relay answers a program's query for win32 input mode (DEC mode 9001, which Ghostty doesn't track) from the mode it follows, through `Terminal::replace_response` (`ghostty-vt/src/lib.rs`), which swaps a reply only when it matches what the parser just emitted. Elsewhere the reply stays "unknown". The relay's `win32_input` is plain state, no longer a one-shot change, and a replay after a handover starts from the terminal's recorded mode. Taken as written.
- Auto-merged, checked: `ghostty-vt/src/lib.rs` (beside the fork's title-stack methods), `platform/mod.rs`, `relay.rs`, `runtime/holders.rs`, `viewers.rs`.
- Open upstream PR branches (#184, #246, #265) all still merge cleanly into `upstream/master`, so they are left alone.

### 2026-12-18: `fd5e917..6ce331d` (`upstream/master`)

Merged 8 upstream commits into the fork's `bf96853`. Three conflicts, all where upstream's `74d904e` changed a busy check next to fork code.

- `74d904e` counts a terminal as blocked when a child record is blocked, even with no root status, by reading the word through `crate::status::state`. `f16ec01`, `2df14d7`, `a5c3037`, `0a7e36a`, `2e93bc1` and `6ce331d` are `herdr network` work: hosted relay tickets renew in place, relays park on a cloud not-live-member, commands stream and loopback ports forward, remote parents and waits stay tied to their peer across renames, and client-only members join without a core identity. `a66d95c` moves to iroh 1.7 and requires relay protocol v3, so mobile clients and any self-hosted relay must speak v3. All taken as written.
- `crates/herdr-core/src/stitch.rs`: the fork's free `ready(st, id, lines)` keeps its place, and its busy check takes upstream's `crate::status::state(t)` form; upstream's inline closure goes.
- `crates/herdr-core/src/api.rs` (`terminal_read`): upstream's `crate::status::state` chain with the fork's `pending` field on `ReadResult`.
- `crates/herdr-core/tests/m5.rs`: the fork's shell-job tests, then upstream's `a_startup_blocked_child_record_ends_wait_and_blocks_send`.
- The fork's other direct `t.status` reads were checked: the rest are upstream's own (`viewers.rs`, `input.rs`, `api/waiting.rs`, `status.rs`), unchanged.

### 2026-12-12: `aa37143..fd5e917` (`upstream/master`)

Merged 3 upstream commits into the fork's `95a3ca3`. Two conflicts, both additions beside fork code. No fork fix needed.

- `1bd90b3` (#386) falls back to the terminal's OSC 7 report for its working directory when Linux denies reading the process's cwd: `Terminal::reported_pwd` (`ghostty-vt/src/lib.rs`), `reported_directory` and the `about(pid, reported_cwd)` callback (`foreground.rs`). `bbfde5c` (#534) scopes holder discovery on Windows; `fd5e917` slices network ticket-refresh sleeps so they survive a host suspend. All taken as written.
- `crates/ghostty-vt/src/lib.rs`: the fork's title-stack methods (`push_title`, `pop_title`, `title_stack`, `set_title_stack`), then upstream's `reported_pwd`.
- `crates/herdr-core/src/foreground.rs`: the fork's `at_root_shell` and `CRASH_TAIL_WAIT`, then upstream's `reported_directory`. The foreground loop auto-merged: upstream's `about(pid, || …reported_pwd…)` call, then the fork's crash-tail check on the result.
- Auto-merged, checked: `platform/mod.rs`, `platform/unix.rs`, `runtime/holders.rs`, `runtime/tests.rs`, `schema/hc.openrpc.json`.
- Consumer impact: none for herdr-app; no RPC (remote procedure call) or CLI (command-line interface) shape changes.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `up/title-stack` (#265) conflicts in `ghostty-vt/src/lib.rs` (the same spot as above) and gets `upstream/master` merged in; `perf/holder-gather` (#246) and `up/observe-eof` (#184) merge cleanly and are left alone.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | master `95a3ca3` | branch |
| --- | --- | --- |
| `cargo fmt --all --check` | | pass |
| clippy `--all-targets --locked -D warnings` | | pass |
| `cargo test --locked --no-fail-fast` | 757 passed, 1 failed, 4 ignored (49 result lines, the 2026-12-11b sync's branch run) | 759 passed, 0 failed, 4 ignored (49 result lines) |

- `network::store::tests::lock_contention_blocks_second_holder_until_drop`, the known flake, passed in this full run. The one more test is upstream's.
- No performance run: the changes are a cwd fallback on Linux, Windows discovery and network sleeps, none on the holder, output or idle paths.
- Not run: Windows clippy, `cargo deny` (not installed), Linux and Windows suites. Not installed with this merge: the core install restarts the running core, which waits for the owner.

### 2026-12-11b: `a1a839e..aa37143` (`upstream/master`)

Merged 1 upstream commit into the fork's `e405758`. No conflicts. No fork fix needed.

- `aa37143` records a network peer's shadowed core id when its SSH machine was added first, so the herd hides the duplicate row (`network/links.rs`, `tests/network/app_plumbing.rs`), taken as written. The fork changes nothing in `network/` or `remote`. Its lock order (view, then core, with the core lock dropped before `reconcile`) matches the code around it, and the new reconcile runs only on the first change.
- Consumer impact: herdr-app's `97a21d50` (its 2026-12-11b sync) stops removing the SSH machine after adding it to the herd and relies on this fix to hide the duplicate. Install this core with or before that app build.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | master `e405758` | branch |
| --- | --- | --- |
| `cargo fmt --all --check` | | pass |
| clippy `--all-targets --locked -D warnings` | | pass |
| `cargo test --locked --no-fail-fast` | 757 passed, 1 failed, 4 ignored (49 result lines, the 2026-12-11 sync's branch run) | 757 passed, 1 failed, 4 ignored (49 result lines) |

- The failure on both: upstream's `network::store::tests::lock_contention_blocks_second_holder_until_drop`, which passes alone here too.
- No performance run: the change is in network link bookkeeping, not on the holder, output or idle paths.
- Not run: Windows clippy, `cargo deny` (not installed), Linux and Windows suites. Not installed with this merge: the core install restarts the running core, which waits for the owner.

### 2026-12-11: `35ece25..a1a839e` (`upstream/master`)

Merged 12 upstream commits into the fork's `265d9b6`. Two conflicts. No fork fix needed; two fork fixes retire.

- `8519dde` (#577) schedules holder output fairly across terminals: a per-terminal `OutputQueue` (`holder/output.rs`, `TURN` 8 KiB) replaces the channel and `Backlog`, with terminal serials, a handover state and `tests/holder_output.rs`; the raw-holder test helpers move to `tests/common/holder.rs`. `0c5908c` (#551) holds DSR's `0n` behind an image query like DA1. `659a754` keeps a terminal's size when viewers detach. `3ecbc6a` and `8d61ce7` are upstream's versions of the fork's macOS test and CI fixes. `a1a839e`, `06570d4`, `00c2934`, `164f7a5`, `eba403a`, `f738bc9`, `4d737f5` network features and fixes. All taken as written.
- `crates/herdr-core/src/holder.rs`: #577 rewrote the code the fork's gather patch sits in. Resolved to `perf/holder-gather` (upstream PR #246, `590b074`) as it is, where the same conflict was solved: the gather sits in front of #577's queue (see its section above). `platform/mod.rs` also takes that branch's placement of `PtyOutput`; `platform/unix.rs` and `platform/windows_pty.rs` auto-merged identical to it. `git diff upstream/master` on those files shows only the gather.
- `crates/herdr-core/src/relay.rs`: the module comment takes upstream's DA1 and `0n` sentence, then the fork's title-stack sentence.
- `platform/macos_session.rs` and `.github/workflows/ci.yml` merged to upstream's text, equal to the fork's (see "macOS login-session test builds with the IPC listener").
- `tests/m1.rs` auto-merged: the fork's gather and title-stack tests use upstream's `common::holder` helpers and keep `python3()`.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | master `265d9b6` | branch |
| --- | --- | --- |
| `cargo fmt --all --check` | | pass |
| clippy `--all-targets --locked -D warnings` | | pass |
| clippy for `x86_64-pc-windows-msvc` (Zig stubbed) | | pass |
| `cargo test --locked --no-fail-fast` | 728 passed, 1 failed, 4 ignored (48 result lines) | 757 passed, 1 failed, 4 ignored (49 result lines) |

- The failure on both: upstream's `network::store::tests::lock_contention_blocks_second_holder_until_drop` ("lock available after drop"), which passes alone; the fork doesn't touch `network/store.rs`. The 29 more tests are upstream's (#577's holder and output-queue tests, network tests).
- Not run: `cargo deny` (not installed), Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-09: `23bae62..35ece25` (`upstream/master`)

Merged 7 upstream commits into the fork's `d05e59e` (merge `480603f`). No conflicts. Two fork fixes, both for macOS and both upstream candidates.

- `a3e16bb` replaces Herdr Home with an admin-device network: `home/`, `machines/home.rs`, `platform/home_service.rs` and `tests/home/` are deleted; `network/` (chain, client, invites, join, links, login, net, proxy, rpc, store, supervisor, sync), `cli/network.rs`, `tests/network/` and a loopback TCP fallback for the core's socket (`platform/unix_ipc.rs`, `platform/unix_tcp.rs`, `tests/tcp_fallback.rs`) are new. `a5d5c70`, `d41ef50`, `bcb7b18`, `971445c`, `35ece25` network fixes; `e2feb90` sandbox TCP, proxy and CA support and `hc machine add --hidden`. All taken as written.
- Where it meets the fork: `api.rs`, `api/types.rs`, `cli.rs`, `cli/update.rs`, `holder.rs`, `lib.rs`, `platform/mod.rs`, `platform/unix.rs`, `runtime.rs`, `runtime/holders.rs`, `docs/commands.md` and `schema/hc.openrpc.json` auto-merged beside the fork's build tag, gathered reads, crash tails, title stack and `screen_first`. `git diff --stat upstream/master` after the merge lists the same files and line counts as `git diff --stat 23bae62 d05e59e` before it, plus the two fixes below.
- Fork fix `31abf63` in `crates/herdr-core/src/platform/macos_session.rs`: see "macOS login-session test builds with the IPC listener" above.
- Fork fix `e661f21` in `.github/workflows/ci.yml`: the macOS test step passes `--test network`, not upstream's `--test home`, which names no target (`tests/home/` is gone), so cargo stops there before running any test.
- Consumer impact (herdr-app and scripts): `hc home` is gone, replaced by hidden `hc login`, `hc invite`, `hc join` and `hc network`; RPC `home.status` and `home.leave` become `network.status` and `network.leave`, and `home.block` becomes `machine.block`; `machine.access`, `network.invite.*` and `network.relays` are new. `hc machine add --temp` stays as an alias of `--hidden` (the field is still `temporary`). `MachineView` (`machine.list`, `remote.rs`) renames `home` to `network` and `shadows_home` to `shadows_network`, and adds `key`, `admin`, `inbound`, `outbound` and `expires_at`; its `state` gains `needs_update`, `blocked` and `inbound_only` beside connecting, connected, needs_login and unreachable.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| clippy for `x86_64-pc-windows-msvc` (`just lint`'s Windows type-check, Zig stubbed) | pass |
| clippy, Rust 1.100 | 4 errors in upstream code (`chunks_exact_to_as_chunks` in `network/chain.rs:659` and `platform/unix_tcp.rs:85`, `question_mark` in `network/proxy.rs:109`, `needless_bool` in `platform/unix.rs:362`); not a gate |
| `cargo test --locked --no-fail-fast` | 726 passed, 3 failed, 4 ignored (48 result lines); `tests/network` 8 passed, `tests/tcp_fallback` 1 passed |
| the three failures alone | 3 passed |

- The failures: `distribution` `a_machine_of_another_cpu_gets_the_released_build_for_it` (10.6 s alone against its 10 s wait), `login_environment` `login_profile_output_is_bounded_while_it_runs` and `run` `a_program_that_says_it_stopped_working_returns_and_a_slow_one_keeps_running` ("still running as t2") pass when rerun alone, so they read as load; the first two failed the same way in earlier syncs.
- Not run: master's suite for a side-by-side count, plain `upstream/master`'s suite, `cargo deny` (not installed), Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-07: `53ff0d0..23bae62` (`upstream/master`)

Merged 9 upstream commits into the fork's `b078384`. Five conflicts, two of them where upstream moved code the fork changes into new files. No fork fix needed.

- `469c7c3` streams terminal size and control changes to clients; `0b968a2` adds Herdr Home (`home/`, `remote/peers.rs`, `remote/route.rs`, `machines/home.rs`, `platform/home_service.rs`, `tests/home/`; upstream replaced Home with the admin-device network, see the 2026-12-09 sync, and `remote/peers.rs` and `remote/route.rs` are what remains of it), splits the holder-adoption code out of `runtime.rs` into `runtime/holders.rs` and the ConPTY code out of `platform/windows.rs` into `platform/windows_pty.rs` and `platform/windows_console.rs`, regenerates `THIRD-PARTY-NOTICES` for its new dependencies, and adds a Windows clippy pass to `just lint`; `e7e842e`, `9333532`, `f35a668`, `f3add5c`, `23bae62` home, run, ls and wait fixes; `b785a97`, `b34f718` rewrite the agent skill (`SKILL.md`). All taken as written.
- `crates/herdr-core/src/runtime.rs`: upstream's (the adoption code is gone from it). The fork's crash-tail changes to that code are re-applied in `runtime/holders.rs`: `Core::replay_crash_tail` beside `adopt`, the deferred tail (`st.crash_tails`) when the saved record had its root shell in front, and the title stack set on a saved screen (`st.reg.titles`). The fork's `State` fields and the handover's title save stay in `runtime.rs`, auto-merged.
- `crates/herdr-core/src/platform/windows.rs`: upstream's. The fork's `PtyOutput` for ConPTY's `File` (`read_now` returns `Ok(None)`, the holder doesn't gather there) moves to `platform/windows_pty.rs`, after `spawn_pty`.
- `crates/herdr-core/src/stitch.rs`: upstream's `StitchGuard`, `CancelOnDrop` and `cache_capture`, after the fork's `ready`, `Soon` and `Soonish`; `stitch` takes upstream's `self: &Arc<Self>` and keeps the fork's shared `ready`.
- `crates/herdr-core/src/SKILL.md`: upstream's rewrite, which no longer describes `hc read` options; the fork's two `--screen-first` lines are dropped with the stitched-read paragraph they followed. `hc read --help` and `docs/commands.md` still document the flag.
- `crates/ghostty-vt/src/tests.rs`: the fork's title-stack tests, then upstream's soft-wrap paint tests.
- `THIRD-PARTY-NOTICES`, `Cargo.lock` and `Cargo.toml` equal upstream's (the fork adds no dependency), so nothing to regenerate.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `up/observe-eof` (#184) merges cleanly and is left alone; `up/title-stack` (#265, `ghostty-vt/src/tests.rs`, `runtime.rs`) and `perf/holder-gather` (#246, `platform/windows.rs`) conflict the same way and get `upstream/master` merged in.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| clippy for `x86_64-pc-windows-msvc` (`just lint`'s Windows type-check, Zig stubbed) | pass |
| `cargo test --locked --no-fail-fast` | 760 passed, 7 failed, 4 ignored (47 targets) |

- The failures: `issue85` `a_retried_first_message_stays_pending_until_the_delivered_task_finishes` and `an_unsent_template_message_stays_visible_in_get`, `login_environment` `login_profile_output_is_bounded_while_it_runs` and `home` `lifecycle::private_home_init_recovers_a_stale_primary_and_can_move_to_public` (port in use) pass when rerun alone, so they read as load. `distribution` `a_machine_of_another_cpu_gets_the_released_build_for_it` fails in the suite and passes alone in 9.7 s against its 10 s wait. `home` `membership::join_supports_code_arg_ssh_target_and_tty_enter_prompt` and `transport::relay_off_unreachable_message_and_instant_inbound_shared_connection` fail every time here: they join a member named `mac`, and a core takes its name from the hostname, which on this machine is `Mac`, so the Home already has a `mac`. Upstream's tests, untouched by the fork, and gone with Home (`tests/home/`).
- Not run: master's suite for a side-by-side count, `cargo deny` (not installed), Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-04: `81a2cb6..53ff0d0` (`upstream/master`)

Merged 1 upstream commit into the fork's `ac567dc`. One conflict, where upstream's cancellable wait meets the fork's `--screen-first` read. No fork fix needed.

- `53ff0d0` cancels a wait when its caller disconnects (`server::request_cancelled`, in `server.rs`, `remote.rs`, `api.rs`, `api/run.rs` and `tests/m7.rs`), taken as written.
- `crates/herdr-core/src/api/run.rs`: upstream's `tokio::select!` over `request_cancelled()` and `watch`, with the fork's `screen_first: false` on the finished read inside the `watch` arm, so a run's closing read stays the plain read it was.
- `api.rs` and `tests/m7.rs` auto-merged beside the fork's `screen_first` read and tests.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 646 passed, 1 failed, 3 ignored (46 targets); the failure, `m4` `planned_restart_keeps_the_draft_and_its_original_deadline` ("forgot the draft"), passed on two reruns, so it reads as timing under load |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-03: `d214843..81a2cb6` (`upstream/master`)

Merged 1 upstream commit into the fork's `17680ff`. Three conflicts, all where upstream's stitched-read `why` meets the fork's `--screen-first` read. One small fork fix.

- `81a2cb6` stitches a full-screen app's history past inline pictures (blank stretches taller than the screen) and says why a stitched read is incomplete (`why: "gap"` or `"unaligned"`), in `stitch.rs`, `api.rs`, `api/types.rs`, `cli.rs`, `SKILL.md`, `schema/hc.openrpc.json`, `tests/stitch.rs` and `tests/fake_tui.py`, taken as written.
- `crates/herdr-core/src/stitch.rs`: upstream's `Answer` (text, complete, why) replaces `(String, bool)`. The fork keeps its hoisted `ready()`, now returning `Answer`, and `Soon::Ready` carries an `Answer`, so a screen-first answer from memory reports the same `why` as `stitch`.
- `crates/herdr-core/src/api.rs`: the fork's `screen_first` branch with upstream's `why: why.map(Into::into)` on the stitched answer.
- `crates/herdr-core/src/SKILL.md`: upstream's `gap` and `unaligned` lines, then the fork's `--screen-first` lines.
- Fork fix in `crates/herdr-core/src/cli.rs`: upstream's `print()` now ignores a closed stdout (`| head`); the fork's screen-first first line went through `println!`, which panics there, so it goes through `print()` too.
- `api/types.rs` and `schema/hc.openrpc.json` auto-merged beside the fork's `build`, `screen_first` and `pending` fields.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 645 passed, 0 failed, 3 ignored (46 targets) |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-02: `9b1208b..d214843` (`upstream/master`, 0.1.23)

Merged 3 upstream commits into the fork's `e38c1fe` (merge `ea1e349`). No conflicts. No fork fix needed.

- `d2b006e` test sessions start their shells with `SHELL=/bin/sh` (`tests/common/mod.rs`), `506b944` the 0.1.23 changelog and `d214843` the 0.1.23 release (`Cargo.toml`, `Cargo.lock`, `schema/hc.openrpc.json`, `schema/released.openrpc.json`), taken as written.
- Where it meets the fork: `tests/common/mod.rs` auto-merged beside the fork's `python3()`; `schema/hc.openrpc.json` auto-merged beside the fork's additions there; `schema/released.openrpc.json` equals upstream's.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --all --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 638 passed, 0 failed, 3 ignored (46 targets) |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core, which waits for the owner.

### 2026-12-01: `779b863..9b1208b` (`upstream/master`)

Merged 1 upstream commit into the fork's `73a7cdf`. No conflicts. No fork fix needed.

- `9b1208b` logs when a holder link ends (`runtime.rs`, the new `runtime/holder_log.rs`, `terminals.rs`, `tests/ghosts.rs`, `tests/m1.rs`), taken as written.
- Where it meets the fork: `runtime.rs`, `terminals.rs`, `tests/ghosts.rs` and `tests/m1.rs` auto-merged beside the fork's title-stack restore, crash-tail replay, gathered reads and their tests, which the commit doesn't touch.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets --locked -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 638 passed, 0 failed, 3 ignored (46 targets) |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core.

### 2026-11-30: `c0a21b9..779b863` (`upstream/master`)

Merged 4 upstream commits into the fork's `39b44b7` (merge `b168279`). No conflicts. No fork fix needed.

- `5fa2b61` (#350) remote status timestamps kept in snapshots (`remote.rs`, `viewers.rs`, `schema/README.md`), `779b863` (#356) relay reconnect notices kept out of scrollback (`remote.rs`, `remote/tests.rs`, `tests/remote.rs`), `c260930` (#353) the sweep test's future token ahead of the boot clock (`sweep.rs`), and `742ac3e` one `hc wait` per tool call (`SKILL.md`), taken as written.
- Where it meets the fork: `viewers.rs` auto-merged beside the fork's crash-tail replay, which #350 doesn't touch; `SKILL.md` auto-merged beside the fork's `--screen-first` lines.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246), `up/observe-eof` (#184) and `up/title-stack` (#265) all merge cleanly, so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 638 passed, 0 failed, 3 ignored (46 targets) |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core.

### 2026-11-28: `04b6df6..c0a21b9` (`upstream/master`)

Merged `c0a21b9` (fix: isolate core autostart environment) into the fork's `8961615`, adopting upstream's autostart rule in place of the fork's `fix/autostart-service-env` (see its section above). Ten conflicts, each resolved to upstream's side for the environment, keeping the fork's unrelated changes.

- `README.md`, `cli/server.rs`, `platform/macos_launchd.rs`, `platform/systemd.rs`: upstream's version whole; the fork's change there was only its rule.
- `platform/windows.rs`: upstream's `spawn_detached(cmd, log, clean)`; the fork's `windows_env::service_base` base dropped. Kept the fork's `PtyOutput` for `File` (gathered reads).
- `crates/herdr-core/src/SKILL.md`: upstream's restart and start paragraph; kept the fork's `--screen-first` lines.
- `docs/commands.md`: upstream's `hc server` help; kept the fork's `--screen-first` option.
- `tests/m1.rs`: upstream's two macOS login tests (`default_shells_are_login_shells_and_explicit_programs_inherit_login_exports`, `the_login_profile_and_programs_get_the_regions_locale_when_none_is_supplied`), without the fork's explicit starts; kept the fork's gather and title-stack tests.
- `tests/macos.rs`: upstream's `server start` in the launchd test, without the fork's `HC_TEST_TERMCAP` check; kept the fork's `python3()`.
- `tests/resume.rs`: upstream's version, whose explicit starts replace the fork's two (`741ca18`) at the same points.
- Merged cleanly but reverted to upstream: `platform/mod.rs` (the fork's `starter_setting`; its `PtyOutput` trait kept), `platform/windows_env.rs`, `tests/environment.rs` (the fork's four tests), and `cli.rs`'s `hc server` arm (the fork's `start`). `cli/tests.rs` loses the fork's `handed_over` test.
- Test changes beyond the conflicts: the fork's explicit starts in `tests/keep.rs` (two), `tests/distribution.rs`, `tests/reconnect.rs` and `tests/settings.rs` removed; all pass with an autostarted core. `tests/common/mod.rs` `python3()`'s comment names the login shell's PATH.
- Environment check (macOS, an isolated `HC_SESSION=envcheck` core autostarted by `hc exec env` from an agent's shell carrying 12 `CLAUDE*` variables, with `HC_TERMINAL_ID`, `HC_TERMINAL_SOCKET` and `HC_SCOPE` unset): the terminal had no `CLAUDE*` variable, `SHELL=/bin/zsh`, a PATH that starts with the login shell's and ends with the caller's extra directories, and every variable a `zsh -l` login exports. After `hc server stop` no `dev.herdr.core.*` launchd job or process remained.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246) and `up/observe-eof` (#184) merge cleanly; `up/title-stack` (#265) still conflicts in `runtime.rs` (the `set_xtversion` hunk), not updated, since pushing it changes the upstream PR.
- Built in its own target dir with Zig 0.16.0; clippy and tests with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets -D warnings` | pass |
| `cargo test --locked --no-fail-fast` | 633 passed, 3 failed, 3 ignored (46 targets): `ghosts` `a_run_while_stopping_is_refused`, `login_environment` `login_profile_output_is_bounded_while_it_runs` ("writer ran beyond the capture budget"), `put` `a_piece_never_answered_gives_the_line_up_and_the_next_put_works` ("still connecting to rohan"), all under the full suite's load |
| those three targets alone | `ghosts` 1 passed, `login_environment` 9 passed, `put` 17 passed |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites.

### 2026-11-28: `2e8043a..04b6df6` (`upstream/master` up to `04b6df6`)

Merged 2 upstream commits into the fork's `16d6062`. One conflict. No fork fix needed.

- `bcd1a97` one kitty graphics reply per command (`relay.rs`, `relay/graphics.rs`, `viewers.rs`) and `04b6df6` the bundled Ghostty version in XTVERSION replies (`ghostty-vt` `build.rs`, `api/run.rs`, `kept.rs`), taken as written.
- `runtime.rs` `adopt`: upstream sets the screen's XTVERSION (`set_xtversion`) where the fork restores a saved title stack (`set_title_stack`) on the adopted screen. Both kept, the title stack first, then the version, before the tail replays; neither reads the other.
- Held back: `c0a21b9` (fix: isolate core autostart environment), on `upstream/master` after `04b6df6`. It is upstream's own take on what `fix/autostart-service-env` does (an autostarted core no longer takes the caller's environment), with a different rule: login shell exports on Linux and macOS, the service manager's settings under them, the caller's extra PATH directories appended; `platform/linux_login.rs` becomes `platform/unix_login.rs`. A trial merge conflicts in 11 files, most of them the fork's service-manager code. Whether the fork keeps its rule or takes upstream's is a design choice, so it waits for the next sync.
- Open upstream PR branches against `upstream/master` (`git merge-tree`): `perf/holder-gather` (#246) and `up/observe-eof` (#184) merge cleanly. `up/title-stack` (#265) now conflicts in `runtime.rs`, the same `set_xtversion` hunk; not updated here, since pushing it changes the upstream PR.
- Built in its own target dir with Zig 0.16.0; clippy with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets -D warnings`, Rust 1.95.0 | pass |
| `cargo test --locked --no-fail-fast`, Rust 1.95.0 | 631 passed, 0 failed, 3 ignored (46 targets) |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites.

### 2026-11-27: `329cb66..2e8043a` (`upstream/master`)

Merged `upstream/master` (2 commits) into the fork's `90b71ff` (merge `ac07c27`). No conflicts. One fork fix, in tests only.

- `1f90391` (#429) and `2e8043a` (#433): a kept pane resumes a program that reports how to restart itself with OSC 7577 (`resume.rs`, `resume/launch.rs`, `resume/protocol.rs`, `platform/unix_resume.rs`, `platform/windows_resume.rs`, a `resume` record on `Terminal`), taken as written. Where it meets the fork: in `runtime.rs` `adopt`, upstream reads a tail's reports (`resume_output`) beside the fork's title-stack restore and deferred crash-tail replay, which it doesn't touch; in `platform/mod.rs` `restored_environment`, its `resume::TOKEN` joins the fork's launchd names in the list a restored program doesn't inherit.
- Test fix: upstream's `tests/resume.rs` fixture passes `RESUME_*` and `SHELL` through the session's environment, which an autostarted core on the fork doesn't take (`fix/autostart-service-env`). The fixture starts the core explicitly before its first run, and `restart_preserves_the_program_and_stop_restores_a_first_process` again after its stop, as `keep.rs` and `m1.rs` do (`741ca18`). Without the second start that test times out waiting for the resumed program. A real resumed program on the fork gets what a new pane gets: an autostarted core's service manager environment plus the login profile.
- Open upstream PR branches: `perf/holder-gather` (#246), `up/title-stack` (#265) and `up/observe-eof` (#184) all merge cleanly with the new `upstream/master` (`git merge-tree`), so none is updated.
- Built in its own target dir with Zig 0.16.0; clippy with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets -D warnings`, Rust 1.95.0 | pass |
| `cargo test --locked --no-fail-fast`, before the test fix | 618 passed, 9 failed, 3 ignored: the 8 `tests/resume.rs` tests above, and `tests/ghosts.rs` `a_run_while_stopping_is_refused` (`hc run` succeeded while the core was stopping, under the full suite's load) |
| `--test resume --test ghosts` alone, after the fix | 20 passed, 0 failed |

- Not run: the full suite after the fix, master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites. Not installed with this merge: `just install` restarts the running core.

### 2026-11-25: `300a455..329cb66` (`upstream/master`)

Merged `upstream/master` (6 commits) into the fork's `9639ba1` (merge `820c62b`). Two conflicts, both resolved as upstream's change with the fork's on top; one fork fix, in tests only.

- `3407043` (#329) the holder keeps the tail a handover covered, so a crash before the next snapshot still rebuilds the screen: `Term.raw_offset`/`saved_offset`, `HeldTerminal` offsets, `Hello.tail_offsets`, and the new core replays only `tail[replay_from..]` onto a saved screen. `holder.rs` conflicted on one line, the pump's frame to the core: upstream's `t.raw_offset += excess as u64` is kept, with the fork's `to_core(&mut st, proto::frame(...))` taking the frame by value (`perf/pump-coalesce`). The gathered read (`Gather`) feeds the same tail extend, so every byte it hands the core is counted. `runtime.rs` conflicted in `adopt`: the fork's title-stack restore (`set_title_stack` on an exact screen) stays, set before upstream's `replay_from` and the relay replay, so the stack goes with the snapshot it was saved with and the tail's pushes land on it once. A crash adoption (`replay_from` 0) now replays a tail that can reach back before the last handover; the fork's deferred crash-tail replay (`crash_tails`) gets that longer tail as upstream's inline replay does, and after a crash that follows a planned restart the title stack is rebuilt from more output than before. `tests/m5.rs` crash-replay tests and m3's `a_core_crash_does_not_count_old_turns_twice` pass on it.
- `59dfb26` (#387) a release hangs up and wakes (`SIGCONT`) the stopped foreground group: `Pty::hang_up(pid, still_open)` and `signaled_foreground`, taken as written. The fork's `RELEASE` branch is upstream's; the fork's `platform/unix.rs` lines are still only the gathered reads (`PtyOutput::read_now`). Test fix: its two new `tests/ghosts.rs` tests ran `exec python3`, which a test core started with the service manager's PATH can't run (`fix/autostart-service-env`); they use `common::python3()` (`5457015`), as the fork's other tests do.
- Merged clean: `7cb4de4` (#363) `hc ls --table` (`cli.rs`, `help.txt`, `docs/commands.md`), `52edd21` (#374) a terminal reply typed as input doesn't hold sends for the draft wait (`input.rs`, `viewers.rs`), `a62bb79` (#403) viewers keep output under heavy coloured text (`wire.rs`, `viewers.rs`, `remote/viewers.rs`), `329cb66` sweep retries an empty first process scan.
- Open upstream PR branches: `perf/holder-gather` (#246) now conflicts with `upstream/master` in `holder.rs` (#329's line above) and `up/title-stack` (#265) in `runtime.rs` (the `adopt` hunk above); `up/observe-eof` (#184) merges cleanly. The two are not updated in this sync: merging `upstream/master` into them and pushing updates upstream's PRs, which waits for the owner.
- Built in its own target dir with Zig 0.16.0; clippy with Rust 1.95.0 (CI's).

| Gate (macOS) | branch |
| --- | --- |
| `cargo fmt --check` | pass |
| clippy `--all-targets -D warnings`, Rust 1.95.0 | pass |
| `cargo test --locked --no-fail-fast` | 607 passed, 3 failed, 3 ignored: the two ghosts tests above (fixed after), and `tests/m1.rs` `releasing_a_terminal_mid_burst_stops_it_cleanly` (its read timed out, `WouldBlock`, under the full suite's load) |
| `--test ghosts --test m1` alone, after the fix | 51 passed, 0 failed |

- Not run: master's suite for a side-by-side count, `cargo deny`, Linux and Windows suites, the holder and core bursts. Not installed: `just install` restarts the running core.

### 2026-11-17: `bb8a2f7..c751780` (`upstream/master`)

Merged `upstream/master` (2 commits) into the fork's `4c6e113` (merge `1e97337`). No conflicts. One fork fix, in tests only.

- `dfde150` a put to another machine is sent in acknowledged pieces, and `c751780` a late put piece can't touch a transfer that reused its handle: taken as written (`api/put.rs`, `remote/put.rs`, `put.rs`, the new `terminal.put_*` methods in `cli.rs` `API_ONLY`, `api/types.rs` and the schema). The fork's `StatusResult.build` and its crash tails sit in other sections of the same files.
- Test fix: four of upstream's new `tests/put.rs` tests run `python3` from a fake ssh script that a test core starts, which on the fork takes the service manager's PATH (`fix/autostart-service-env`), where python3 can be a version manager's shim that fails with a session's HOME. They use `common::python3()` (the runner's interpreter by full path), as the fork's other tests do. On `upstream/master` itself the same tests pass on this machine.
- Reviews: an independent code review and a skeptic review found the merge brings in exactly upstream's change.
- Each worktree built in its own target dir with Rust 1.95.0 and Zig 0.16.0.

| Gate (macOS) | master `4c6e113` | branch |
| --- | --- | --- |
| `cargo test --locked` | 569 passed, 0 failed, 3 ignored | 585 passed, 0 failed, 3 ignored (upstream's new put tests) |

- Not run: clippy, `cargo deny`, Linux and Windows suites. Not installed: `just install` restarts the running core.

### 2026-11-16: `c84d6e7..bb8a2f7` (`upstream/master`)

Merged `upstream/master` (1 commit) into the fork's `c593b3a`. No conflicts; no fork fix needed.

- `bb8a2f7` (#200) a second core leaves a running core's socket and programs alone: `server::serve`, after taking `core.lock`, refuses to serve when `client::connect_existing` reaches a core on its socket (one of another `HOME` or `XDG_STATE_HOME`), where adopting would take its holders and end their programs. The fork's `server.rs` and `client.rs` are upstream's, so the check is as upstream wrote it. The fork's start paths pass it: a planned restart (and `hc server restart --fresh`) unlinks the socket (`remove_endpoint`) before the handover and the old core holds the lock until it exits, so the next core finds nothing listening; a holder respawning a crashed core meets a stale socket that refuses the connection; the launchd and systemd starts (`fix/autostart-service-env`) use no socket activation, and launchd's `KeepAlive` is false, so a refused core exits once rather than looping. On Windows a busy pipe reads as no core, so the check can miss one there, as upstream's does.
- Reviews: an independent code review and a skeptic review traced those paths and found no fork start path the check refuses.
- Each worktree built in its own target dir with Rust 1.95.0 and Zig 0.16.0 (CI's); Homebrew's Zig 0.17.1 fails ghostty's `requireZig`.

| Gate (macOS) | master `c593b3a` | branch |
| --- | --- | --- |
| `cargo fmt --check` | pass | pass |
| `cargo test --locked --no-fail-fast` | 568 passed, 0 failed, 3 ignored | 569 passed, 0 failed, 3 ignored (upstream's new test) |

- Not run: clippy, `cargo deny`, Linux and Windows suites, the holder and core bursts: the change runs once at a core's start, on no output or idle path.

### 2026-11-14: `e12fee2..c84d6e7` (`upstream/master`)

Merged `upstream/master` (3 commits) into the fork's `143bb24`. One conflict, by position only; no fork fix needed.

- `5413d0d` (#274) `hc connect` answers a caller that is done sending on Windows: the core never sees a pipe's half-close, so `connect` counts the plain-mode lines owed a reply (`plain_line`, `Owed`) and closes once every one is answered. It changes Unix too: until a framed `hello` or an `events.subscribe`, stdin goes through a `BufReader` a line at a time (`forward`), so a partial line waits for its newline, and input ending mid-line gains one; after that it pumps raw as before, and Unix still shuts down its write half at end of input. The herdr-app fork's client (`src/hc.rs` `Core::connect`) and the fork's `tests/environment.rs` app-connection test send a newline-ended framed `hello` first, so they hand off to raw pumping at once. The fork's piped-observer end is `hc attach` (`attach.rs`), which #274 doesn't touch; `connect` still opens through `platform::connect_for_app`, so the service-manager environment rule is unchanged. `cli/tests.rs` conflicted where the fork's `a_start_hands_over_the_shell_without_the_login_capture_mark` and #274's `connect_counts_the_plain_lines_the_core_answers` were both added; both stay.
- `031f53b` (#273) a subscription can name the documents it wants (`events.subscribe` `docs`, `hc events --doc`; `events.rs` `Filter.docs`, `Target`). Naming documents and no terminal hears documents alone. The fork's `title` and `status` announcements (title stack, adoption announce, crash-tail replay) go through `Core::deliver` as terminal facts, which every subscriber that names no documents still hears; neither the fork nor the app names any. Every `Filter` literal and `doc_event` caller is upstream's. `schema/hc.openrpc.json` carries both the fork's `build` and #273's `docs`; `docs/commands.md` still matches the help (`cli_docs`).
- `c84d6e7` remote children reach their parent during their first foreground run: `remote/run.rs` `RunGrant` grants a remote `hc run` access to its local parent before the call and revokes it only when the error proves no child started (`State.afar_runs`). "Foreground" here is a foreground `hc run` across machines, not the fork's launch-task reset in `foreground.rs`. `remote.rs` and `remote/` equal upstream's; `afar_runs` sits beside the fork's `State.crash_tails`, and the extra `core.save` doesn't touch `Registry.titles`, which only a handover writes.
- Open upstream PR branches `up/title-stack` (#265), `perf/holder-gather` (#246) and `up/observe-eof` (#184) each merge cleanly into `c84d6e7`, so they are left alone. `git diff upstream/master -- crates/herdr-core/src/platform/unix.rs crates/herdr-core/src/holder.rs` still shows only the gathered reads.

| Gate (macOS) | master `143bb24` | branch |
| --- | --- | --- |
| `cargo fmt --check` | pass | pass |
| clippy `-D warnings`, Rust 1.95.0 (CI's) | pass | pass |
| clippy `-D warnings`, Windows with zig stubbed, Rust 1.100 | pass | pass |
| `cargo test --locked` | 558 passed, 0 failed, 3 ignored | 568 passed, 0 failed, 3 ignored (upstream's 10 new tests) |
| holder, 10 MB `yes` burst (median of 10) | 2171 M instructions, 0.345 s CPU | 2172 M instructions, 0.336 s CPU |
| core, same burst | 7838 M instructions, 0.449 s CPU | 7882 M instructions, 0.448 s CPU |
| holder, 10 s idle | 3.38 ms CPU, 5.7 M instructions | 3.31 ms CPU, 5.8 M instructions |

- Performance method as before: release builds, isolated cores under `env -i` with a system PATH, 10 interleaved passes per side, each started at a 1-minute load of 4.0 or less, `proc_pid_rusage`; each pass recorded its core's `build`. Holder instructions are equal; the core's +0.6% is inside master's own 7810–7941 M range. No regression.
- Windows clippy ran on Rust 1.100: the 1.95.0 toolchain here has no Windows target. Not run: Linux, `cargo deny`, the Windows-only `tests/windows.rs` `connect_answers_a_caller_that_is_done_sending` (this PR's CI runs the Linux and Windows suites).
- Reviews: an independent code review and a skeptic review found no interaction needing a fix; the skeptic's note that #274 also changes Unix line handling is recorded above.

### 2026-11-14: `1b0393f..e12fee2` (`upstream/master`)

Merged `upstream/master` (4 commits after 0.1.21) into the fork's `b2df482`. No conflicts; one fork fix to match #270.

- `e12fee2` (#271) a viewer that stayed active keeps its size when a dropped line to another machine comes back: `remote::viewers::Relayed` gains `active_at`, set by a non-observer's input, size or focus, and `reattach` replays the waiting viewers oldest-active first. `remote.rs` and `remote/` equal upstream's (the fork changes nothing there), and `Relayed` is built only in `remote/viewers.rs` and `remote/tests.rs`. The fork's title stack lives in the local relay and screen (`relay.rs`, `ghostty_vt::Terminal`, `Registry.titles`), which a remote reattach doesn't touch; the local `viewers.rs` keeps its own `active_at` leader rule, unchanged.
- `d9e6826` and `8e4446b` (#270) a full disk or an unwritable stderr no longer stops the core saving terminals: the core's save and log paths write diagnostics with `writeln!` and ignore its error, where `eprintln!` panicked. The fork's `eprintln!` calls in `cli/server.rs` `start` and `restart` run on the client. The fork's `windows_env::service_base` does not: on Windows the holder reaches it when it respawns the core (`holder.rs` `spawn_core` → `client.rs` → `platform/windows.rs` `spawn_detached`), so it now writes with `writeln!` and ignores the error as #270 does. `git diff upstream/master -- crates/herdr-core/src/platform/unix.rs crates/herdr-core/src/holder.rs` still shows only the gathered reads.
- `ec63ef3` documents `hc exec`'s 60 s limit in `SKILL.md`, which still differs from upstream's only by the fork's `hc server start` sentence.
- Each worktree built in its own target dir. A first branch run on master's shared `CARGO_TARGET_DIR` reused master's artifacts (557 tests, without #271's), as the build identifier section warns.

| Gate (macOS) | master `b2df482` | branch |
| --- | --- | --- |
| `cargo fmt --check` | pass | pass |
| clippy `-D warnings`, Rust 1.95.0 (CI's) | pass | pass |
| clippy `-D warnings`, Rust 1.100 | 1 error in upstream code: `needless_bool` `platform/unix.rs:286` | same |
| `cargo test --locked` | 557 passed, 0 failed, 3 ignored | 558 passed, 0 failed, 3 ignored (#271's `returning_viewers_keep_the_last_active_viewers_size`) |
| holder, 10 MB `yes` burst (median of 10) | 2152 M instructions, 0.348 s CPU | 2156 M instructions, 0.344 s CPU |
| core, same burst | 7760 M instructions, 0.448 s CPU | 7754 M instructions, 0.441 s CPU |
| holder, 10 s idle | 4.33 ms CPU, 5.7 M instructions | 4.15 ms CPU, 5.7 M instructions |

- Performance method as on 2026-11-13: release builds, isolated cores under `env -i` with a system PATH, 10 interleaved passes per side, each started at a 1-minute load of 4.2 or less, `proc_pid_rusage`. Instructions differ by 0.2%, within master's own 2125–2202 M range. No regression.
- Not run: Linux (both new `tests/persistence.rs` tests are Linux only and carry upstream's own CI), Windows clippy with zig stubbed, `cargo deny`.

### 2026-11-13: `7edc5df..1b0393f` (`upstream/master`, 0.1.21)

Merged `upstream/master` (25 commits, release 0.1.21) into the fork's `4039839`.

- Fork work upstreamed: `63de05a` (#183) is the fork's adoption announce (`15f9f14`), `e524219` (#251) and `0802e7c` (#253) are the fork's test waits (fork PRs #10, #12). The merged `runtime/tests.rs` is upstream's; `tests/foreground.rs` and `platform/environment_tests.rs` differ from the fork's only in comment wording, upstream's taken.
- `2d19fa9` (#235) splits `cli.rs`: `hc server` moves to `cli/server.rs`, `ran` to `cli/run.rs`. `cli.rs` conflicted where the fork had changed the moved code. Taken upstream's side, then the fork's `ServerCmd` help text, `caller_environment` and explicit `start` (service manager section) ported into `cli/server.rs`; the dispatch (`ServerCmd::Start => start(&paths)?`) and the build tag stay in `cli.rs`. `docs/commands.md` still matches the help (`cli_docs`).
- `runtime.rs` conflicted where upstream's #183 edits the inline crash replay that the fork moved into `Core::replay_crash_tail` (already carrying the same lines). Kept the fork's side; `git diff upstream/master -- crates/herdr-core/src/runtime.rs` shows only `crash_tails` and `replay_crash_tail`.
- `3453f99` (recursive ssh login capture) merged cleanly into `platform/linux_login.rs`. The fork's systemd rule holds on both its paths (no caller `CLAUDE_*`, `HERDR_*` or `HC_TERMINAL_*` reaches an autostarted core); a new accepted limit and the `HC_LOGIN_CAPTURE` fix (`7e937ab`) are in the service manager section. The two earlier limits are unchanged.
- `dfc2090` and `038a9cc` revert `f4059fa` (#118) and `49c449b` within the range: `remote.rs` and `remote/` equal upstream's, `remote/routing_tests.rs` is gone, `SKILL.md` differs only by the fork's `hc server start` sentence.
- Also merged clean: kept screen restoration (`a981ecc`, opt-in by `dba4e93`; a crash adoption now deletes the saved screen, which no fork code reads), the image-gate fix (`152b971`), observer size (`cee08d6`, #199), `hc wait` exit (`6c69469`, #221), `terminal.list` machines (`2d19fa9`), ssh retry backoff (`7dd04a7`), non-Kitty APCs (`c059519`), Windows foreground (`a0f3347`, `55e44c6`, `13da068`), installer fixes (`ef5080a`, `142356e`), `HC_TEST_TMPDIR` (`e5187df`). Every line the merge deletes outside `cli.rs` is upstream's.
- Checks (macOS): fmt and clippy `-D warnings` (native, and Windows with zig stubbed) pass on master and branch. The suite: master 534 passed, 0 failed, 3 ignored; branch 547 passed, 0 failed, 3 ignored (upstream's new tests and `a_start_hands_over_the_shell_without_the_login_capture_mark`). Linux not run this time: no local `rust:1.95-trixie` image, and the memory-short machine made a container build not cheap; the Linux-only change (`3453f99`) carries upstream's own test.
- Reviews: an independent code review and a skeptic review of `master..` both found the `HC_LOGIN_CAPTURE` hand-over and the undocumented recursion limit (fixed above), and cleared the conflict choices on re-review.
- Performance (macOS, release builds, isolated cores under `env -i` with a system PATH, interleaved, each pass started at a 1-minute load of 4 or less): holder cost of a 10 MB `yes` burst and of 10 s idle, from `proc_pid_rusage`. Holder code is unchanged by the merge. Instructions match (median 2161 M master, 2162 M branch, 10 pairs; 2151, 2152 and 2156 M for master, branch and a byte-identical copy of master over 8 more). CPU and cycles move with how much of the burst ran on P-cores: in the three-way round master's own copy ran 0.394 s against master's 0.416 s and the branch's 0.404 s, so the 6% branch excess of the round before (0.404 against 0.381 s) is within that spread. Idle: 3.7–3.8 ms CPU and about 6 M instructions per 10 s on every side. No regression.

### 2026-11-12: `de97ea5..7edc5df` (`upstream/master`)

Merged `upstream/master` (8 commits after 0.1.20) into the fork's `75a4c4f`.

- `75874d6` (#228) is the fork's `fix/restart-clean-env` (fork PR #6), upstreamed: `just install` restarts the core through `scripts/restart-core.sh` with only the login's own variables. `scripts/`, `AGENTS.md` and `tests/environment.rs` merged identical to the fork's. `README.md` conflicted and keeps the fork's sentence, which adds the service manager rule above.
- `df5474b` remote Linux cores load the login environment (`platform/linux_login.rs`, `platform::core_environment`, called from `client::spawn_detached`); see the service manager section for how it meets the fork's rule.
- `7edc5df` warns when remote programs stop at logout (`platform::logout_linger`, systemd lingering). `platform/mod.rs` conflicted only by position: the fork's `PtyOutput` trait and upstream's `logout_linger`/`start_logout_linger` both stay.
- `b00f8b9` (#229) starts the bash agent script in `tests/foreground.rs` through `bash`; it merged cleanly beside the fork's report waits.
- Also: image query answers and DA1 (`f0828f1`, `1c22a51`), replaying the primary screen when attaching on the alternate screen (`e1b3810`), repeated `hc wait` no longer growing memory (`6a608d7`, #230).

### 0.1.20: `3965a46..de97ea5` (`v0.1.20`)

Merged the `v0.1.20` tag (41 commits, releases 0.1.19 and 0.1.20) into the fork's `647bae2`. It includes the range of the unmerged `sync/upstream-2026-11-08` branch (`3965a46..cd12ddd`), whose notes on that range are carried here.

Upstream changes that matter to the fork:

- `72ab4ae` (#166) status resets when the root interactive shell is back in front (see above). Unix only; Windows and Unix PowerShell keep the old rule.
- `287d6ab` (#182) is the fork's `1af54fa` (Ghostty's xcframework skipped on Apple targets, `crates/ghostty-vt/build.rs`), upstreamed: the merged file is upstream's, identical in effect.
- `de6cc39` ending a terminal hangs up its program and foreground job instead of hunting down detached ones, so `nohup` and `setsid` programs keep running. It adds `PtyIo` (`platform/unix.rs`): the holder's master is non-blocking and each read and write polls a stop socket first.
- `3ba03e6`, `c72b82d`, `27fad02` agent messages (`send`, notes, a launch task) wait while a person has an unfinished draft at the prompt, up to `draft_wait`; a cancelled send reports so. Every viewer key goes through the draft tracker in `crates/herdr-core/src/input.rs`.
- `f4ca1c0` (#144) `hc attach` keeps a multi-byte character the first paint cut in half. Beside the fork's piped-observer end in `attach.rs`; both stay.
- `c6b316f`, `cd12ddd`, `ef9599a` a planned restart hands the old core's environment to the new one (best effort, single use, three minutes); `hc server restart --fresh` takes the caller's instead.
- `ee9a0f0`, `513948a`, `ce81486`, `10f012e`, `ce93650` macOS: holders register as background apps, the launchd core starts on demand, a login refreshes the spawning context and a stale login environment; autostart waits for the old core's lock.
- Also: systemd 239 (#135), Windows path and `via` fixes, `wait --output` across chunks (#129), `--off` reports (#125), notes to a lost parent (#124), untagged remote sends (#119), machine-name and ssh-target fixes, the core setting every terminal's `TERM` (`cd88285`).

Choices:

- Conflicts: `crates/herdr-core/src/foreground.rs` and `crates/herdr-core/src/SKILL.md`, both from upstream's #166 meeting the fork's `fix/status-on-exit`.
- Status on exit converges on upstream. The fork's rule (`2cbdda3`, `64d73e2`, `c01e095`, `45dd13d`) tracked the reporting process group (`reporter`, `status::foreground_seen`, `status::lapsed`, `platform::group_gone`) and reset when that group had ended. Upstream's rule needs no saved state and covers the cases that matter more day to day: a job that reports and exits between two polls (the fork took it for the program and kept its status), and Herdr's `-lic` wrapper once it has become the interactive shell. The fork's rule caught some cases upstream's misses, a job ending back at a nested shell or under a `sh -c` root, and kept a stopped (Ctrl-Z) job's or the shell's own status where upstream clears them; those are not worth a second rule beside upstream's. Removed: the `reporter` field (an old saved record's `reporter` key is ignored on load), `foreground_seen`, `lapsed`, `group_gone` and the crash-replay reporter handling in `runtime.rs`, with `status::tests::a_job_that_reported_takes_its_facts_with_it` and the m5 tests that pinned the fork-only behaviour (`a_crash_does_not_blame_a_new_job_for_an_old_ones_exit`, `a_job_keeps_its_status_while_it_runs_its_own_tools_or_waits`, `the_programs_own_status_outlasts_its_jobs_and_ends_with_it`). Kept: the launch-task news (`c01e095`) on upstream's reset, and the m5 and m7 tests rewritten for an interactive root shell. `SKILL.md`, `README.md` and `schema/README.md` are upstream's.
- `runtime.rs`: the fork's adoption announce (`15f9f14`) stays, without the reporter lines. Its test builds a `holder_proto::Welcome`, which gains upstream's `login_session` and `draining` fields.
- Tests (macOS, CI's shape; Linux in `rust:1.95-trixie` as a non-root user): fmt, clippy `-D warnings` (native and Windows with zig stubbed), and the suite pass, except upstream's own. On macOS, `tests/foreground.rs` `a_shell_that_execs_an_agent_keeps_its_status` and `a_shell_script_root_keeps_its_agents_status` fail on plain `v0.1.20` too: they read the status as soon as the agent is in front, before its report arrives (with a 1 s wait it passes). That is a race in the tests, and an upstream candidate: both now wait for the report, then check it stands a few samples later. Linux passes both. `platform::environment_tests::a_restart_refreshes_only_a_dead_saved_ssh_agent_socket` and `tests/keep.rs` `late_initial_spawn_failure_is_handled_after_timeout_even_after_keep_off` failed once under load and pass alone. On Linux, `tests/macos_distribution.rs`'s two notarization tests need `jq`, which the container lacks. With #202 and the status fixes merged on top, the same held on both. The revert of #202 was checked on macOS only, with fmt, clippy and the suite run the same way on both sides. Where launchd's PATH puts mise shims first, a test core that starts on its own takes that PATH and `python3` fails under the test's HOME, so 19 tests whose helpers never start fail on both sides (6 in `tests/ghosts.rs`, 11 in `tests/stitch.rs`, 2 in `tests/exec.rs`); with an explicit `server start` under a system PATH, all of `tests/ghosts.rs` (10, including detached programs surviving and lost holders ending theirs), all of `tests/stitch.rs` (11) and those 2 exec tests pass on both. The tests now run the test runner's own `python3` by its full path (`tests/common/mod.rs` `python3()`), so they no longer depend on launchd's PATH and pass with autostarted cores too. The remaining failures match, apart from one on each side: #202's own `pty_io_tests::a_release_ends_a_reader_of_a_busy_program` once on master (the test goes with #202), and a remote send on the branch that passes alone.
- Upstream's cost, accepted (see "Not carried"): `PtyIo`'s poll before every read adds one `poll` per read in the holder. Measured on the 2026-11-08 sync against the pre-sync build, over 8 alternating isolated passes each: holder syscalls rise 15–20% (+49% for a no-viewer 15 MB `cat`) and holder CPU rises 6–8% under sustained output (median, 7 of 8 pairs). Core CPU falls 2–10%, so total CPU rises 0–5%. Trying the read first and polling only on `WouldBlock` is worse (+47–76% syscalls), because the holder usually outpaces the program.
