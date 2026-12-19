# Security Research

Vulnerability reports I have made to open source projects, and the fixes that came out of them.

Reports go to the maintainers privately first, through GitHub private vulnerability reporting or the channel named in the project's SECURITY.md. An advisory is listed here only after the maintainers have published it. Recent reports also came with a proposed patch in the advisory's temporary private fork.

Contact: kasparovabi@gmail.com

## Disclosures

| Date | Vendor / Product | Severity | Title | Status |
|---|---|---|---|---|
| 2026-12-07 | libracoder / Kiri | CVSS 3.1 Medium | [The guest DNS resolver forwarded names out of --internal networks and answered other networks on their gateways](2026-12-kiri-dns-network-isolation.md) | Fixed in 0.3.0 ([GHSA-7x2g-c7pw-mpc6](https://github.com/libracoder/kiri/security/advisories/GHSA-7x2g-c7pw-mpc6)) |
| 2026-11-30 | hashcat / hashcat | CVSS 3.1 High | [The --restore line could break its quoting in fish and PowerShell, and an empty rule leaked stack into the debug file](2026-11-hashcat-restore-quoting-and-debug-rule.md) | Fixed in 8.1.0 ([GHSA-26fr-2x73-c3wr](https://github.com/hashcat/hashcat/security/advisories/GHSA-26fr-2x73-c3wr), [GHSA-5jmc-75x6-p4g2](https://github.com/hashcat/hashcat/security/advisories/GHSA-5jmc-75x6-p4g2)) |
| 2026-11-23 | AvaloniaUI / Avalonia | CVSS 3.1 Low | [A CF_DIB from the clipboard or a drop could make GDI read outside the buffer on Windows](2026-11-avalonia-cf-dib-clipboard-read.md) | Fixed in Avalonia.Win32 11.3.23 and 12.1.6 ([GHSA-x3fw-83fm-ggpp](https://github.com/AvaloniaUI/Avalonia/security/advisories/GHSA-x3fw-83fm-ggpp)) |
| 2026-11-16 | polterguy / Magic | CVSS 3.1 High | [The emailed sign in link took its domain from the Origin header, so a root session token could go to an attacker's site](2026-11-magic-reset-link-origin.md) | Fixed in v24.4.23 ([GHSA-5rxf-pwv4-5fm9](https://github.com/polterguy/magic/security/advisories/GHSA-5rxf-pwv4-5fm9)) |
| 2026-11-09 | pbatard / Rufus | CVSS 3.1 Medium | [Two heap writes from line handling, in md5sum.txt from an ISO and in the downloaded sbat_level.txt](2026-11-rufus-md5sum-and-sbat-heap-writes.md) | Fixed for 4.16 ([GHSA-877g-r8h5-fq8p](https://github.com/pbatard/rufus/security/advisories/GHSA-877g-r8h5-fq8p), [GHSA-hcpc-vq8c-923h](https://github.com/pbatard/rufus/security/advisories/GHSA-hcpc-vq8c-923h)) |
| 2026-10-31 | yvgude / lean-ctx | CVSS 3.1 High | [Project-local provider configs skipped Workspace Trust and could send environment secrets to a repository-chosen URL](2026-10-lean-ctx-project-providers-trust.md) | Fixed in 3.12.0 ([GHSA-rrww-7924-w72f](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-rrww-7924-w72f)) |
| 2026-10-31 | yvgude / lean-ctx | CVSS 3.1 Medium | [The proxy accepted any provider key header on routes where it holds the upstream credential](2026-10-lean-ctx-proxy-gateway-key.md) | Fixed in 3.12.0 ([GHSA-53h5-q4m8-vg3x](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-53h5-q4m8-vg3x)) |
| 2026-10-31 | yvgude / lean-ctx | CVSS 3.1 Medium | [The ctx_proof filename was not confined, so exports could be written outside the path jail](2026-10-lean-ctx-proof-path-jail.md) | Fixed in 3.12.0 ([GHSA-pv78-9chr-hj3c](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-pv78-9chr-hj3c)) |
| 2026-10-31 | yvgude / lean-ctx | CVSS 3.1 Low | [An untrusted project .lean-ctx.toml could still extend write_allow_paths](2026-10-lean-ctx-write-allow-paths-trust.md) | Fixed in 3.12.0 ([GHSA-79fg-7cj5-4xmm](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-79fg-7cj5-4xmm)) |
| 2026-10-27 | GuyMannDude / mnemo-cortex | CVSS 3.1 High | [A wildcard CORS default opened the unauthenticated loopback API to web pages](2026-10-mnemo-cortex-cors-loopback.md) | Fixed in 4.27.0 ([GHSA-682p-grrx-wrwg](https://github.com/GuyMannDude/mnemo-cortex/security/advisories/GHSA-682p-grrx-wrwg)) |
| 2026-10-27 | devantler-tech / KSail | CVSS 3.1 Medium | [The local web UI checked Host only on writes, so a rebinding page could read cluster Secrets](2026-10-ksail-webui-dns-rebinding.md) | Fixed in 7.203.23 ([GHSA-g57x-rm7r-hf26](https://github.com/devantler-tech/ksail/security/advisories/GHSA-g57x-rm7r-hf26)) |
| 2026-10-27 | embedded-society / altium-designer-mcp | CVSS 3.1 Medium | [Count fields from a library file sized allocations, and a failed allocation aborts the server](2026-10-altium-designer-mcp-unbounded-allocation.md) | Fixed in 1.2.1 ([GHSA-p2qw-h8m7-5x69](https://github.com/embedded-society/altium-designer-mcp/security/advisories/GHSA-p2qw-h8m7-5x69)) |
| 2026-10-27 | SylphxAI / anymd (pdf-reader-mcp) | Medium | [The documented --allow-dir restriction was not implemented in the Rust server](2026-09-anymd-allow-dir-not-implemented.md) | Fixed in @sylphx/citra 5.0.2 ([GHSA-qr3f-g5wf-225w](https://github.com/SylphxAI/anymd/security/advisories/GHSA-qr3f-g5wf-225w)) |
| 2026-10-27 | Kronova Intelligent Systems / asset-intel-orchestration-engine | CVSS 3.1 High | [An RLS policy with USING (true) let the anon role read every profile](2026-09-kronova-profiles-rls.md) | No patched version listed ([GHSA-8h52-3cfj-cmrw](https://github.com/Kronova-Intelligent-Systems/asset-intel-orchestration-engine/security/advisories/GHSA-8h52-3cfj-cmrw)) |
| 2026-10-26 | clidey / WhoDB | CVSS 3.1 Medium | [SELECT ... INTO passed the read-only and write-approval gates](2026-09-whodb-select-into.md) | Fixed in 0.134.0 ([GHSA-pvf2-6h4x-r24j](https://github.com/clidey/whodb/security/advisories/GHSA-pvf2-6h4x-r24j)) |
| 2026-04-29 | BasedHardware / Omi | CVSS 10.0 (Critical) | [Seventeen Vulnerabilities in Omi, Fourteen Days of Silence](2026-04-omi-disclosure.md) | Mostly fixed as of 2026-08-10; OMI-15 open ([update](2026-04-omi-disclosure.md#update--august-10-2026-day-117)) |

<!-- ADVISORIES:BASLA -->
## Published GitHub Security Advisories

Advisories published by the maintainers, with reporter credit accepted. Reports still in private triage are not listed here.

| Published | Repository | Severity | Summary | Advisory | CVE |
|---|---|---|---|---|---|
| 2026-12-18 | [AvaloniaUI/Avalonia](https://github.com/AvaloniaUI/Avalonia) | Medium | Avalonia.Browser launcher runs javascript: URIs in the app's origin | [GHSA-mw7g-69rw-4282](https://github.com/AvaloniaUI/Avalonia/security/advisories/GHSA-mw7g-69rw-4282) |  |
| 2026-12-18 | [jundot/omlx](https://github.com/jundot/omlx) | High | Any web page can claim the first admin API key of a default oMLX server | [GHSA-fg8r-qhxx-w47c](https://github.com/jundot/omlx/security/advisories/GHSA-fg8r-qhxx-w47c) |  |
| 2026-12-17 | [stabgan/openrouter-mcp-multimodal](https://github.com/stabgan/openrouter-mcp-multimodal) | Medium | Path traversal via job_id in get_chat_completion_status reads files outside job sandbox | [GHSA-cc4g-q6g3-6549](https://github.com/stabgan/openrouter-mcp-multimodal/security/advisories/GHSA-cc4g-q6g3-6549) |  |
| 2026-12-14 | [weave-os/router](https://github.com/weave-os/router) | Medium | Installer endpoint trust check (GHSA-w82m-mh93-g7jx fix) is bypassed on case-insensitive filesystems when the repo tracks .claude/Settings.json | [GHSA-69vw-hhgf-j4cv](https://github.com/weave-os/router/security/advisories/GHSA-69vw-hhgf-j4cv) |  |
| 2026-12-04 | [libracoder/kiri](https://github.com/libracoder/kiri) | Medium | Network isolation leaks through DNS: --internal containers get names forwarded out, and other networks' names resolve through their gateway resolver | [GHSA-7x2g-c7pw-mpc6](https://github.com/libracoder/kiri/security/advisories/GHSA-7x2g-c7pw-mpc6) |  |
| 2026-12-04 | [libracoder/kiri](https://github.com/libracoder/kiri) | Low | A container's dev.kiri.domain label can take over another container's *.kiri.localhost address in the router | [GHSA-875x-428w-x82p](https://github.com/libracoder/kiri/security/advisories/GHSA-875x-428w-x82p) |  |
| 2026-12-01 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Medium | Intercept rules on a deferred custom tool or MCP tool never apply, because the ExecuteExtraTool call is matched on the wrapper name only | [GHSA-f7fv-h52r-8xj6](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-f7fv-h52r-8xj6) |  |
| 2026-11-30 | [electron/electron](https://github.com/electron/electron) | Medium | ASAR integrity validation can be bypassed on macOS | [GHSA-296p-m29w-w257](https://github.com/electron/electron/security/advisories/GHSA-296p-m29w-w257) | CVE-2026-154811 |
| 2026-11-30 | [hashcat/hashcat](https://github.com/hashcat/hashcat) | Low | Rule line with no command makes --debug-mode write stack memory into the debug file and crash | [GHSA-5jmc-75x6-p4g2](https://github.com/hashcat/hashcat/security/advisories/GHSA-5jmc-75x6-p4g2) |  |
| 2026-11-30 | [hashcat/hashcat](https://github.com/hashcat/hashcat) | High | The --restore command line can still break out of its quoting in fish and PowerShell (bypass of CVE-2026-68766 fix) | [GHSA-26fr-2x73-c3wr](https://github.com/hashcat/hashcat/security/advisories/GHSA-26fr-2x73-c3wr) |  |
| 2026-11-24 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | Medium | Array-shaped run state bypasses the app:/user: scope filter from GHSA-chx5-hp6j-gv92 when allow_scoped_state_keys is enabled | [GHSA-4mp8-xf4q-8m7h](https://github.com/ag-ui-protocol/ag-ui/security/advisories/GHSA-4mp8-xf4q-8m7h) |  |
| 2026-11-15 | [polterguy/magic](https://github.com/polterguy/magic) | High | Sign in link emailed by send-reset-password-link is built from the client supplied Origin header, leaking a root session token to an attacker chosen domain | [GHSA-5rxf-pwv4-5fm9](https://github.com/polterguy/magic/security/advisories/GHSA-5rxf-pwv4-5fm9) |  |
| 2026-11-14 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | High | Rule-file backups (init --agent, doctor --fix, uninstall) and the ctx_patch replace_symbol temp file follow symlinks out of a cloned repository in 3.12.4 and earlier | [GHSA-x992-2945-crwx](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-x992-2945-crwx) |  |
| 2026-11-13 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | High | ctx_compress_memory and ctx_pack bundle still follow a symlink in a cloned repository out of the project in 3.12.3 | [GHSA-mq5c-rjv9-2fc3](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-mq5c-rjv9-2fc3) |  |
| 2026-11-11 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | High | Symlinks in a cloned repository still carry ctx_package, ctx_proof and OKF export writes out of the project in 3.12.2 | [GHSA-3w2f-2427-9258](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-3w2f-2427-9258) |  |
| 2026-11-10 | [AvaloniaUI/Avalonia](https://github.com/AvaloniaUI/Avalonia) | Low | Out-of-bounds read of process memory when reading a CF_DIB bitmap from the clipboard or a drop on Windows | [GHSA-x3fw-83fm-ggpp](https://github.com/AvaloniaUI/Avalonia/security/advisories/GHSA-x3fw-83fm-ggpp) |  |
| 2026-11-05 | [AmrDab/clawdcursor](https://github.com/AmrDab/clawdcursor) | Medium | SafetyLayer keyboard gate is bypassed by the agent loop's own tool name, and by whitespace in a sequence | [GHSA-35pc-g74h-p476](https://github.com/AmrDab/clawdcursor/security/advisories/GHSA-35pc-g74h-p476) |  |
| 2026-11-05 | [pbatard/rufus](https://github.com/pbatard/rufus) | Medium | Heap buffer overflow in UpdateMD5Sum() from a short md5sum.txt line in an ISO | [GHSA-877g-r8h5-fq8p](https://github.com/pbatard/rufus/security/advisories/GHSA-877g-r8h5-fq8p) |  |
| 2026-11-05 | [pbatard/rufus](https://github.com/pbatard/rufus) | Medium | Heap buffer overflow in GetSbatEntries() when the downloaded sbat_level.txt uses CR line endings | [GHSA-hcpc-vq8c-923h](https://github.com/pbatard/rufus/security/advisories/GHSA-hcpc-vq8c-923h) |  |
| 2026-11-05 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | Medium | ctx_package save and ctx_pack export write outside the project jail in the default configuration | [GHSA-483j-9vcj-2gxx](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-483j-9vcj-2gxx) |  |
| 2026-10-29 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | High | Project-local provider configs bypass workspace trust and send environment secrets to a repository-chosen URL | [GHSA-rrww-7924-w72f](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-rrww-7924-w72f) |  |
| 2026-10-29 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | Low | Untrusted project .lean-ctx.toml can still extend write_allow_paths, widening ctx_shell write targets | [GHSA-79fg-7cj5-4xmm](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-79fg-7cj5-4xmm) |  |
| 2026-10-29 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | Medium | ctx_proof filename is not confined, allowing file creation and overwrite outside the path jail | [GHSA-pv78-9chr-hj3c](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-pv78-9chr-hj3c) |  |
| 2026-10-29 | [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | Medium | Proxy accepts any provider key header on gateway-credential routes, letting local users use the operator's upstream credential without the lean-ctx token | [GHSA-53h5-q4m8-vg3x](https://github.com/yvgude/lean-ctx/security/advisories/GHSA-53h5-q4m8-vg3x) |  |
| 2026-10-19 | [GuyMannDude/mnemo-cortex](https://github.com/GuyMannDude/mnemo-cortex) | High | Default CORS allow_origins wildcard on unauthenticated loopback server allows cross-origin data exfiltration and state mutation | [GHSA-682p-grrx-wrwg](https://github.com/GuyMannDude/mnemo-cortex/security/advisories/GHSA-682p-grrx-wrwg) |  |
| 2026-10-17 | [devantler-tech/ksail](https://github.com/devantler-tech/ksail) | Medium | Local web UI accepts read requests from any Host, letting a DNS rebinding page read cluster Secrets | [GHSA-g57x-rm7r-hf26](https://github.com/devantler-tech/ksail/security/advisories/GHSA-g57x-rm7r-hf26) |  |
| 2026-10-09 | [embedded-society/altium-designer-mcp](https://github.com/embedded-society/altium-designer-mcp) | Medium | Unbounded allocation from attacker-controlled count fields in the Altium library parsers aborts the MCP server (DoS) | [GHSA-p2qw-h8m7-5x69](https://github.com/embedded-society/altium-designer-mcp/security/advisories/GHSA-p2qw-h8m7-5x69) |  |
| 2026-09-30 | [clidey/whodb](https://github.com/clidey/whodb) | Medium | Read-only mode and the write-approval gate are bypassed by SELECT ... INTO | [GHSA-pvf2-6h4x-r24j](https://github.com/clidey/whodb/security/advisories/GHSA-pvf2-6h4x-r24j) |  |
| 2026-09-20 | [SylphxAI/anymd](https://github.com/SylphxAI/anymd) | Medium | Documented --allow-dir / MCP_PDF_ALLOWED_DIRS filesystem allowlist is not implemented in the pure-Rust server | [GHSA-qr3f-g5wf-225w](https://github.com/SylphxAI/anymd/security/advisories/GHSA-qr3f-g5wf-225w) |  |
| 2026-09-17 | [Kronova-Intelligent-Systems/asset-intel-orchestration-engine](https://github.com/Kronova-Intelligent-Systems/asset-intel-orchestration-engine) | High | RLS policy on public.profiles grants the anon role unrestricted read, exposing user email | [GHSA-8h52-3cfj-cmrw](https://github.com/Kronova-Intelligent-Systems/asset-intel-orchestration-engine/security/advisories/GHSA-8h52-3cfj-cmrw) |  |

30 advisories, 1 with a CVE ID.

Last synced: 2026-12-19
<!-- ADVISORIES:BITIR -->

<!-- MERGED:BASLA -->
## Merged fixes in other projects

Pull requests merged by the maintainers of the projects below.

| Merged | Repository | Change |
|---|---|---|
| 2026-12-18 | [7h30th3r0n3/Raspyjack](https://github.com/7h30th3r0n3/Raspyjack) | [fix(responder): use shlex.quote in Icmp-Redirect.py (pipes is gone in Python 3.13)](https://github.com/7h30th3r0n3/Raspyjack/pull/125) |
| 2026-12-13 | [erlyaws/yaws](https://github.com/erlyaws/yaws) | [www/cgi-bin/foo.py: remove unused cgi import](https://github.com/erlyaws/yaws/pull/516) |
| 2026-12-11 | [nanomq/nanomq](https://github.com/nanomq/nanomq) | [test: drop unused cgi and re.T imports from tls_v5_test.py](https://github.com/nanomq/nanomq/pull/2516) |
| 2026-12-07 | [Jittor/jittor](https://github.com/Jittor/jittor) | [test: remove unused cgi import from test_unique.py](https://github.com/Jittor/jittor/pull/18499) |
| 2026-12-05 | [mph-/lcapy](https://github.com/mph-/lcapy) | [Replace imghdr in doc/gallery.py so it runs on Python 3.13](https://github.com/mph-/lcapy/pull/174) |
| 2026-11-24 | [Eudorajab1/jasmin_smsc_gui](https://github.com/Eudorajab1/jasmin_smsc_gui) | [README: install standard-telnetlib on Python 3.13](https://github.com/Eudorajab1/jasmin_smsc_gui/pull/11) |
| 2026-11-23 | [Thomas-Baeckeroot/susanoo_WeatherStation](https://github.com/Thomas-Baeckeroot/susanoo_WeatherStation) | [Install legacy-cgi so the web server starts on Python 3.13](https://github.com/Thomas-Baeckeroot/susanoo_WeatherStation/pull/3) |
| 2026-11-23 | [encode/django-rest-framework](https://github.com/encode/django-rest-framework) | [Return a 400 for JSON nested past the recursion limit](https://github.com/encode/django-rest-framework/pull/10114) |
| 2026-11-20 | [libmapper/webmapper](https://github.com/libmapper/webmapper) | [Keep webmapper importable on Python 3.13 (cgi removed)](https://github.com/libmapper/webmapper/pull/49) |
| 2026-11-16 | [WorldVistA/VistA](https://github.com/WorldVistA/VistA) | [Dox: drop unused cgi imports, removed in Python 3.13](https://github.com/WorldVistA/VistA/pull/303) |
| 2026-11-15 | [cmj/twitter-tools](https://github.com/cmj/twitter-tools) | [tw2rss: read the query string without cgi, removed in Python 3.13](https://github.com/cmj/twitter-tools/pull/6) |
| 2026-11-09 | [hashcat/hashcat](https://github.com/hashcat/hashcat) | [Read the attack's highest position under its lock in the brain server](https://github.com/hashcat/hashcat/pull/5085) |
| 2026-11-09 | [hashcat/hashcat](https://github.com/hashcat/hashcat) | [Rebuild a slow hash's ruled plain with apply_rules () in build_plain ()](https://github.com/hashcat/hashcat/pull/5087) |
| 2026-11-04 | [YuvrajSingh-mist/Paper-Replications-and-Experiments](https://github.com/YuvrajSingh-mist/Paper-Replications-and-Experiments) | [Drop unused uu import from dpo_train.py (removed in Python 3.13)](https://github.com/YuvrajSingh-mist/Paper-Replications-and-Experiments/pull/3) |
| 2026-10-31 | [composer-unused/composer-unused](https://github.com/composer-unused/composer-unused) | [chore(ci): build the phar without dev dependencies](https://github.com/composer-unused/composer-unused/pull/751) |
| 2026-10-26 | [NaomiProject/Naomi](https://github.com/NaomiProject/Naomi) | [Use shlex.quote instead of the removed pipes module in TTS plugins](https://github.com/NaomiProject/Naomi/pull/447) |
| 2026-10-21 | [botbahlul/PyAutoSRT](https://github.com/botbahlul/PyAutoSRT) | [Add audioop-lts for Python 3.13 and newer](https://github.com/botbahlul/PyAutoSRT/pull/14) |
| 2026-10-14 | [jpfielding/dicos.rs](https://github.com/jpfielding/dicos.rs) | [Replace retired model id in rust-expert agent frontmatter](https://github.com/jpfielding/dicos.rs/pull/18) |
| 2026-10-13 | [kwaroran/Risuai](https://github.com/kwaroran/Risuai) | [Resolve prefillsupported from the model flag for native Claude entries](https://github.com/kwaroran/Risuai/pull/1612) |
| 2026-10-12 | [opensvc/opensvc](https://github.com/opensvc/opensvc) | [sanswitch/brocade: import telnetlib only in the telnet helper (Python 3.13)](https://github.com/opensvc/opensvc/pull/748) |
| 2026-10-06 | [sokonalysis/sokonalysis](https://github.com/sokonalysis/sokonalysis) | [Remove unused spwd import for Python 3.13](https://github.com/sokonalysis/sokonalysis/pull/15) |
| 2026-10-05 | [shengqh/ngsperl](https://github.com/shengqh/ngsperl) | [Remove unused asyncore imports so the lib scripts run on Python 3.12+](https://github.com/shengqh/ngsperl/pull/3) |
| 2026-10-03 | [GreengageDB/greengage](https://github.com/GreengageDB/greengage) | [Replace removed pipes module with shlex and subprocess for Python 3.13](https://github.com/GreengageDB/greengage/pull/615) |
| 2026-10-02 | [YoushanLiu/ANCC](https://github.com/YoushanLiu/ANCC) | [Drop unused xdrlib import so makePZfiles scripts run on Python 3.13](https://github.com/YoushanLiu/ANCC/pull/7) |
| 2026-09-26 | [edspencer/herdctl](https://github.com/edspencer/herdctl) | [docs: replace retired Claude 4 model ids in configuration examples](https://github.com/edspencer/herdctl/pull/465) |
| 2026-09-26 | [ruvnet/RuVector](https://github.com/ruvnet/RuVector) | [Replace retired Claude model ids in rvagent defaults and demo scripts](https://github.com/ruvnet/RuVector/pull/997) |
| 2026-09-26 | [akkana/scripts](https://github.com/akkana/scripts) | [hypermoon: drop the cgi import removed in Python 3.13](https://github.com/akkana/scripts/pull/32) |
| 2026-09-23 | [apache/hamilton](https://github.com/apache/hamilton) | [Update retired Claude model id in the hamilton-llm skill](https://github.com/apache/hamilton/pull/1690) |
| 2026-09-18 | [langchain-ai/memory-agent-js](https://github.com/langchain-ai/memory-agent-js) | [Update retired default model id claude-3-5-sonnet-20240620](https://github.com/langchain-ai/memory-agent-js/pull/33) |
| 2026-09-18 | [pr-pm/prpm](https://github.com/pr-pm/prpm) | [Replace retired Claude model ids in commands, skills and converter docs](https://github.com/pr-pm/prpm/pull/274) |
| 2026-09-15 | [acodercat/cave-agent](https://github.com/acodercat/cave-agent) | [docs: replace retired claude-3-sonnet-20240229 in the LiteLLM README example](https://github.com/acodercat/cave-agent/pull/28) |
| 2026-09-10 | [kayba-ai/agentic-context-engine](https://github.com/kayba-ai/agentic-context-engine) | [Replace retired Claude model ids and stop sending a rejected temperature](https://github.com/kayba-ai/agentic-context-engine/pull/141) |
| 2026-09-08 | [alinaqi/maggy](https://github.com/alinaqi/maggy) | [Replace a retired Claude model id in four skill examples](https://github.com/alinaqi/maggy/pull/54) |
| 2026-09-04 | [neuron-core/neuron-ai](https://github.com/neuron-core/neuron-ai) | [Replace retired claude-3-5-sonnet-20241022 in two skill files](https://github.com/neuron-core/neuron-ai/pull/646) |
| 2026-09-01 | [anton-abyzov/specweave](https://github.com/anton-abyzov/specweave) | [Replace retired Claude model id in the translation hooks](https://github.com/anton-abyzov/specweave/pull/1924) |
| 2026-08-31 | [kwaroran/Risuai](https://github.com/kwaroran/Risuai) | [Update retired Claude model ids in onboarding and preset defaults](https://github.com/kwaroran/Risuai/pull/1596) |
| 2026-08-24 | [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | [Update retired model id in the issue-triage example workflow](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/pull/67) |
| 2026-08-24 | [dorukozerr/kisuke.vim](https://github.com/dorukozerr/kisuke.vim) | [Replace retired Claude model ids in the Anthropic model list](https://github.com/dorukozerr/kisuke.vim/pull/15) |
| 2026-08-23 | [meyusufdemirci/iMenu-MacOS](https://github.com/meyusufdemirci/iMenu-MacOS) | [Let the menu bar settle at each edge of the synthesized drag](https://github.com/meyusufdemirci/iMenu-MacOS/pull/1) |
| 2026-08-20 | [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) | [Update the retired model id in the create-command example](https://github.com/NeoLabHQ/context-engineering-kit/pull/105) |
| 2026-08-20 | [TanStack/ai](https://github.com/TanStack/ai) | [Update retired Claude model ids in code-mode-snippets and ai-solid](https://github.com/TanStack/ai/pull/1165) |
| 2026-08-19 | [posit-dev/pointblank](https://github.com/posit-dev/pointblank) | [Update retired Anthropic model ids in the skills docs](https://github.com/posit-dev/pointblank/pull/423) |
| 2026-08-16 | [athola/claude-night-market](https://github.com/athola/claude-night-market) | [docs: update retired model id in the SDK integration example](https://github.com/athola/claude-night-market/pull/659) |
| 2026-08-10 | [enuno/unifi-mcp-server](https://github.com/enuno/unifi-mcp-server) | [chore: update retired Claude model ids in workflows and mcp-builder skill](https://github.com/enuno/unifi-mcp-server/pull/111) |
| 2026-08-09 | [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) | [chore: update retired Claude model ids in server.json and review workflow](https://github.com/vitali87/code-graph-rag/pull/1067) |
| 2026-08-04 | [mengxi-ream/read-frog](https://github.com/mengxi-ream/read-frog) | [docs: update retired Claude model ids in add-provider command](https://github.com/mengxi-ream/read-frog/pull/2035) |
| 2026-08-04 | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | [Update retired model ids in settings components and docs](https://github.com/davila7/claude-code-templates/pull/771) |
| 2026-08-02 | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | [Update retired Sonnet 4 model id in pipeline template](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/pull/115) |
| 2026-08-02 | [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) | [Replace retired Claude model id in the two AI review skills](https://github.com/rmyndharis/antigravity-skills/pull/10) |
<!-- MERGED:BITIR -->

## Detection rules

Detection rules derived from these advisories are in [kasparovabi/semgrep-rules](https://github.com/kasparovabi/semgrep-rules). Each bug class has Semgrep rules, positive and negative test cases, and a short guide on how to protect your own code.

## Provenance

For the Omi disclosure, a separate page documents the full timeline with checkable artifacts: who reported what, when, and what the vendor's own commit history says about where the fix came from. Every claim there can be reproduced with a `git log` command.

- [Omi disclosure: provenance and timeline](omi-provenance.md)

## Methodology

Each writeup in this repository is published after:

1. A private report through the vendor's preferred coordinated-disclosure channel (typically GitHub Security Advisories).
2. A reasonable window for the vendor to acknowledge, triage, and patch.
3. A public-disclosure date communicated to the vendor in advance.

Where the vendor refuses to act, the disclosure window is shortened in proportion to the vendor's behavior, the public exposure of the affected code paths, and the regulatory clocks that may apply to affected users (HIPAA, GDPR, SOC 2 audit obligations).

No proof-of-concept exploit code is published in this repository. Technical detail is sufficient to reproduce findings against the source code; no payload, weaponized scanner, or live-target tooling is included.

## Contact

- GitHub: [@kasparovabi](https://github.com/kasparovabi)
- Email: kasparovabi@gmail.com
- For security reports about my own code, please open a private GitHub Security Advisory on the relevant repository.
