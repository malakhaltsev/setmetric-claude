# SetMetric

Look up what you actually lifted, compare sessions, and save your next workout from a Claude conversation. Open the plan on your iPhone after SetMetric syncs.

## Connect your account

1. On your iPhone, sign in to SetMetric with Apple and enable server sync for the workouts you want to use. You need an active SetMetric subscription or eligible trial.
2. In the plugin’s **Connectors** tab in Claude, add or connect **SetMetric**. If your organization manages connectors, an administrator may need to enable it first.
3. Sign in with the same Apple account and review the permissions. Allow access only if you want Claude to use the listed data and actions.

## Try it

- “Show my last three saved SetMetric workouts. Which ones did I finish?”
- “Compare my best recorded barbell bench press weight by session over the past 90 days.”
- “Save a SetMetric workout for tomorrow called Push-Up Practice with three sets of eight unweighted push-ups. Reopen it and check the targets.”

Saving adds a planned workout. Review its date, exercises, and targets on your iPhone before training. The connector cannot start, change, complete, or delete an existing workout.

## Data and access

Claude can search the exercise catalog, read synced workout details and progress, and save plans with your permission. Local-only workouts, Apple Health measurements, calorie estimates, and raw Watch data stay outside the connection. The plugin has no separate data store. SetMetric keeps synced records until deletion as described in its [privacy policy](https://setmetric.petrstack.com/privacy) and [consumer health data policy](https://setmetric.petrstack.com/consumer-health-data-privacy).

If history is missing, check the Apple account and sync status. If access has expired, check your subscription in SetMetric and reconnect. To revoke access, open **Account → ChatGPT connection** in SetMetric, find the Claude entry, and disconnect it. This screen currently groups connections under the same heading. Turning off sync alone leaves previously synced records accessible. Manage information already shared with Claude using [Anthropic’s privacy controls](https://privacy.claude.com/).

[Support](https://setmetric.petrstack.com/support) · [Terms of use](https://setmetric.petrstack.com/terms)
