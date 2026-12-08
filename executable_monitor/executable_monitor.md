# Abstracting the "Prepend Then Kill" Pattern for Executable Monitoring
* **Status:** In-Review
* **Author(s):** chinglung880218
* **Last Updated:** 2026-12-08

---

## Overview

Several Ramble modifiers follow a **"prepend then kill"** pattern: launching a background monitoring process before a target application executable runs and killing it once the executable finishes. This design promotes that pattern to a first-class **`executable_monitor`** modifier directive backed by a reusable **`ModifierBase.build_executable_monitor`** helper, so modifier authors can define background monitors concisely with reliable, shared trap-based teardown.

### Motivation

`executable_modifier` is intentionally general-purpose, giving modifiers full flexibility to rewrite executables or inject arbitrary commands before and after them. For the common background monitoring case, however, using it directly requires repeating 40 to 60 lines of shell plumbing in every modifier: inspecting the configured shell, looking up PID and hostname syntax, wrapping start and stop commands in `CommandExecutable`, and managing process teardown by hand.

Because reliable shell lifecycle management is subtle to get right consistently in every modifier, small differences and edge cases naturally creep in across the three existing built-in monitors (`sys-stat`, `perf`, and `turbostat`):

* **Early-exit cleanup:** All three stop the monitor in `post_cmds`, without registering POSIX `EXIT`/`INT`/`TERM` traps, so an early script failure (`set -e`) or job cancellation can leave the background process running on the node.
* **Child-process teardown:** `turbostat` explicitly cleans up child PIDs under `sudo`, whereas `sys-stat` and `perf` only signal the top-level PID (`$!`), which can leave child processes running under `sudo` or `sh -c` wrappers.
* **Fragile ad-hoc fallbacks:** Hand-written stop logic can also miss edge cases. For example, `turbostat`'s `pkill -f` fallback includes the redirected log path, which does not appear in the process command line.
* **Discoverability:** Since background monitors are implemented as arbitrary Python methods, `ramble info` cannot distinguish them from general `executable_modifiers`.

Centralizing this lifecycle in Ramble keeps `executable_modifier` focused on custom transformations, gives every background monitor consistent trap-based teardown out of the box, and makes both existing and future monitoring modifiers (such as `mpstat`, `iostat`, `dcgmi`, `pcm`, `tcpdump`, or a continuous polling mode for `nvidia-smi`) much easier to write and maintain.

### Use Cases

The proposed `executable_monitor` directive accepts the following parameters:

```python
executable_monitor(
    name,                        # Monitor identifier for shell vars and default log name
    command,                     # Background command template string or callable -> str
    log=None,                    # Log path template; supports {executable_name} and {hostname}
    executable_name_regex=None,  # Optional regex matched against each executable's name
    usage_filter=None,           # Same filters as executable_modifier (e.g. "once", "first_mpi")
    append=False,                # Append to log (>>) instead of overwriting (>)
    stop_signal="TERM",          # Signal sent on teardown (e.g. "TERM", "INT")
    kill_prefix="",              # Optional command prefix before kill (e.g. "{sudo_prefix}")
    kill_timeout=0,              # Seconds to wait before escalating to SIGKILL (0 disables)
    when=None,                   # Standard Ramble when conditions
)
```

1. **Simple Background Monitor via Command String:**
   When a monitor command can be written directly as a string with Ramble variables, a modifier only needs a single `executable_monitor` declaration:
   ```python
   executable_monitor(
       "sampler",
       command="{sampler_cmd}",
       executable_name_regex="{apply_sampler_exe_regex}",
   )
   ```

   To achieve the same today (still without trap cleanup), `sys-stat` requires ~50 lines of shell-specific boilerplate:
   ```python
   executable_modifier("apply_sampler")

   def apply_sampler(self, exe_name, exe, app_inst=None):
       pre_cmds, post_cmds = [], []
       exe_regex = self.expander.expand_var_name("apply_sampler_exe_regex")
       if exe_regex and re.match(exe_regex, exe_name):
           shell = ramble.config.get("config:shell")
           last_pid_str = ramble.util.shell_utils.last_pid_var(shell)
           hostname_str = ramble.util.shell_utils.cmd_sub_str(shell, "uname -n")
           pre_cmds.append(
               CommandExecutable(
                   f"add-sampler-{exe_name}",
                   template=[
                       f'log_path="{{experiment_run_dir}}/sampler_{exe_name}_{hostname_str}.out"',
                       '{sampler_cmd} > "$log_path" 2>&1 &',
                       f"sampler_cmd_pid={last_pid_str}",
                   ],
                   mpi=False, redirect="", output_capture="",
               )
           )
           post_cmds.append(
               CommandExecutable(
                   f"cleanup-sampler-{exe_name}",
                   template=['if ps -p "$sampler_cmd_pid" > /dev/null; then\n    kill "$sampler_cmd_pid"\nfi'],
                   mpi=False, redirect="", output_capture="",
               )
           )
       return pre_cmds, post_cmds
   ```

