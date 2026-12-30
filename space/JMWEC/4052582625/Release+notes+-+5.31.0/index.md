# Release notes - 5.31.0

**Release date**: October 23, 2026

This release of **JMWE for Jira Cloud** includes fixes for post functions, Nunjucks expressions, and Data Center-to-Cloud migration.

---

## Bug fixes

The following bugs are fixed in this release:

- **Nunjucks userInfo filter** – Fixed an issue that caused post function execution to fail when the filter was used without optional parameters.
- **Data Center-to-Cloud migration** – Fixed an issue where the migration process reported completion prematurely.
- **Comment issue post function** – Fixed an issue where using `context.comment.body` in a comment could break references to attachments.
- **Copy issue fields post function** – Fixed an issue that prevented the Jira Service Management Organizations field from being copied.
- **Nunjucks comment expressions** – Fixed an issue where `context.comment.body` returned `[object Object]` instead of the comment content.

---

**Questions and feedback**

- Explore exciting features, pricing updates, reviews, and more on the Marketplace.
- Stuck with something? Raise a ticket with our support team.
- Do you love using our app? Let us know what you think here.

**Credits**

A heartfelt thank you to our valued customers! Your incredible support and feedback inspire us to improve our apps and products continually. You are the driving force behind why we create software. We appreciate your trust in JMWE!