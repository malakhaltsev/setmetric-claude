# SetMetric

What did you bench last time? Ask Claude to pull up your recorded sets from SetMetric and show how your weights and reps have changed. Use those results to plan your next session. When you're ready, ask Claude to save the plan and open it in SetMetric on your iPhone after sync.

## Try it

- **Review a workout** — “Show me my last completed workout in SetMetric. Which sets did I finish and which did I skip?”
- **Check progress** — “How has my barbell bench press changed over the past 90 days? Show the heaviest weight I lifted in each session.”
- **Save a plan** — “Save a workout called Push-Up Practice to SetMetric for tomorrow with three sets of eight unweighted push-ups. Check the date and reps.”

Saving adds a new planned workout. Review its date, exercises, and targets on your iPhone before training. The connector cannot start, change, complete, or delete an existing workout.

## Connect your account

1. On your iPhone, sign in to SetMetric with Apple and enable server sync for the workouts you want to use. You need an active SetMetric subscription or eligible trial.
2. Open [SetMetric in Claude](https://claude.ai/customize/plugins/id/d5d6f7c2-ac2c-466c-82c6-7d9d9580c05c%40anthropic-plugin-directory?via=directory). Install the plugin and connect **SetMetric** in the **Connectors** tab. If your organization manages connectors, an administrator may need to enable it first.
3. Sign in with the same Apple account and review the permissions. Allow access only if you want Claude to use the listed data and actions.

[Read the SetMetric setup guide for Claude](https://setmetric.petrstack.com/connect-claude)

## Data and access

Claude can search the exercise catalog, read synced workout details and progress, and save plans with your permission. Local-only workouts, Apple Health measurements, calorie estimates, and raw Watch data stay outside the connection. The plugin has no separate data store. SetMetric keeps synced records until deletion as described in its [privacy policy](https://setmetric.petrstack.com/privacy) and [consumer health data policy](https://setmetric.petrstack.com/consumer-health-data-privacy).

If history is missing, check the Apple account and sync status. If access has expired, check your subscription in SetMetric and reconnect.

To revoke access, open **Account → AI connections → Claude** in SetMetric and disconnect. If your version shows **Account → ChatGPT connection** instead, find the Claude entry there and disconnect it. Turning off sync alone leaves previously synced records accessible. Manage information already shared with Claude using [Anthropic’s privacy controls](https://privacy.claude.com/).

[Support](https://setmetric.petrstack.com/support) · [Terms of use](https://setmetric.petrstack.com/terms)
