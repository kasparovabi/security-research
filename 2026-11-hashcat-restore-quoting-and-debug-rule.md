---
layout: default
title: "hashcat: the --restore line could break its quoting in fish and PowerShell, and an empty rule leaked stack into the debug file"
description: "Notes on GHSA-26fr-2x73-c3wr and GHSA-5jmc-75x6-p4g2 in hashcat/hashcat. The quoting added for CVE-2026-68766 left backslashes inside single quotes, which fish treats as escapes, and allowed $ and backticks for PowerShell. A rule line of only spaces made build_debugdata() use a -1 length. Both fixed in 8.1.0."
date: 2026-11-30
---

# hashcat: the --restore line could break its quoting in fish and PowerShell, and an empty rule leaked stack into the debug file

**Advisories:** [GHSA-26fr-2x73-c3wr](https://github.com/hashcat/hashcat/security/advisories/GHSA-26fr-2x73-c3wr) and [GHSA-5jmc-75x6-p4g2](https://github.com/hashcat/hashcat/security/advisories/GHSA-5jmc-75x6-p4g2) (both published 2026-11-30)
**Product:** `hashcat`, affected `= 8.0.0` and `<= 8.0.0`, patched in 8.1.0
**Weakness:** CWE-78, CVSS 3.1 `AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` (High), and CWE-124/CWE-125, CVSS 3.1 `AV:L/AC:H/PR:N/UI:R/S:U/C:L/I:N/A:L` (Low)

[hashcat](https://github.com/hashcat/hashcat) is a password recovery tool. Restore files, rule files and session directories get passed around with shared cracking jobs, and hashcat's SECURITY.md treats them as data. Both reports are about that boundary.

## Root cause

**Restore quoting.** Before 8.0.0, `--restore` ran the command line stored in the restore file. The fix for CVE-2026-68766 changed that. hashcat now prints the stored line, quoted for the shell, and the user runs it. On Linux and macOS, `restore_shell_quote ()` in `src/restore.c` wrapped each argument in single quotes and left any backslash inside them. That is correct for sh, bash and dash, where nothing is special between single quotes. fish is different. Inside single quotes it still reads `\'` and `\\` as escapes, so an argument that ends in a backslash eats its own closing quote, and the next argument from the file is read by fish as shell syntax. The stored working directory went through the same function, so the printed `cd` line had the same problem.

On Windows the arguments were wrapped in double quotes for cmd.exe, and `restore_str_is_pasteable ()` refused to print a line only when it held `%`, `!` or `"`. PowerShell also expands `$(...)` and treats the backtick as an escape inside double quotes, so a line that was safe for cmd.exe was not safe for PowerShell. The advisory lists the exact conditions on Windows. One of them is that a line starting with the quoted full path of `hashcat.exe` is a parse error in PowerShell, so the stored `cd` line is the more direct route there.

**Empty rule in the debug file.** A rule line made only of spaces compiles to a rule with no command, because a space lowers the command count in `src/rp.c` and nothing rejects a rule that ends up with zero commands. For such a rule `kernel_rule_to_cpu_rule ()` returns -1. `build_debugdata ()` in `src/outfile.c` used that value unchecked at both call sites. It wrote `debug_rule_buf[-1] = 0`, one byte below a stack array in `check_hash ()`, and passed -1 on as the rule length. `debugfile_write_append ()` takes the length as `u32`, so with `--debug-mode` 3, 4 or 5 it copied hashcat's own stack, heap and library addresses included, into the debug file. 8.0.0 then crashed. Earlier releases kept running with the same file contents. The unchecked use dates from 2017.

## Fix

Both are fixed in [`f162b4d`](https://github.com/hashcat/hashcat/commit/f162b4d4e6964334b6cedf59c7b188d93bd910d4), released in 8.1.0:

- Each backslash in an argument or in the stored directory is now written outside the single quotes as two backslashes. Every shell reads that as one backslash, and no quote is left for it to escape.
- On Windows, `$` and the backtick joined `%`, `!` and `"` as characters that make hashcat list the arguments instead of printing a line to paste.
- A rule that compiles to no commands is written to the debug file as `:`, the rule that leaves a word unchanged, so the length is never negative.

## What I took from it

- "Quoted for the shell" needs to say which shell. A rule that is correct for POSIX `sh` is not correct for every interactive shell a user may paste into. Keeping the characters with special meaning outside the quotes avoids having to know.
- A deny list of dangerous characters is tied to one interpreter. When the same line can land in cmd.exe or PowerShell, the list has to cover both, or the tool has to stop printing a line to paste.
- A function that can return -1 needs that case handled at every call site, especially when the value later becomes an unsigned length. The input that triggers it here is a rule line someone could also produce by editing a rule file by hand.

Thanks to the maintainers for fixing both reports in one commit with a clear message, and for publishing the advisories with credit alongside the 8.1.0 release.
