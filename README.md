# Tectus GO for Claude

Use the Tectus GO Operations skill to review active shifts, staffing gaps, pending assignments, attendance and timesheets. Authorized company operators can also prepare changes such as guard assignments. Review the proposed changes and their recipients before confirming.

## Connect

Install the plugin in Claude and authorize the Tectus GO connector when prompted. Sign in on Tectus GO with your own authorized company account. Check the company name and choose the minimum permissions needed. For a briefing, start with read access to jobs and shifts, coverage and time clocks. Timesheet reports need separate timesheet access.

Try “Give me a read-only operations briefing for active shifts and the next eight hours.” If a category is unavailable, check the connection permissions with your company administrator. You can change permissions or disconnect the app in Tectus GO.

## Data and access

Claude sends tool requests and arguments to the hosted Tectus GO MCP server at https://api.tectusapp.com/mcp over HTTPS using OAuth. Depending on the task, these can include job and shift identifiers, dates, location details, message text or proposed changes. Tectus GO returns permitted company records to Claude, which can include personnel names, schedules, attendance, hours and messages. Tectus GO records connection and tool activity. Claude handles returned data under its own policies.

The bundle contains no local server or executable hooks. Never enter a password, token or client secret in a chat. Tectus GO accounts are for authorized adults in the United States.

[Privacy policy](https://tectusapp.com/privacy) · [Terms of service](https://tectusapp.com/terms)
