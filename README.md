# LiveContainer + SideStore troubleshooting

[日本語](README.ja.md) | [Recovery guide](docs/RECOVERY_GUIDE.md) | [Error catalog](docs/ERROR_CATALOG.md)

A public, independent case study of recovering LiveContainer + SideStore on an iPhone 15 Pro running iOS 27.2.1, using Windows 11 and iloader 2.4.3. The incident and follow-up occurred on 2026-12-11–12 (JST). It began with a GestaltX region-code change and expanded into recovery of expired or unusable sideloaded apps.

## December 12 follow-up: JIT-less recovery

The host recovered on Dec 11, but hosted apps still failed to launch the next morning. A newly created and activated SideStore development certificate, followed by the recommended resign/import flow, restored JIT-less diagnostics and hosted-app launching. Existing iloader certificate remained registered at the activation stage. See the [follow-up report](reports/jitless-certificate-recovery-2026-12-12.md), [Japanese detailed report](reports/jitless-certificate-recovery-2026-12-12.ja.md), and [JIT-less recovery guide](docs/JITLESS_RECOVERY.md).

## Outcome

- Standalone SideStore removed; the combined LiveContainer + SideStore host retained.
- Built-in SideStore remained functional; the operator reported successful manual and Shortcuts-driven refresh after deleting the obsolete standalone app record.
- Authentication, pairing, notification, and certificate failures were encountered during recovery.
- Locked-device scheduled refresh and operation beyond the original seven-day expiry were **not yet verified**.
- This is a single-device case, not an official fix or a controlled experiment.

## Documentation

| Document | Contents |
|---|---|
| [Environment](docs/ENVIRONMENT.md) | Device, builds, tools, limitations |
| [Timeline](docs/TIMELINE.md) | Observed events, failed attempts and interventions |
| [Error catalog](docs/ERROR_CATALOG.md) | Messages, evidence and possible remedies |
| [Recovery guide](docs/RECOVERY_GUIDE.md) | Conservative, staged recovery |
| [Architecture](docs/ARCHITECTURE.md) | Host versus standalone app records |
| [Automation](docs/AUTOMATION.md) | Shortcuts and validation |
| [GestaltX](docs/GESTALTX.md) | Initial task and backup caveats |
| [JIT-less certificate recovery](docs/JITLESS_RECOVERY.md) | Dec 12 recovery procedure |
| [Follow-up report](reports/jitless-certificate-recovery-2026-12-12.md) | Diagnostic evidence, unsuccessful attempts, successful recovery |
| [Verification](docs/VERIFICATION.md) | Observed vs unverified results |
| [References](docs/REFERENCES.md) | Official documentation and relevant reports |
| [Sanitized log](logs/coredata-release-track.txt) | Core Data exception excerpt |
| [Developer report](reports/coredata-release-track.md) | Proposed investigation, not submitted upstream |
| [Evidence index](screenshots/README.md) | Screenshot evidence transcriptions |
| [Security](SECURITY.md) | Privacy and handling rules |

## Key lesson

A combined app can manage a standalone app's stale database record without actually containing that standalone app as a second installed iOS app. Removing the obsolete record resolved the final reported refresh failure in this case. Do not delete the combined host as a troubleshooting shortcut.

No IPA, pairing file, original MobileGestalt plist, account export, signing key or unredacted identity is distributed. Product names belong to their respective owners. No affiliation with the upstream projects is implied.
