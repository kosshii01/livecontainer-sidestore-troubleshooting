# Developer report: cross-context releaseTrack relationship

Status: draft for local publication only; not filed upstream. See [log](../logs/coredata-release-track.txt).

## Environment
iPhone15 Pro; iOS 27.2.1; LC 3.8.15-Release main/5e25b29; embedded SS 0.7.0-20261107.512+044bd72a. The InstalledApp record was for a standalone SideStore with older version 0.7.0-20260911.328+6032424a.

## Observed
During troubleshooting a missing certificate error for the standalone record, a Core Data exception reported an attempted relationship assignment between InstalledApp and ReleaseTrack objects in different contexts. Source releaseTrack was nil; target track was alpha; source certificate serial was nil even though status was valid. The exact tapping sequence immediately before the exception was not recorded.

## Expected
An operation that associates a release channel with an existing app should not assign managed objects across distinct contexts or crash. If a target has no available bundle/certificate, return a recoverable error and leave unrelated records intact.

## Candidate investigation (not a confirmed patch)
Inspect the code that assigns InstalledApp.releaseTrack in refresh/reinstall/channel-selection flows. Check that the destination object is resolved in the same NSManagedObjectContext, using a stable object ID where appropriate, and that the work is performed on the owning queue. Test migration from a standalone record to combined host, missing certificate and deleted app states. No source inspection or reproduction was performed.

## Suggested reproduction (unverified)
1. Use a test device with standalone and combined installations, matching the builds above if available.
2. Introduce or migrate an old standalone record using normal supported operations.
3. Exercise source reinstall/release track selection for that record while certificate lookup fails.
4. Capture exception and managed-object context identities using debug instrumentation.

Do not attempt on a primary device without backup. The case involved multiple interventions; this sequence is a hypothesis, not a verified reproduction.

日本語：releaseTrack関連付け時の異なるCore Dataコンテキストを調査候補とする。データベース全体の破損を断定しない。実際の修正や再現試験は未実施。
