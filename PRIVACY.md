# Privacy

Say Again runs entirely on Atlassian Forge. It has no server of its own and sends nothing outside Atlassian.

**Audio never leaves the device.** Speech is turned into text in the reporter's browser. Only the text is sent.

**What it stores,** in Forge storage belonging to your site and on the Jira request itself: the words reported, the language, the English request written from them, the equipment, status messages sent back, and the reporter's Atlassian account ID.

**The language model** is Claude through Forge LLMs, inside Atlassian's platform. It gets the report's text and the equipment's name and location. It does not get the reporter's name or email.

**Who can see it:** the board is for the service project's agents. Reporters see their own requests. Agent tools answer only from requests the person asking can already open.

**Deleting it:** uninstalling the app starts Atlassian's deletion of its stored data. The Jira requests stay until someone deletes them.