2. **Dynamic CLI Flags via Callable:**
   Because Ramble `{var}` expansion cannot conditionally omit a CLI flag and its value when a variable is empty, `command` also accepts a callable `(self, exe_name, exe, app_inst=None) -> str` (returning `""` skips monitoring that executable):
   ```python
   def _perf_command(self, exe_name, exe, app_inst=None):
       perf_cmd = "{sudo_prefix}{perf_path} {perf_subcommand} {perf_flags}"
       events = self.expander.expand_var_name("perf_events")
       if events and events != "None":
           perf_cmd += f" -e {events}"
       metrics = self.expander.expand_var_name("perf_metrics")
       if metrics and metrics != "None":
           perf_cmd += f" -M '{metrics}'"
       return perf_cmd

   executable_monitor(
       "perf",
       command=_perf_command,
       log="{experiment_run_dir}/perf_{experiment_name}_{hostname}.out",
       stop_signal="INT",
       kill_prefix="{sudo_prefix}",
       kill_timeout=2,
   )
   ```

3. **Custom Pre/Post Commands via Helper:**
   Rather than duplicating `executable_modifier` with pre/post hooks on `executable_monitor`, modifiers that need custom shell commands alongside the monitor, such as writing a log header in `turbostat` or waiting for probe attachment in `bpftrace`, call `self.build_executable_monitor(...)` inside an `executable_modifier` and insert their extra commands around the returned lists:
   ```python
   executable_modifier("apply_turbostat")

   def apply_turbostat(self, exe_name, exe, app_inst=None):
       pre_cmds, post_cmds = self.build_executable_monitor(
           executable_name=exe_name,
           name="turbostat",
           command="{sudo_prefix}{turbostat_path} -S",
           log="{turbostat_log}",
           executable_name_regex="{apply_turbostat_exe_regex}",
           append=True,
           stop_signal="INT",
           kill_prefix="{sudo_prefix}",
       )
       if pre_cmds:
           pre_cmds.insert(0, CommandExecutable(f"turbostat-header-{exe_name}", template=[...]))
       return pre_cmds, post_cmds
   ```

### Requirements

* Provide a declarative `executable_monitor` directive supporting both command strings and Python callables, along with executable filtering, log redirection, and signal-based teardown options.
* Expose `ModifierBase.build_executable_monitor` so custom `executable_modifier` methods can reuse the same start/stop and cleanup logic.
* Register composable, idempotent POSIX cleanup traps (`EXIT`, `INT`, `TERM`) on `sh`-compatible shells while preserving signal exit codes and cleaning up direct child processes (for `sudo` or `sh -c`).
* Fall back cleanly on non-sh shells (such as `fish`) without emitting invalid POSIX syntax.
* Isolate generated shell identifiers across multiple modifiers so active monitors in the same experiment do not overwrite each other's PIDs, stop helpers, or traps.
* Surface declared monitors in `ramble info` and keep generated `execute_experiment` scripts plain and inspectable.

## Goals

* Introduce the `executable_monitor` directive and `ModifierBase.build_executable_monitor` helper.
* Migrate all three existing built-in per-executable background monitors (`sys-stat`, `perf`, and `turbostat`) without breaking existing log paths or FOMs.
* Document the directive and cover unit, script-generation, and live shell teardown behavior with tests.

## Non-Goals

This design deliberately scopes to **single-node, per-executable, signal-stopped background monitors**:

* **Multi-node or experiment-wide daemons:** Tools like `collection-daemon` (multi-node via `pdsh`) and `gcp-cloud-logging` (experiment-wide stream) remain on `register_builtin`.
* **Per-PID attach profilers:** Tools needing `<app_pid>` after launch (`perf stat -p`, `py-spy --pid`) require wrapper logic in `executable_modifier`.
* **Wrapper/instrumentation profilers:** Tools wrapping the target executable directly (`amd-uprof`, `intel-vtune`, `hpctoolkit`, `darshan`) remain on `executable_modifier` or `variable_modification`.
* **Non-signal tools:** Sysfs toggles (`ftrace`) or start/stop CLI daemons stay on `executable_modifier`.
* **Deep process-tree teardown:** Direct child cleanup handles `sudo <tool>` and `sh -c`, but recursive depth-2+ process-tree or cgroup teardown is out of scope.

## Implementation Plan

### 1. Directive, Helper, and Shell Integration
* Add the `executable_monitor` directive with load-time argument validation in `ramble.language.modifier_language`.
* Add `ModifierBase.build_executable_monitor` and integrate `executable_monitors` into `ModifierBase.apply_executable_modifiers`, respecting `when`, `executable_name_regex`, and `usage_filter`.
* Emit inspectable POSIX shell on `sh`-compatible shells with modifier-scoped identifiers, composable `EXIT`/`INT`/`TERM` traps preserving signal exit codes, direct child cleanup, and optional `kill_timeout` escalation; fall back to a simple stop command on non-sh shells such as `fish`.
* Expose `executable_monitors` in `ramble info` and document the three usage patterns in the Modifier Developer Guide.

### 2. Built-in Modifier Migration
* Migrate `sys-stat`, `perf`, and `turbostat` to the new APIs while preserving existing log paths and FOMs.

### 3. Testing & Verification
* Add unit tests for directive argument validation and `ramble info` output.
* Add script-generation tests covering regex filtering, `usage_filter`, callable commands, multi-monitor isolation, and non-sh shell fallback.
* Add live shell tests verifying trap cleanup on `SIGTERM` and `set -e`, direct child cleanup, and `kill_timeout` escalation.

## Open Questions / Future Work

* **Additional monitor modifiers:** Follow-up PRs can add a continuous polling mode to the existing one-shot `nvidia-smi` modifier or introduce dedicated built-ins such as `mpstat`, `iostat`, `dcgmi`, and `pcm`.
