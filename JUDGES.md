# Try Say Again

**You need** a Jira Service Management site with Assets (Premium, Enterprise or a Forge demo site) and a service project. If a project has "Facilities" or "Maintenance" in its name, Say Again uses it. Otherwise it uses the first service project.

1. **Install** from the link on the Devpost page and choose your Jira site.
2. **Load equipment.** In the service project, open **Queues → Say Again board → Labels**. If the sheet is empty, select **Load sample equipment**. Note a code, such as `SAD-1`, or scan its QR label with a phone.
3. **Report a problem.** Open the project's customer portal, on a phone if you can. Pick your language, select **Scan tag** and scan the label or type its code. Press the big button, say what's wrong, and press again. The first visit downloads a 40 MB speech model, so give it a moment. No microphone? Select **Type instead**. Try "The boiler is leaking and there is no hot water".
4. **Watch the board.** Within about 15 seconds the job appears without a refresh: in English, with the machine, the place and the original words.
5. **Report a hazard.** Try "Tem um cheiro forte de queimado no gerador" with Português selected. The job goes to the front of the board, and the reporter is told in Portuguese to keep clear.
6. **Leave out the place.** Report "It's broken" without a tag. Say Again asks back before it files anything.
7. **Finish the job.** Select **Resolve** on the board, then open the request in the portal. The reporter's update is there in their language.
8. **Ask the agent.** In Rovo, choose **Say Again dispatcher** and ask "Where should the crew go first?" or "What keeps breaking?"

**Outside agents.** The same three read-only tools are exposed through the Atlassian MCP server (`rovo:mcp`): open maintenance work, reports on an asset, and report detail. An admin turns them on in Atlassian Administration, under Connected apps → Say Again.
