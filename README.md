# Anchrs Flashcards for Claude

Tell Claude what you are studying and answer practice questions right away.
Then keep the ones you missed as flashcards that come back for review on a
spaced schedule.

## Start with one of these

- "I have a biology exam on Friday. Quiz me on cell respiration."
- "Quiz me on these lecture notes, one question at a time."
- "Help me memorize these 20 Spanish words."
- "Make flashcards from this study guide. Show me before saving."
- "Import this Anki deck and show me the first cards."
- "Quiz me on my due Anchrs cards."
- "Draft a card from my screenshot. Cover the label and let me name the part."

After saving, you may see **Try one card** or the same invitation in chat.
Answer from memory, check the back, then choose how it felt. Claude can tell
you when the card comes back. You can also leave your cards for later.

## Practice with a picture or recording

Where media cards are available, try “Use my recording as the question.
Ask what time we agreed on. Show the transcript only after I answer.”
Check the file and the side it belongs on before saving. You can also hide
a label in a picture or pause a short video to predict what comes next.
If the connection cannot attach a file, use the Anchrs Library editor.
If chat cannot play it, open the question in Anchrs. You can leave it unrated.
If you finish it there, tell Claude you reviewed the file and choose a rating
only if you want Claude to save one. Opening the link alone saves nothing.
An image or video can include a voice explanation after the reveal.
Use **Personalize my hint** in the quiz or the Anchrs Library for a private
photo or memo. It stays on your copy. Keep it out of chat.

If Claude does not use the plugin in a chat, turn on **Code execution and file
creation** under **Settings**, then **Capabilities**. Some versions of Claude
call it **Create and edit files**. A plugin's skills need it in chat.

## Keep your cards: connect a free account

Practice questions and draft cards need no account. Adding the plugin does not
connect one either, so the first time you want to keep your cards:

1. Open **Customize**, then **Plugins**, then this plugin, then its
   **Connectors** tab.
2. Choose **Add** if it is there, then **Connect**.
3. Sign in to Anchrs, or create a free account with Google or an email address,
   and approve the permissions.
4. Go back to your chat and say "done".

Anchrs is for people 18 and older. On a Team or Enterprise plan, an Owner may
have to add the connector first. Your cards, decks and review schedule are the
same ones you use on [Anchrs](https://anchrs.com), in ChatGPT and in the Anchrs
app for iPhone, iPad and Mac when you sign in with the same account.

The permissions are reading and editing your flashcards, recording reviews,
reading typing-practice results, and publishing decks you choose to Deck Hub.
This plugin contains nine skills and a connection to the Anchrs remote MCP
server at `https://anchrs.com/mcp`. Nothing in it runs on your computer, and it
holds no keys or passwords. It is published from the GitHub repository
anchrs-inc/anchrs-claude-plugin.

## Skills

- **exam-prep-quiz:** Study for an exam, or anything you are learning. Claude
  asks practice questions one at a time from your notes or a topic, then offers
  to keep what you missed as flashcards.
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
