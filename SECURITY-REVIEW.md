# KVM Screen: first-pass security review

Scope: authentication, consent and the server-policy path in src/server/connection.rs and src/hbbs_http/sync.rs.
Not reviewed: libs/hbb_common (submodule, empty in this checkout), so the key exchange, encryption, config defaults and relay code are NOT covered.

## Good
- Password comparison is constant-time (verify_h1 uses constant_time_eq).
- Permanent password is stored salted and hashed. A legacy plaintext path exists for migration.
- Click approve-mode asks the local user before a session starts.
- Sessions are audited.

## High (fix before real machines)
1. Server can push permission settings. sync.rs only blocks endpoints, keys and credentials. It does not block access-mode, approve-mode, verification-method or the enable-* options (terminal, tunnel, remote-restart, clipboard, file-transfer, etc.). A compromised or misconfigured server could grant full control with no prompt.
   Proposed: block these from server push in KVM Screen, so only the local user sets them.
2. Logon-screen password (OPTION_ALLOW_LOGON_SCREEN_PASSWORD) lets a permanent password connect while the machine is at the login or lock screen. Proposed: off, and not settable from the server.
3. Approve-mode "Password" (and "Both" without a valid password) lets the password alone grant access with no prompt. Proposed: default to Click, and make this a deliberate local choice.

## Medium
4. Recent-session shortcut: after an accepted session, a reconnect within 30 seconds using the temporary password skips the prompt. The window is short, but it should be documented and tested.
5. Config defaults and the crypto layer live in hbb_common, which must be checked out and reviewed before release.

## Next steps
- Check out libs/hbb_common and review its key exchange, encryption and default options.
- Apply the three High fixes after you confirm them.
- Test on a Mac: prompt on connect, a denied connection, and a server push that tries to set access-mode=full.

## Status (commit 4291a38)
- [x] Fix 1, server push: access-mode, approve-mode, verification-method, enable-terminal, enable-tunnel, enable-remote-restart and allow-remote-config-modification are now blocked from server push. Test updated.
- [x] Fix 3, default approval: unset or unknown approve-mode now means Click (prompt). Password and Both must be set explicitly.
- [x] Fix 2, logon-screen password: checked. It only switches on from a build-time setting the server can't change, so it was already off. No change.
- [ ] Still to review: crypto and key exchange in libs/hbb_common, and the 30-second recent-session shortcut.
- Note: libs/hbb_common is now vendored in this repo (it was an empty, unregistered submodule). Its own licence file is kept.
