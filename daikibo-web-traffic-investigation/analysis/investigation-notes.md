# Investigation Notes

## Project
Daikibo Industrials – Web Traffic Analysis & Breach Investigation

## Investigation Focus
Analysis of suspicious web requests associated with an internal manufacturing dashboard.

## Key Observation
A suspicious user account generated repeated requests at approximately hourly intervals, checking all four factory locations.

## Suspicious User ID
`mdB7yD2dp1BFZPontHBQ1Z`

## Initial Assessment
The repeated request pattern and absence of expected supporting page resource requests were consistent with automated data collection.

## Further Investigation Required
- Review authentication and VPN logs.
- Investigate the internal device associated with the activity.
- Establish the account's permissions.
- Determine whether any information was accessed or transferred.
- Compare activity with other accounts and dates.

## Important Limitation
The available web request logs alone do not establish the source of the activity or confirm data exfiltration.
