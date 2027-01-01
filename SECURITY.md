# Security Policy

## Supported Versions

This repository holds Cubric Studio 2.1.4, the legacy edition. **2.1.4 is not
supported and gets no security fixes.** Only the current, paid version of
Cubric Studio receives fixes: see [cubric.studio](https://cubric.studio).

| Version | Supported |
| --- | --- |
| Current version (2.2 and later, from Gumroad) | Yes |
| 2.1.4 and earlier (this repository) | No |

If you use 2.1.4, the safest choice is to update to the current version.

## Reporting A Vulnerability

For a security problem in the current version, email
contact@madponyinteractive.com. Reports about 2.1.4 alone will not be fixed.

Do not post exploit details, private tokens, credentials or user data in
public.

## How Your API Keys Are Protected in 2.1.4

This describes the code in this repository. 2.1.4 holds keys for DeepInfra,
RunPod and any AI provider you connect (OpenRouter, OpenAI or a custom
endpoint). The code is `main/secretsStore.js`.

- **Encrypted at rest**, with the operating system's secure storage (Electron
  `safeStorage`: DPAPI on Windows, the Keychain on macOS, the keyring on Linux).
  On a Linux machine with no keyring, a weaker AES-256-GCM fallback is used.
  Keys are never stored as plain text.
- **Write-only from the app's screens.** The interface can save, test or clear
  a key; no channel reads one back, so a saved key is never shown again. Outside
  agents connected over MCP cannot read keys either.
- **Never in your files.** Keys are not written to project files, browser
  storage, logs or bug reports, and logs and bug reports are scrubbed of tokens
  (`routes/secretRedaction.js`) as a second guard.
- **Sent only to their own service.** Each key goes only to the provider it
  belongs to. There is no Cubric account, server or sync that holds keys.

Every time the current app goes online is listed on the
[privacy page](https://cubric.studio/privacy/).

## Verifying A 2.1.4 Download

Download 2.1.4 only from its
[GitHub release](https://github.com/MadPonyInteractive/Cubric-Studio/releases/tag/v2.1.4).
Each file's SHA-256 is shown next to it on the release page. Every program in
the Windows download is signed by Mad Pony Interactive.
