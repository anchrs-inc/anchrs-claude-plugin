# Anchrs Flashcards

Turn notes and conversation excerpts you supply into flashcards, then return to
review them with the same private decks and spaced-repetition schedule you use
on [Anchrs](https://anchrs.com).

This plugin bundles four skills and a connection to the Anchrs remote MCP
server at `https://anchrs.com/mcp`. It contains no local server, executable,
hook, API key, OAuth secret or account credentials.

## What you can do

- **onboarding:** Check your connection, create your first cards and review one
  saved card.
- **create-flashcards:** Draft cards from material you provide, preview the exact
  content and destination, then save after your approval. Draft-only requests
  can stay in the conversation without account access.
- **review-flashcards:** Review saved cards using your chosen recall ratings and
  Anchrs' ordinary scheduler. Compatible hosts show an embedded quiz with
  answer reveal and rating controls. Chat review is available when requested
  or when the host cannot show the quiz. Practice without saving leaves review
  history and schedules unchanged.
- **conversational-review:** When you explicitly request it, use recent review
  context and your chosen rating to propose an explained next-review date.
  Anchrs validates and saves that date. Ordinary reviews keep their existing
  scheduling behavior.

The connector also supports approved card edits, study counts and read-only
completed typing-practice statistics. It does not delete decks or cards,
write typing history, retrieve other chats or files, or measure mastery and
retention. Scheduling a review does not create a reminder.

## Connect your account

An Anchrs account and an authenticated connector are required for account reads
and saved changes. MCP access is free; Claude's own plan requirements apply.
Installing the skills does not itself authorize account access.

For the current custom-connector setup, open Claude's **Customize > Connectors**
and add `https://anchrs.com/mcp` using Streamable HTTP and OAuth. Anchrs or your
workspace administrator supplies the registered client settings. Sign in only
on Anchrs and review the requested permissions. Never put your password,
OAuth secret or access token in a chat or in this package.

Connection requirements and support are available in the
[Anchrs MCP guide](https://anchrs.com/integrations/mcp). The remote MCP connector
was submitted to Anthropic's directory on November 15, 2026, and was observed
**In review**. This separate plugin bundle has not been submitted. Neither
status establishes approval or a published listing.

## Try it

- "Prepare five flashcards about recursion in my Algorithms deck. Show me
  before saving."
- "Help me review five due Anchrs cards and save the ratings I choose."
- "Quiz me on my saved cards without saving ratings or changing schedules."
- "Show my Anchrs study progress for the last 30 days and explain what the
  counts mean."

## Your data

The connection can access only the Anchrs account you authorize. Requested tool
results go to Claude. Approved saved cards, card edits, ratings and explicitly
requested adaptive-review explanations are stored in Anchrs. Ordinary reviews
and adaptive reviews share the same account history.

Disconnecting in [Anchrs Connections](https://anchrs.com/settings/connections) revokes
future access; it does not erase data already present in Claude conversations.
See the [Anchrs privacy policy](https://anchrs.com/privacy_policy) for data
handling, service providers, retention and deletion, and the
[terms of use](https://anchrs.com/terms_of_use). Claude's privacy and retention
terms also apply to data it receives.

## Compatibility and release status

Version 0.5.2 completed private installed-host workflow acceptance in Claude on
November 15, 2026: account access, preview/save, ordinary review, bounded review,
practice without saving and explicitly requested adaptive timing. The embedded
preview and quiz rendered in that tested host. These checks do not establish
public directory approval or publication.

Claude mobile presentation and Claude Code authentication have not been
accepted for this package. The connector uses a remote service, but support
for each client surface must be verified separately.

## Support

Anchrs, Inc. operates the service. Contact [torrey@anchrs.com](mailto:torrey@anchrs.com)
for setup, product or security questions.

## License

The files distributed in this plugin package are licensed under the
[MIT License](LICENSE), copyright 2026 Anchrs. This license covers the plugin
package only; the hosted Anchrs service and its application source are outside
this package. Service use remains subject to the
[Anchrs terms of use](https://anchrs.com/terms_of_use).
