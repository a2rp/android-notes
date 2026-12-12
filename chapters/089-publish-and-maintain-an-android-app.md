# Chapter 089 - Publish and Maintain an Android App

Publishing is the start of maintenance, not the end of development. A healthy release process collects useful quality signals, responds to user feedback, and ships safe updates.

## Prepare store listing and release

Write a clear title, description, screenshots, and privacy disclosures that match the app's actual behavior. Complete required content ratings and data-safety declarations accurately. Do not claim features or privacy guarantees that the app does not provide.

Choose a release track or staged rollout when available. A gradual rollout limits how many users receive a new version initially and gives the team time to detect regressions.

## Monitor after release

Watch crash rates, startup performance, ANRs, reviews, and support reports. Group issues by version, device, and app flow while protecting user privacy. A rise in one metric can signal a regression even when the app appears to install successfully.

## Plan updates

- Use a higher version code for each release.
- Keep database migrations backward-safe for the upgrade paths you support.
- Communicate meaningful changes in release notes.
- Roll back or halt a rollout when a serious regression appears.
- Keep dependencies and target platform behavior maintained.
- Respond to security reports through a clear process.

## User data and support

Provide a way to contact support and explain how users can manage or delete their data. Handle account deletion and data removal according to the app's promises and applicable requirements. Avoid asking users to send secrets or sensitive records in support messages.

## Questions with answers

1. **Why use a staged rollout?** It limits early exposure while the release is monitored.
2. **What does a sudden ANR increase suggest?** The app may be blocking critical threads or otherwise failing to respond.
3. **Can a release be considered done once it is uploaded?** No. Monitor behavior and maintain the app after launch.
4. **What happens to an existing local database after an app update?** It must be upgraded safely through tested migrations.
5. **Should store privacy disclosures match only the README?** They must match the app's real data collection and sharing behavior.

## Solved exercises

1. **Crash rate doubles after a rollout begins.** Pause or halt the rollout, investigate the affected version and devices, then prepare a verified fix.
2. **A store description promises offline mode but the app has none.** Correct the description or implement and test the feature before making the claim.
3. **Users cannot find how to delete their account.** Add a clear in-app or support path consistent with the app's data policy.
4. **A database migration caused lost notes in production.** Stop further rollout if possible, assess recovery options, add a regression migration test, and release a data-preserving fix.

## Solved coding challenge: release health summary

```kotlin
data class ReleaseMetrics(
    val crashFreeUsersPercent: Double,
    val anrRatePercent: Double,
    val severeOpenIssues: Int
)

enum class RolloutDecision { CONTINUE, PAUSE_AND_REVIEW }

fun rolloutDecision(metrics: ReleaseMetrics): RolloutDecision =
    if (metrics.crashFreeUsersPercent < 99.0 ||
        metrics.anrRatePercent > 0.5 ||
        metrics.severeOpenIssues > 0) {
        RolloutDecision.PAUSE_AND_REVIEW
    } else {
        RolloutDecision.CONTINUE
    }
```

The thresholds here are illustrative, not universal targets. Teams should define service-level goals appropriate to their app and interpret metrics with sample size and user impact in mind.

## Chapter recap

Publish accurately, roll out carefully, monitor quality, and keep supporting the app. Safe upgrades, user data handling, and timely maintenance are part of release engineering.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
