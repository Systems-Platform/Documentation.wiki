This walkthrough will share the steps to setup alerts and receive notifications in New Relic.

1. At the top of New Relic dashboard click 'Alerts & AI'.
2. On left sub-menu click 'Policies'.
3. On bottom right click 'Create a policy' (If 1+ policy already present, click + New alert policy in top right).
4. Define your policy
   -Name your policy and select when you want to send notifications.
5. Notification channels - who to notify (This will be setup after the policy and conditions are created).
   -Specify which channels receive notifications when incidents are opened, acknowledged, and closed.
6. Define your alerts conditions
   -Decide on the signals you want to monitor and what thresholds will trigger a violation.
7. Click 'Create alert policy'.
8. Click 'Create a condition'.
9. Based on the condition the alert will be set to, there will be several different paths to follow following the guide links below.
   -In this example a CPU threshold will be defined.
   -Choose an alert type -> 'Host metrics', Narrow down hosts -> 'Specify host' drop down will show configured server 'filter to host', Define thresholds -> Drop down will have an array of thresholds choices - choose CPU %, the further threshold settings are user preference, Configuration -> choosed Alert policy created in previous step, finish setup and click 'Create'.
10. Go back to 'Alerts & AI' and click 'Notification channels' in the left menu.
11. In top right click '+ New notification channel'.
12. Select a channel type and choose 'Email', type email and click 'Create channel'.
13. Go back to Notification channels and click the channel just created and navigate to Alert policies.
14. Click 'Add alert policies' and select the policy created in previous step and 'Save changes'.
Alerts will now arrive at the email for the subscribed policy .

New Relic documentation on alerts:
https://docs.newrelic.com/docs/alerts-applied-intelligence/new-relic-alerts/get-started/introduction-alerts



