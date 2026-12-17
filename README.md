# Anchrs Flashcards for Claude

Turn notes and conversations into flashcards, then review them with spaced
repetition. The cards, decks and review schedule are the same ones you use on
[Anchrs](https://anchrs.com).

This plugin contains eight skills and a connection to the Anchrs remote MCP
server at `https://anchrs.com/mcp`. Nothing in it runs on your
computer, and it holds no keys or passwords.

## Add it to Claude

Add Anchrs from the plugin directory in Claude Code or the Claude apps once it
is listed there. This package is published from the GitHub repository
anchrs-inc/anchrs-claude-plugin.

## Connect your Anchrs account

The first time Claude uses an Anchrs tool, it asks you to sign in on anchrs.com
and approve the requested permissions: reading and editing your flashcards,
recording reviews, reading typing-practice results, and publishing decks you
choose to Deck Hub. Anchrs is for adults 18
and older. Drafting cards or explaining a topic needs no account access.

## Skills

- **onboarding:** Draft one card before connecting, choose where to save it,
  and try that same card if you want. For typing practice, open a web exercise.
- **create-flashcards:** Draft cards from material you provide, preview the exact
  cards and destination deck, and save them only after you approve.
- **import-anki:** Inspect, preview, plan, and import Anki decks into an Anchrs
  deck in approved 20-card batches, keeping archived review history and
  continuing supported schedules (or starting active cards fresh on request).
- **manage-flashcards:** Find saved cards, edit their wording, or permanently
  delete one card you select.
- **review-flashcards:** Review due cards with the ratings you choose. Claude
  apps that support interactive views show a quiz with answer reveal and rating
  buttons; chat review and practice without saving are also available.
- **conversational-review:** When you ask for it, Claude proposes an explained
  next-review date from your recent reviews, and Anchrs validates and saves it.
- **party-mode:** Turn a deck you own on Anchrs into a shared study-group round
  on classmates' phones, via authenticated web setup or an approved expiring room
  invite with separate owner-authenticated host controls.
- **deck-hub:** Find a deck other people shared on Deck Hub, look inside it and
  add it to your library, or publish, update and withdraw one of your own
  decks. Publishing shows a preview first and needs your explicit yes and your
  confirmation of the Community Guidelines each time; withdrawal is final.

The connection also reports study progress and typing-practice statistics. Anki
imports uploaded on the Anchrs website can be previewed and finished in Claude
from the import page link. Each account can import cards free up to a lifetime
allowance; larger imports need an Anchrs Premium subscription. Files over
25 MiB can be imported on-device with the Anchrs app for Mac, which keeps them
in the app. Scheduling a review does not create a reminder.

## Try it

- "Make five flashcards about recursion for my Algorithms deck. Show me before
  saving."
- "Quiz me on my due Anchrs cards."
- "Quiz me on my saved cards without saving ratings or changing schedules."
- "Show my Anchrs study progress for the last 30 days."

## Privacy

Claude can reach only the Anchrs account you authorize. Tool results you ask
for are sent to Claude, and cards, edits and ratings you approve are saved in
Anchrs. Disconnect at any time in
[Anchrs Connections](https://anchrs.com/settings/connections); disconnecting
does not erase what is already in your Claude conversations. See the
[Anchrs privacy policy](https://anchrs.com/privacy_policy) and
[terms of use](https://anchrs.com/terms_of_use). Claude's own privacy terms
apply to the data it receives.

## Support

Setup help and contact details are on the
[Anchrs MCP guide](https://anchrs.com/integrations/mcp).

## License

The files in this plugin are licensed under the [MIT License](LICENSE). The
license covers this package only. The Anchrs service is provided under the
[Anchrs terms of use](https://anchrs.com/terms_of_use).
