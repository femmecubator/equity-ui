# data-sovereignty-topics

Working notes from the Folktech session. These guide decisions about how the app stores, syncs, and exposes data.

## 1. Offline-first

If a product does not work without a network connection, it should not be trusted with real work.

- The app must be fully usable with no connection. Reading, editing, and creating data work locally.
- Sync is an enhancement. When a connection returns, changes reconcile in the background.
- Features that truly need a server should say so clearly and degrade gracefully.

## 2. Data sovereignty

Users own and control their data. The app acts on the information it has and makes sound decisions without waiting on people to step in.

- Data stays in a form the user can access, export, and move without the app.
- The app should not block on external approval to do ordinary work with local data.
- Decisions are made from the information available locally, and are visible and reversible.

## 3. File over app

This principle comes from Steph Ango (kepano), CEO of Obsidian. Secondary summaries describe it as putting the files you create ahead of the tools used to make them.

- Apps are ephemeral. Files can outlast them.
- Prefer open, documented formats (plain text, Markdown, JSON, CSV) over proprietary storage.
- Store data locally in files the user can see, back up, and open in another tool.
- Treat the app as a lens on the files, not the owner of them.

### How Obsidian applies it

Obsidian keeps notes as ordinary Markdown files in a folder on the user's own disk (a "vault"). The app adds views, links, and plugins on top, but the files remain the source of truth. If Obsidian disappeared tomorrow, the notes would still open in any text editor. This is the model this project should aim for: the user's files are the product's foundation, and the app is replaceable.

### Sources

- Summaries of "File over app" and Obsidian's approach are consistent with the points above. The primary essay at stephango.com/file-over-app could not be retrieved while writing this note, so verify wording against the original before quoting it.

## How the principles fit together

- Offline-first makes the local file the working copy.
- Data sovereignty makes the user the owner of that copy.
- File over app makes the copy portable and independent of any one tool.

Decisions that conflict with these principles should be called out explicitly in review.

## Open threads (to explore)

Notes from LX, not yet decided. Each is a question to work through, not a commitment.

- **Governance for community-owned data.** Who decides how shared data is used, changed, shared, or deleted? What rules, roles, and decision processes sit above the individual user?
- **Data formats and working with data.** Which formats best support portability and long-term readability, and how do we make the data itself easy to inspect and understand?
- **Community-owned vs. self-managed vs. public data.** These are three different models with different obligations. Community-owned means a group governs it together. Self-managed means each person controls their own. Public means open to anyone. The app's behavior may need to differ between them.
- **Collective practices.** Co-ops, grassroots organizing, and mutual aid as models for how groups own and steward data together.
- **Open space.** A place to bring in topics that come up outside the agenda.
- **Bluesky and portable social data.** Bluesky is built on the AT Protocol, where a user's posts and profile live in a repository that can move between hosts (Personal Data Servers) and can be self-hosted. This is a concrete example of data that is neither purely community-owned nor purely self-managed, and it is a useful reference for how portability can be designed in. To verify: current account migration and self-hosting details.
- **Disaster resilience for data sovereignty.** If a host, company, or region disappears, can users still reach and restore their data? Questions to work through: local copies as the default, redundant backups the user controls, export formats that restore without this app, and what happens to shared community data when a steward leaves.

## Resources and contacts

Links collected from the LX session and shared notes. Descriptions are from link titles and have not been reviewed.

### Resources

- [Solid](https://solidproject.org): a specification for decentralized personal data stores (pods) where users control where their data lives.
- [Indigenous data sovereignty (UVic library guide)](https://libguides.uvic.ca/researchdata/about/indigenous-sovereignty): research guide on Indigenous data sovereignty.
- [Mapeo documentation](https://docs.mapeo.app/): documentation for Mapeo, a mapping tool for territories.
- [Commons Computer notes](https://notes.commonscomputer.com/6rlSyIJLRCitlHnbwR-6BA?edit): shared notes from the Commons Computer group.
- [Digital Sovereignty Library](https://digital-sovereignty-library.stats4sd.org/home): a digital sovereignty curriculum in progress. Feedback requested.

### Contacts

- **Digital Sovereignty Library feedback:** carolinadiazmolina1@gmail.com (shared by Krizia Fernando for feedback on the curriculum).
- [Luandro](https://luandro.com/): personal site.
- [Terry Bordeleau (Join Tech Circle)](https://jointechcircle.com/m/terry-bordeleau): profile.
- [Mr Field Tech](https://mrffieldtech.ca/): site.
