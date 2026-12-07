# Changelog

User-facing changes, newest first. `## Unreleased` collects lines as work lands
(same commit as the change — see CLAUDE.md); `pnpm release X.Y.Z` promotes it to
a version section and refuses to tag while it is empty. Each version's section
becomes the GitHub release body, the update feed's `releaseNotes`, and the
in-app "What's new" panel — the bullets ship to users verbatim, so each one is
1–3 sentences leading with the change, no backstory. Inline markup is limited
to `**bold**` and `` `code` `` (exactly what the app renders); `(#NN)` refs are
welcome as history here and stripped from everything users see.

## Unreleased

## 0.15.2 — 2026-12-07

- The Dock now shows the new app icon after an update. When an update changes
  the icon, the Dock restarts once on first launch, a brief flicker. (#817)

## 0.15.1 — 2026-12-07

- **New app icon:** an envelope struck through with one blue line, the name
  drawn as a picture. It replaces the blue envelope in the Dock, Finder and on
  the welcome screen. (#815)

## 0.15.0 — 2026-12-06

- **Workflow labels** such as Waiting or Action, whose use depends on what you
  do with the mail rather than what it says, are now only suggested when
  NoMail has a good record for them, and Settings › AI says why. (#800)
- **Why this label:** suggestions and "Right label?" questions in AI activity
  have a **Why** that names up to three of your conversations the label was
  picked from, each opening its thread. (#797)
- **Right label?** Now and then NoMail asks about a label it applied on its own,
  in AI activity › To review. Answering **Right** or **Wrong** keeps its
  auto-labelling honest, and after ten answers label health shows how many it
  got right. (#796)
- **Remote images** allowed for one sender under a shared suffix such as
  `ac.at`, `gv.at` or `co.kr` now load only for that sender's own domain, not
  for every institution under the suffix. Senders allowed before may need
  allowing again. (#801)
- **Auto-labelling** now learns from the mail you leave unlabelled, so it stops
  putting labels on mail you would not have filed. A label it applied that you
  simply left in place no longer counts as a confirmation. After the update your
  labels are learned once more; until a label has earned it again, it is
  suggested rather than applied. (#792)
- **AI activity** lists every label suggestion waiting for an answer under
  **To review**, so you can work through them in one place: Accept or Dismiss,
  or press `Y` / `N` on a row. Settings › AI shows how many each label has
  waiting. (#793)
- **Ask AI** and **AI rules** can mark mail read, alone or with another
  action ("mark read and archive receipts"). Undo marks it unread again. (#794)
- **Set up your inbox**: the label helper continues into a layout step that
  puts each label's mail in an Inbox section, out of the Inbox, or leaves it
  labeled, with an optional rule such as **Mark read and archive**. Start it from
  the offer banner, ⌘K "Set up inbox…", the Mailbox menu or Settings › Labels.
  (#794) It ends by letting you check a few label suggestions and summing up what
  it set up. (#795)

## 0.14.0 — 2026-12-04

- **Settings** opens in its own window, so the mailbox stays in view: changes
  to density, layout, dividers or theme show in your mail as you make them.
  `⌘,` brings the window forward if it is already open, and it reopens on the
  pane you last used. (#776)

- New **Mailbox** and **Message** menus in the menu bar carry every mail
  command, from Reply and Archive to Go to Inbox and Ask AI, with ⌘ shortcuts
  shown beside them; a command with nothing to act on stays listed, dimmed.
  **Download (.eml)** and **Print…** join the command menu too, and release
  builds no longer show Reload and the developer tools in the View menu. (#774)

- **Help › Send NoMail Feedback…** opens the feedback window from the menu
  bar, so feedback is reachable even when a narrow window hides the top
  bar's Feedback button. (#777)

- With **Increase Contrast** turned on in macOS, NoMail's borders and
  tertiary text get stronger, so pane edges and card outlines stay
  visible. (#778)

- The sidebar marks a view's notifications only where you changed them: a
  muted bell on a view that normally notifies, a bell on one you turned on.
  Sent, Spam, Trash and the other views muted out of the box no longer each
  carry a bell. Click the marker to go back to the default. (#770)

- On/off settings are now switches, like the rest of macOS, instead of a
  two-part On | Off control. (#775)

- On a narrow window with Ask AI open, an open conversation gets the whole
  mailbox column: the classic layout shows the list or the conversation, and
  the default layout's reader covers the list instead of leaving a sliver. (#767)

- On a narrow window with Ask AI open, the top bar keeps the view's name and no
  longer runs under the Ask AI sidebar: the sync status, Refresh and the
  Feedback label make room first. (#766)

- The top bar no longer shows the centred "Commands ⌘K" hint, which leaves
  more room for the view's name. The command menu still opens with `⌘K`. (#781)

- With remote images blocked, an image's description now stands in for it
  without the browser's broken-image icon beside it. Show images brings the
  real image back. (#780)

- The mute and unhide markers on sidebar views are now 20-point targets
  instead of 16, so they're easier to hit. (#769)

- Signing out is no longer a one-click icon beside Settings: remove an
  account from **Settings › Accounts**, where it asks before clearing the
  account's local mail. (#771)

- The `⌘↵` hint beside Send in compose is plain text again, so it no
  longer looks like a third button. (#772)

- Adding another account no longer repeats the first-launch tagline. (#773)

- Changing a draft's From account no longer sometimes locks the composer with
  "This draft was sent". (#786)

- After a file is dropped on the window, `mailto:` links and NoMail links open
  right away again instead of waiting for the next restart. (#789)

## 0.13.1 — 2026-12-02

- Ask AI's note under a plan now says what the plan will do ("Will archive…")
  instead of describing it as already done before you press Apply. (#763)

- Reply suggestions, summaries and drafts come back faster on Anthropic's
  newer models: NoMail now asks the model to skip its extended thinking for
  these short tasks. Ask AI keeps thinking. (#762)

- Deleting the open Ask AI chat while it is still planning a request now
  keeps it deleted, instead of letting it reappear in the history. (#754)

- The example requests in an empty Ask AI pane now look like what they are:
  buttons that put the request in the field for you to edit. (#750)

- Ask AI works with VoiceOver: while you stay in the request field, it reads
  out that it is planning, then the plan or the answer, then the result of
  Apply and Undo. (#749)

- Microsoft accounts now catch up the Unsubscribe button and newsletter
  grouping on mail that was already in the app before 0.12, in the background
  over the next syncs. (#752)

- Secondary text, hints and timestamps are darker in light mode and lighter in
  dark mode, and the blue of buttons and links is a shade deeper. All text now
  meets the WCAG AA contrast minimum. (#748)

- Undo in an older Ask AI chat no longer says **Undone** when the changes can
  no longer be taken back. It says so instead, because AI activity keeps only
  the latest 100 runs. (#751)

- While catching up older newsletter mail in the background, NoMail now waits
  as long as your mail server asks when it is told to slow down, instead of
  trying again on the next sync. (#753)

- After an update, or after installing over an existing copy, NoMail now shows
  its current icon in the Dock and Finder instead of the old letter-N tile. (#746)

## 0.13.0 — 2026-11-28

- Ask AI keeps your chats. The new history button in the pane lists past chats
  for the mailbox, to reopen and continue or to delete. (#744)

- Ask AI answers questions about your mail, such as "what is unread?", and
  shows the answer as formatted text with lists and bold instead of one grey
  paragraph of raw Markdown. (#742)

## 0.12.0 — 2026-11-28

- Ask AI now checks who a request's mail is from before it plans, so "archive
  newsletters" covers the senders it judges to be newsletters rather than
  everything that carries an unsubscribe link. A plan over many conversations
  lists its senders, so you can see what it covers. (#717)

- An Ask AI plan that fails partway now keeps what it already changed as a run
  you can undo, and says where it stopped. Applying it again could write the
  same reply drafts twice. (#728)

- **Undo** in Ask AI now shows the run as undone when you already took it back
  from AI activity, and says so if an undo fails. (#729)

- A follow-up in Ask AI that fails no longer takes the plan before it out of
  reach: that plan can still be applied. (#731)

- The shortcut you set for **Ask AI…** now also closes the sidebar while you
  are typing in it; it used to answer **⌘J** only. (#733)

- An Ask AI plan built from the senders it looked up stays within what that
  lookup matched, so a limit such as "older than a week" can no longer be
  dropped along the way. (#730)

- The consent line for connecting an AI provider, and the provider card, now
  name **Ask AI** requests and the rules the AI judges among what is sent. (#720)

- **Ask AI…** is now in **⌘K** even without a provider that can run it, and
  the sidebar then says what to connect, with a link to Settings › AI. (#721)

- The example requests in an empty Ask AI sidebar can be clicked to put them
  in the box, ready to edit. (#722)

- Ask AI says what a request ran over only where that changes, instead of
  under every message. (#723)

- In Settings › AI, the coloured dot beside a rule names its state when you
  hover it, and the Rules section has a single title. (#725)

- The **AI settings** link at the bottom of AI activity now looks like a link. (#724)

- Settings › AI lists what the AI can do before a model is downloaded or a
  provider connected, so you can see what you are choosing. (#726)

- With the Ask AI sidebar open, notices such as **Undo** appear over the
  mailbox instead of across the sidebar, and the top bar drops its Commands
  hint when there is no room for it. (#727)

- Automatic labeling and quick replies now know which mailing list a message
  came through, so list mail is filed by its list and gets no suggested
  replies even without an unsubscribe link. Mail already in the app is caught
  up in the background over the next syncs. (#719, #740)

- **Draft reply with AI** keeps the cursor in the AI bar on any machine; the
  earlier fix still depended on timing. (#732)

- Microsoft accounts now get the **Unsubscribe** button and count as
  newsletters where a message offers an unsubscribe link, once the message has
  been opened or fetched in full. (#737)

- The **privacy policy** now describes connecting your own AI provider: what
  the features you turn on send to it, that it goes there directly under your
  own account, and that we never receive it. Nothing about the default
  on-device setup changes. (#738)

- On a narrow window, opening the Ask AI sidebar hides the mailbox sidebar so
  the list keeps its width; it comes back when you close Ask AI or widen the
  window. (#739)

## 0.11.0 — 2026-11-27

- **Ask AI** is now a sidebar on the right instead of a dialog, so your mail
  stays visible and usable while you read the plan. Open it with the sparkle
  button at the top right or **⌘J**. (#715)

- Ask AI keeps a conversation: a follow-up such as "only the unread ones"
  refines the plan before it, and an applied plan stays in the thread with
  its **Undo**. (#715)

- **Draft reply with AI** from **⌘K** always puts the cursor in the AI bar. On
  fast machines it could land in the reply body instead. (#710)

## 0.10.0 — 2026-11-26

- **Ask AI…** in **⌘K** organizes mail from a request in plain words, such as
  "archive newsletters older than a week". It shows the plan first, and nothing
  changes until you apply it. It needs a connected AI provider and never sends
  mail. (#683)

- An Ask AI plan lists each action with the conversations it covers, and you
  can leave any of them out. Every run can be undone from AI activity. (#683)

- **Ask AI…** can write reply drafts, up to ten per request: "draft a polite
  decline to this week's recruiter mail". The drafts wait in Drafts and nothing
  is sent. (#686)

- **Rules** in Settings › AI: say in plain words what should happen to new
  mail, such as "from recruiters: label Recruiting and archive". NoMail shows
  how it understood the rule before you save it. (#688)

- A rule first proposes what it would do, in **AI activity**, where you apply
  or dismiss it. Set to **Automatic**, it runs on its own once you have approved
  it often enough. Rules never send mail and every run can be undone. (#688)

- **Rules** can depend on what a message means, such as "mail from support
  that sounds urgent: star it". The AI is asked about each new message that
  passes the rule's filter, and such a rule always proposes. (#694)

- **Ask AI…** and **Rules** can file mail under a label that does not exist
  yet. It is marked "(new label)" and created only when you apply the plan or
  save the rule. (#698)

- Summaries are now written in the language of the conversation. With the
  on-device model this takes about a second longer for mail that is not in
  English. (#695)

- Changing a conversation twice in quick succession, such as labeling it and
  undoing straight away, no longer shows the first change again for a moment. (#690)

- Summaries set to **When opened** now summarize a conversation when you open
  it, without pressing **Summarize**. One-line notes are skipped and keep the
  button. **When mail arrives** still summarizes new inbox mail and leaves
  everything else to the button.

## 0.9.6 — 2026-11-25

- **Draft with AI** can now rewrite: select text in the composer, press **⌘J**
  and choose **Shorten**, **More formal** or **Friendlier**, or say how to
  change it. Only the selected text is replaced. (#671)

- **⌘J** opens Draft with AI from anywhere in the composer, and the command
  menu has **Draft reply with AI**. (#671)

- **AI activity** lists each labeling or summarizing run with the labels it
  applied and the conversations it touched, and **Undo** takes back exactly
  that run. Open it from the AI pill in the sidebar or with **Open AI
  activity** in the command menu. (#670)

- A new message in a conversation you had moved to Trash or marked as spam
  now shows up in the Inbox. It used to stay hidden in the Trash with the rest
  of the conversation. Conversations already hidden this way reappear after
  the update. (#672)

- The command menu (**⌘K**) has AI commands: **Summarize conversation**,
  **Label inbox now** and **AI settings…**. They appear only when the AI
  provider can do them, and a conversation's summary card now updates on its
  own when a summary is written. (#658)

- **Settings › AI** replaces Settings › Intelligence and groups its options
  under **Organize**, **Read** and **Write**. One **Summaries** setting (Off,
  When opened, When mail arrives) replaces the two summary switches. (#657)

- **Label inbox now**, **Learn from my labels** and each label's Auto / Suggest
  only / Off mode moved from the AI panel to **Settings › AI**. **Reply
  suggestions** is now called **Quick replies**. (#657)

- **⌘S** hides and shows the sidebar. It replaces **⌃⌘S**, which no longer
  does anything. (#662)

- The status dot beside "Automatic labeling…" in the AI provider card lines up
  with its text. (#655)

- Notifications have a **Mark read** button, and **Settings › General ›
  Notification buttons** chooses which of **Mark read**, **Reply** and
  **Delete** appear. Mark read clears the conversation's unread state without
  bringing NoMail forward. (#652)

- **Summarize** and **Refresh** on a conversation's summary card now work if
  you had only auto-summarize turned on; they used to do nothing. (#656)

- The AI provider's consent text names what is actually sent: summaries,
  drafting, reply suggestions and label setup proposals. (#656)

- The sidebar toggle beside the window controls shows a hidden sidebar again.
  Clicking it while the sidebar was hidden used to start a window drag instead.

## 0.9.5 — 2026-11-25

- The AI provider's **Model** field is now a list of the models your key can
  use, loaded as soon as the key checks out, so a mistyped or retired model
  can't be saved. A saved model the provider no longer offers is swapped for a
  current one, and the form says so.

- When connecting an AI provider fails, the settings form now shows the
  provider's own explanation (for example "Your credit balance is too low")
  instead of a bare HTTP status.

## 0.9.4 — 2026-11-19

- New-mail and reminder notifications have **Delete** and **Reply** buttons
  (under **Options** on a banner). Delete moves the conversation to Trash
  without bringing NoMail forward; Reply opens a reply in its own window.
  Notifications that summarize several conversations have no buttons. (#649)

- **Draft with AI** no longer puts your instruction into the message when the
  model fails to act on it. A short instruction like "decline politely" that
  comes back unchanged is reported again; a reply you type out as a full
  sentence still goes in as written. (#646)

## 0.9.3 — 2026-11-18

- **Draft with AI** can write a follow-up. When the last message in a
  conversation is your own, an instruction like "follow up" or "remind her"
  gives a short nudge about what you asked, instead of an answer to your own
  message. (#644)

- **Draft with AI** accepts the reply itself as the instruction: type what
  you want to say and it goes into the draft, instead of "Nothing came back".
  (#639)

- **Draft with AI** no longer writes an unrelated message when the built-in
  model loses track of an instruction in another language; it says it could
  not turn that into a message instead. (#632)

## 0.9.2 — 2026-11-17

- Switching the signature also works in drafts started before signatures
  could be switched, and for one you typed in yourself: the old one is
  replaced instead of kept beside the new one. (#638)

- Changing **From** in a draft now also changes its signature to the new
  account's default. (#637)

- A reply or draft the AI writes can bring the matching signature. Under
  **Settings › Composing**, pick one signature for formal AI drafts and one
  for informal ones; a signature you chose yourself in a draft is left alone.
  (#631)

- **Default tone** under **Settings › Intelligence** says how suggested
  replies and **Draft with AI** should sound to someone you never wrote to:
  Formal, Friendly or Brief. A conversation that already has a tone keeps it.
  (#629)

- **Several signatures per account.** Settings › Composing keeps as many named
  signatures as you like and lets you pick the default, or none. In a draft,
  the signature's name at the bottom of the composer switches to another one
  without leaving the old one behind. (#630)

- Suggested replies and **Draft with AI** take their tone from the
  conversation they join. What you already wrote in the thread comes first,
  and a German or French reply uses the form of address the thread uses —
  "Sie" where it is formal, "du" where it is not. (#628)

- Suggested replies and **Draft with AI** now follow how you usually write to
  that person: short and lowercase if that is your habit with them, formal if
  it is not. This is worked out on your Mac from mail you sent them before;
  that mail itself is not sent to the AI provider. (#609)

- **Draft with AI.** The new sparkle button next to Attach takes a line saying
  what the message should say (for example "decline, propose next week") and
  writes it into the draft for you to edit. It works in replies, new messages
  and forwards, adds to what you have typed and never sends. The instruction
  can be in English or German; in other languages the built-in model is less
  reliable. Turn it on under **Settings › Intelligence**. (#608, #615, #625)

- A message with no text of its own, such as a calendar reply that is only an
  attached `.ics` file, now opens showing **No message text** and its
  attachment. It used to show the loading placeholder forever. (#601)

- A message sent while offline now goes out by itself once the connection is
  back, however long that takes; it shows **Retrying…** in Drafts until then.
  It used to be given up on after about two minutes and turned back into a
  plain draft. A message the mail server refuses is marked **Not sent** in
  Drafts until you edit or resend it; click **Not sent** to send it again.
  Messages given up on by earlier versions are marked the same way. (#595, #619)

- **Reply suggestions.** With AI set up, a conversation that ends on someone
  else's message offers up to three short replies above the Reply button.
  Picking one opens a normal reply with that text for you to edit and send;
  nothing is sent on its own. Turn it on under **Settings › Intelligence**. (#599)

## 0.9.1 — 2026-11-11

- Marking conversations read with **Unread first** on now moves all of them out
  of the **Unread** section right away. The row under the keyboard cursor used
  to stay behind as a read conversation until the cursor moved. (#584)

- Snoozed conversations stay in **Snoozed**, with their wake time, after
  **Rebuild local database**. They used to show as archived until they came
  back to the Inbox. (#587)

- A message that could not be sent yet and is being retried now shows
  **Retrying…** in Drafts and in the Sent view. It used to count down or read
  as scheduled, as if it had not been sent. (#589)

- The sync indicator no longer keeps spinning for an account that was signed
  out while a sync was running. (#590)

- Pressing **⌘Enter** twice in a composer no longer queues the message twice,
  and the shortcut no longer sends from a composer whose draft is already
  queued or sent. Changing **From** on a draft that is already queued to send
  now leaves it alone instead of stopping the send. (#592)

## 0.9.0 — 2026-11-10

- Auto-labeling now decides each label on its own, so a conversation can get
  several labels or none, and a label is only applied automatically once its
  suggestions have proven reliable — until then it suggests. Every accept,
  dismiss, add and remove teaches it right away, labeling needs only the small
  embedding model instead of waiting on the chat model, and mail in Spam or
  Trash is no longer labeled.

- The AI panel now shows what each label is doing — **Auto** with how often it
  has been right, **Suggests** while it is still learning, or **Off** — and
  clicking that status sets the label to **Auto**, **Suggest only** or **Off**.
  The choice travels with a settings backup.

## 0.8.8 — 2026-11-05

- Sending a Bcc'd message from an IMAP account no longer garbles text written
  in older character sets, such as a draft started in another mail app. (#564)

- A send from an IMAP account to a mail server that stalls without ever
  answering now gives up after five minutes instead of holding up every later
  send and change on that account. (#563)

- When a send fails because the mail server no longer accepts your password,
  the account now asks you to reconnect right away instead of showing only a
  send error. (#560)

- IMAP accounts get more time to start a send on slow networks or mail servers
  that pause before answering, so sends there no longer time out before they
  begin. (#562)

- Sending from an IMAP account now requires an encrypted connection: if the
  mail server doesn't offer encryption, NoMail refuses to send rather than
  sending your password unprotected. (#557)

- Mail sent from an IMAP account no longer reveals your Mac's name to the mail
  server or, through its delivery headers, to your recipients. (#561)

- When an IMAP mail server refuses some recipients of a message but delivers
  it to the rest, NoMail now tells you who didn't get it instead of reporting
  a clean send. (#558)

- Sending from an IMAP account now retries when the connection drops or the
  server asks to try again later, instead of failing the send on the first
  hiccup. Sends a server refuses outright still fail right away. (#559)

## 0.8.7 — 2026-10-06

- The Getting started checklist now teaches views with your **Newsletters**
  section: its step opens the section with the filter editor ready, and changing,
  renaming, or unpinning the section checks it off. (#539)

- Hide the sidebar with **⌃⌘S**, **View › Hide Sidebar**, or the new sidebar
  button beside the window controls. NoMail remembers the choice, and the
  sidebar comes back at the width you left it. (#536)

- Opening a conversation slides the reading pane in beside the list instead
  of snapping the layout in one frame, and closing slides it back out. The
  motion is brief, keys work immediately, and Reduce Motion turns it off.
  (#535)

- New accounts start with a **Newsletters** section in the Inbox: mailing-list
  mail moves out of the main flow, and unread issues collect in their own
  section without notifications. It's an ordinary view you can edit, unpin,
  or delete. (#538)

- Views can filter on **Is a newsletter**: mailing-list mail, meaning any
  conversation that shows an Unsubscribe link. Its inverse, **Is not a
  newsletter**, keeps that mail out. (#537)

- An open conversation keeps the messages you expanded, and its scroll
  position, when mail syncs or the conversation is marked read. (#529)

- Message links marked to open in place now open in your browser like any
  other link, instead of blanking the message and stretching it endlessly.
  (#531)

- Search results can now be sorted by **Time**, **Name**, or **Sender** from
  the search header, with **Relevance** still the default. **Save as view**
  keeps the sort you chose, so the saved view opens in the same order. (#519)

## 0.8.6 — 2026-10-02

- Gmail sync now recovers from a mailbox-wide change made in another client,
  such as a bulk relabel. The catch-up is fetched in resumable slices, and a
  rate-limited pass waits instead of retrying into it, so sending mail no
  longer stalls. (#525)

## 0.8.5 — 2026-08-26

- A search can now be saved as a view: with a query typed, the search header
  offers **Save as view**, which keeps the current view's scope and carries the
  query as an editable **Matches** filter condition. Saved searches cover mail
  synced to this Mac. (#514)

- Views can now filter on full message text: the new **Matches** condition
  searches the same index as the search box — subject, sender, and message
  bodies — with the same word-prefix matching, and can be negated and combined
  like any other filter. (#514)

- **Paste and Match Style** is now in the Edit menu, bound to the standard
  `⌘⇧V`: pasted text takes on your message's formatting instead of dragging
  along fonts, colors, and links from wherever it was copied. (#511)

- Settings and the welcome tour no longer describe crash dumps as
  "anonymized": a dump is a snapshot of the app's memory and can contain
  message fragments, as the privacy policy states. Crash reports remain off
  by default. (#9)

## 0.8.4 — 2026-08-25

- Links in plain-text messages are now clickable and open in your browser.

- Bare email addresses in plain-text messages are now clickable and open a
  prefilled compose window. (#506)

- Printing a conversation now keeps the links in plain-text messages — they
  print underlined and stay clickable in a saved PDF. (#507)

## 0.8.3 — 2026-08-21

- Code blocks in the composer get a proper language chip — a bordered, chevroned control you can filter by typing — and no longer indent every line to make room for it.

## 0.8.2 — 2026-08-21

- The composer's `/` menu now finds blocks by the markdown token it shows or
  by common names — `/#`, `/h1`, `/todo`, `/hr` all work — and snippets and
  blocks are grouped under labels. "To-do list" is now called
  "Task list". (#462)

- Code blocks in the composer now have syntax highlighting: the language is
  auto-detected as you type, or pick one from the selector on the block. The
  colors ship inside the sent email too, so recipients see the same
  highlighted code. (#461)

## 0.8.1 — 2026-08-15

- Syncing a large batch of changes now shows real progress in the sidebar — a
  filling ring with **Syncing X of Y changes…** — instead of a bare countdown
  that read like a backlog. Small batches keep the simple count. (#448)

- When a **Sync all mail** import lands a large block of old unread mail in
  your inbox, NoMail now says so and offers to clear it: a banner names the
  exact count of unread conversations older than 3 months and marks them all
  read in one click — nothing is moved or deleted. Dismissing the offer keeps
  it dismissed. (#418)

- Turning on **Sync all mail** now runs your imported history through the
  same automatic labeling as recent mail: once the download finishes, the
  archive is classified in the background — with the usual progress readout
  in the AI pill, cancellable at any time — instead of arriving as a wall of
  unlabeled conversations. (#428)

- The welcome tour now asks how much mail should live on your Mac: a new
  card right after the welcome offers **Sync all mail** — the full offline
  archive — with live download progress, instead of leaving that choice
  buried in Settings › Advanced. (#417)

- The **Commands** button in the top bar no longer shows a magnifying glass —
  that glyph now always means searching your mail, never running a command.
  (#475)

- Opening a composer and closing it without typing no longer leaves an empty
  draft behind — in NoMail's Drafts or on the server. Any real edit, even just
  a subject or a recipient, still saves the draft as before. (#471)

## 0.8.0 — 2026-08-14

- Quitting while mail is still syncing — or while a sent message hasn't
  reached the server yet — now asks first, with **Quit**, **Cancel**, and
  **Always Quit**. Quitting when nothing is in flight never asks, and the
  confirmation can be turned back on under Settings › General › **Confirm
  quitting mid-sync**. (#419)

- The first time you close the window, NoMail now asks what closing should
  mean: **Keep running** (the default — mail keeps syncing and notifications
  keep arriving from the menu bar) or **Quit when closed**. Your choice is
  remembered and can be changed anytime in Settings › General under **When
  closing the window**. (#420)

- Calendar is now detection-only: invitations are still spotted and summarized
  at the top of the conversation (with the row pill), but the Google Calendar
  connection, RSVP buttons, and add/remove-event actions have been removed —
  RSVPs sent as bare reply emails didn't read as real calendar actions. The
  Settings › Calendar pane is gone with them. (#442)

- Sent now shows who each conversation went **to** — the recipient's name on
  every row — instead of repeating your own name. (#467)

- The app stays responsive while a large mailbox downloads: syncing now
  leaves most of each second free for scrolling, opening conversations, and
  triage keys instead of hogging the app, and the list refreshes at a calmer
  pace while mail is streaming in. (#470)

- On a brand-new install, NoMail now finishes fetching your mail before
  opening the inbox — with live progress and a **Start using NoMail now**
  button if you'd rather not wait — instead of dropping you into a
  half-loaded, laggy mailbox. (#470)

## 0.7.10 — 2026-08-14

- With **Unread first** on, a conversation you read now drops out of the
  Unread section as soon as you close it, instead of sitting there looking
  unread until the app restarted. While it is open it still keeps its place,
  so the list never re-sorts under you mid-read. (#473)

- Hovering an attachment now reads **Attachment — click to open, or drag to
  save a copy** instead of repeating the file name shown on the chip. (#463)

- The sort chip in the toolbar now reads **Newest first** / **Oldest first**
  instead of a bare "Newest"/"Oldest" — the same phrasing the Settings use.
  (#446)

- The composer's **Remind** control now uses the same reminder configuration
  as the rest of the app: toggling it arms your follow-up default from
  Settings › Reading, and its menu offers the same four horizons plus the same
  **Custom…** picker — counted from when the mail actually sends. The reminder
  pill on a queued send gets the same menu. (#469)

- Turning **Unread first** on or off (or changing the sort or grouping) no
  longer makes the pinned split-inbox sections disappear. Only editing the
  filter itself hides them now, as it always did. (#465)

- Emails with images enabled no longer collapse into a thin scrollable strip
  when an image's server never answers (a blocked tracking pixel is enough).
  The message now shows at its full height right away and grows as images
  arrive — and the keyboard shortcuts keep working while they load. (#464)

## 0.7.9 — 2026-08-14

- The composer's `/` menu now stays fully inside the window: near the bottom of
  a draft it opens above the caret instead of running off-screen, and in a
  window too short for the whole list it scrolls. (#447)

- The Inbox no longer starts with an **Unread** section above the date groups.
  Every view now lists mail newest-first, so a conversation keeps its place in
  the list when it is marked read. The **Unread first** chip in the toolbar
  still turns the section on — pick it and **Update view** to keep it — and
  inboxes that already saved that choice are unchanged. (#445)

- Emails that ask for a font your Mac doesn't have now read in NoMail's own
  sans instead of dropping to a serif typewriter face. Notification mail from
  Google and other design-system senders styles its headings this way, and the
  heading came out looking nothing like the text around it. Printed
  conversations get the same treatment. (#441)

- **Sync all mail** now paces itself against Gmail's limits instead of running
  into them. On a large mailbox the download could stall partway through and
  leave the account showing **Connection error**; it now slows down when Gmail
  asks it to and picks up where it left off. (#449)

- Archiving or trashing the conversation you are reading now closes it and
  returns you to the list, instead of opening the next one. Settings › Reading
  has the old behaviour under **After archiving or trashing › Next
  conversation**, and anyone who already picked a side keeps their choice.

- Keyboard shortcuts now work while you are reading a message. Clicking into an
  email used to strand every key but **Esc**, so **F** to forward or **E** to
  archive did nothing until you closed the conversation and opened it again.
  Scrolling the message and selecting or copying text inside it are unchanged.
  (#443)

- The welcome tour's Views card stops teaching the **G** jump chords once you
  have rebound them. It used to promise *"a chord, then a letter"* whatever your
  keyboard settings said. (#451)

- The welcome tour's illustrations now name the keys you actually use. If you
  had rebound **Archive** or the follow-up reminder, the caption under the
  picture kept teaching the old default while the text above it taught the new
  key. (#439)

- In dark theme, the welcome tour no longer paints light patches on its dark
  illustrations — the **E** key on the keyboard slide and the dismiss ✕ on the
  AI slide. The **E** key's letter and the feedback slide's **Send** label also
  stay legible through the loop instead of fading out after each press. (#438)

- On a large mailbox, the conversation you are reading no longer disappears
  from the list once it is marked read. An old conversation used to drop out of
  the loaded window the moment it stopped counting as unread, taking its row —
  and anything you could still do to it from the list — with it. (#434)

- Settings › About now links to the changelog: **View changelog** opens
  nomailapp.com in your browser, where every release and what changed in it is
  listed — including the one you are running. (#423)

- The welcome tour's follow-ups illustration now draws the reminder pills the
  way conversation rows actually draw them, naming the day and time a reminder
  fires. It had been showing an older, dateless pill. (#426)

- The conversation you are reading now keeps its place in the list. With
  **Unread first** on, opening an old unread conversation used to quietly move
  its row out of the **Unread** section down into its date group, so deleting
  or archiving it scrolled the list months back and left you on unrelated old
  mail. The row now holds its place until you move on. (#421)

- When an account's sign-in is revoked or expires, NoMail now says so plainly:
  the account is marked **Signed out** and offers **Reconnect**, instead of a
  generic sync error that could just as easily have been your Wi-Fi. NoMail also
  stops retrying the dead sign-in in the background until you reconnect. (#427)

- Conversation rows now say when a reminder will fire — **Reminding tomorrow
  09:00** — instead of just naming the date. Hovering the pill reveals
  **Change** and **Cancel**, so a reminder can be re-pointed or called off
  without opening the conversation. (#410)

- A follow-up that has come back now says when it did — **Follow-up today
  09:00** — and hovering its pill turns the whole pill into **Dismiss**, so one
  click clears the follow-up without opening the conversation. (#411)

- The **Unread** section at the top of a view now holds the view's unread mail
  from the start, however old it is. On large mailboxes it used to show only the
  unread threads among the most recent ones and grow as you scrolled, so old
  unread mail stayed hidden and the number never matched the count in the
  sidebar. (#416)

- Settings now take effect the instant you change them. The **View settings**
  toggle shows and hides the filter bar on the click, and options in the
  Settings window apply without the brief pause they used to wait out while
  the change was saved. (#415)

## 0.7.8 — 2026-08-12

- Emails designed as a centered card — most modern newsletters and
  notification mails — now render at their intended width instead of
  stretching across the whole reading pane. (#401)
- Views can now filter on recipients: a **To** condition (contains / doesn't
  contain, matching name or address) joins From in the filter editor. (#400)
- Settings export now includes each account's custom color and label, and
  importing restores them on any install where the same account is
  connected. (#397)
- Closing the last window now truly leaves NoMail running in the menu bar —
  the background new-mail check no longer reopens the inbox on its own. (#395)
- Accounts can be renamed: click the label on an account's card under
  Settings › Accounts to edit it — the new name shows in the switcher, the
  combined inbox and account pickers; clearing it restores the automatic
  domain label. (#394)
- Removing a view's filtering label from a selected conversation now drops it
  from the selection: the bulk bar and select-all checkbox count only visible
  conversations, and bulk actions no longer target mail that left the view.
  (#391)
- New **Density** setting under Settings › Appearance: **Compact** tightens
  conversation rows, the sidebar and the surrounding chrome to fit more mail
  on screen. (#390)
- Text sizes across the app now follow one five-step scale: thread-list
  titles and senders are a touch larger, and menus, toolbars and chips align
  on consistent sizes instead of near-identical half-pixel variants. (#102)
- Warning banners, follow-up chips and status marks now share one consistent
  amber recipe in both themes, success indicators one green, and floating
  panels a unified three-level shadow scale — small visual inconsistencies
  that had crept in across the app are gone. (#102)

## 0.7.7 — 2026-08-10

- Login-code detection no longer mistakes tracking-link gibberish for a code:
  URLs are ignored entirely when scanning for one-time codes, so newsletters
  with "use the code …" wording next to tracking links stop offering a bogus
  code pill. (#382)
- Tips that teach a setting now carry an **Open settings** button that jumps
  straight to the setting's row and highlights it — including the undo-send
  tip, which previously offered no way to change the window it quoted. (#381)
- Messages with fixed-width layouts — Gmail signatures, wide newsletter
  templates — now fit the reading pane: over-wide blocks shrink and their text
  wraps instead of forcing horizontal (and a spurious vertical) scrollbars on
  the message. (#375)
- Attachments sent from Gmail's composer now show up: the attachment row, the
  thread list's paperclip, and forwarding all recognize files that carry a
  Content-ID without being used inline — previously such attachments were
  invisible and silently dropped from forwards. Already-synced mail is fixed on
  the next launch. (#374)

## 0.7.6 — 2026-08-10

- Microsoft accounts now sync attachments: attached files and inline images
  show up on their messages and can be opened and saved — previously every
  attachment on an Outlook/Hotmail account was invisible. (#378)
- Clicking a new-mail notification now opens the announced conversation in a
  view that contains it, instead of just focusing the app. Digest notifications
  ("N new messages") open the newest thread of the batch, and in **All
  inboxes** a notification click no longer switches you to a single account.
  (#372)

## 0.7.5 — 2026-08-10

- Views pinned as Inbox sections now also split the **All inboxes** stream —
  their sections sit at the top of the merged list, labeled with the account.
  Pinned views also appear under **Favourites** in the combined sidebar;
  unpinning removes both. (#371)
- Thread-list checkboxes now line up with the header's select-all box, and row
  content sits a touch further from the list edges — clear of the row
  highlight's rounded corners.

## 0.7.4 — 2026-08-09

- Hovering a conversation now highlights it with a rounded panel inset from
  the list's edges instead of a full-width band; selected and open rows use
  the same shape, as do drafts and outbox rows.
- The thread list no longer paints a blue bar along the current row's left
  edge — neither on the last clicked conversation nor while moving through
  the list with the arrow keys.
- The view header no longer draws a bottom border — the bar sits flush above
  the list for a calmer top edge. The border still appears while searching,
  where it doubles as the search field's focus outline.

## 0.7.3 — 2026-08-09

- The filter-bar toggle in the view header is now a labeled **View settings**
  button sitting right of the notification bell, instead of an unlabeled
  sliders icon. (#360)
- Email-address links in a message now work: clicking a `mailto:` link opens
  a new message with the address — and any subject or body the link carries —
  already filled in. (#341)
- Right-clicking inside a message now offers **Copy Email Address** on
  address links, **Copy Link Address** on web links, and **Copy** on selected
  text. (#341)
- The combined inbox sidebar gains a **Favourites** group: right-click any view
  inside an account's section to add it, and it appears above **Filtered
  views** with its account's label — one click instead of expanding the
  account every time. Right-click again to remove it. (#345)
- The filter/sorting bar can now be hidden with the new **View settings**
  button beside the view name, and the choice is remembered. A blue dot on the
  button warns when a hidden filter is narrowing the list. (#348)
- The select-all checkbox moved from the filter bar to the left of the view
  title, heading the list it selects. Its behavior is unchanged — always
  visible, tri-state, **Select all**/**Deselect all**. (#346)
- The combined inbox no longer paints an account-colored stripe on every row —
  the list reads like a normal thread list. Pinned split-inbox sections keep
  their color stripe. (#339)
- The message header now shows the address a mail was delivered to next to
  the recipient's name — with several accounts or aliases you can see at a
  glance which address it landed on. Printed conversations list every
  recipient in full. (#344)
- Collapsed messages in a conversation now show just the sender's name, like
  the conversation list — the email address no longer crowds the preview text.
  (#343)
- An expanded message in a thread can now be collapsed again — click its
  header to fold it back to the one-line row. (#342)
- The sidebar border shows its resize cursor only when dragging would actually
  change something — a row is cut off or the sidebar is wider than its minimum.
  (#350)
- The Inbox now shows unread mail in an **Unread** section above the date groups
  by default. Turn it off with the **Unread first** toolbar chip and
  **Update view** — inboxes with a saved view customization are untouched. (#338)
- The sidebar can now be widened by dragging its right border — up to the point
  where its longest account or label name fits without truncating. Double-click
  the border to snap back to the default width; the chosen width is remembered.
  (#337)
- A new app icon: a sealed envelope in NoMail blue, drawn in Apple's current
  icon style. On macOS 26 it renders in real Liquid Glass — including the
  system's dark, clear and tinted icon modes — and older macOS versions get the
  matching classic version.

## 0.7.2 — 2026-08-09

- The identity-color picker on account cards in Settings is now one line tall —
  **No color** sits at the start of the swatch row instead of on its own line
  beneath it. (#333)

## 0.7.1 — 2026-08-09

- Follow-up reminders now raise a native **Reminder** notification with the
  thread's subject when they fire — click it to jump to the thread. It shows
  even while the window is focused, and the notifications toggle and sound
  setting apply as usual. (#330)
- Account and view identity colors now come from a dedicated high-contrast
  palette that stays clearly visible in both themes, with every color easy to
  tell apart at a glance. Colors picked from the old palette map to their
  nearest new equivalent automatically. (#329)
- Accounts are now labelled by their email domain — **GMAIL**, **HOTMAIL**,
  **ICLOUD** — in the sidebar, the account switcher and Settings, with the full
  address alongside, so same-named accounts are easy to tell apart. Messages
  you send still carry your name in the From header. (#322)
- In the combined inbox, each row of the sidebar's **Accounts** list now reads
  `GMAIL (you@gmail.com)` instead of the bare address, so several accounts at
  the same provider or with the same local part no longer truncate to the same
  string. (#324)
- Hovering an account row in the combined inbox now shows the provider and the
  account's full email address, even when the sidebar is too narrow to display
  it. (#326)
- Account cards in Settings now show how each account is connected — "Logged
  in with Google", "via IMAP" — as a pill in the card's corner instead of a
  provider tag crowding the account name. (#328)

## 0.7.0 — 2026-08-08

- Copying a detected login code can now also mark the conversation unread or
  move it to Trash (undoable) — choose under **Settings → Reading**. Off by
  default, and it works from both the conversation and the list row. (#295)
- Calendar operations now retry transient Google errors with backoff and give
  up after a deadline, instead of failing on the first hiccup or hanging on a
  dead connection. (#315)
- Fixed a rare race where a notification could be skipped when several
  messages arrived in the same instant. (#312)
- RSVP replies now send reliably when your name or the organizer's contains a
  comma, quotes, or non-ASCII characters — those previously produced an
  invalid reply header. (#309)
- Opening the label popover with many labels and a large selection is
  faster — the label states now come from a single query instead of one per
  label. (#301)
- Invite cards no longer garble event titles, locations, or descriptions
  containing a backslash (e.g. file paths) — the text was previously split at
  the backslash. (#300)
- Inserting a snippet containing a literal placeholder like `{{constructor}}`
  no longer fails — unknown placeholders are left as typed. (#299)
- Sending to a contact whose name contains a backslash no longer produces a
  malformed recipient header that could get the message rejected. (#298)
- Settings backups now restore saved views that filter on the follow-up
  state — importing previously dropped those views silently. (#297)
- Scheduled sends in Drafts and the Outbox now flip to the live "Sends in
  N sec" countdown when they enter their final minute — previously the pill
  could stay on the static "Scheduled" label all the way past the send time.
  (#296)
- The **Feedback** button in the header is now a quiet outline button instead
  of a solid blue one — **Compose** is the only filled-blue action again.
- Dates in the conversation list are a shade darker, making them readable
  without leaning in.
- Compose popout windows now remember their size — a new popout opens at the
  size you last closed one at (kept within your display), instead of always
  the fixed default. (#288)
- New-mail notifications now play the system alert tone. Turn it off under
  **Settings › General › Notification tone** to get the previous silent
  banners. (#281)
- An optional **Send tone** plays a short sound the moment you press Send —
  off by default, on under **Settings › Composing**. (#281)
- Simple text emails now get a small even margin inside the white message
  frame instead of running flush against its edge — most visible in dark
  mode. (#283)
- After a send is refused for a missing recipient, the **To** field no longer
  shows the red error ring and the blue focus border at the same time — the
  focus border takes over while you type. (#277)
- Sending from a popped-out composer now closes that window right away and
  shows the **Undo send** countdown in the main window, which comes to the
  front while the send can still be undone or cancelled. Undoing reopens the
  draft in the main window's compose dock. (#280)
- Label chips in the reading pane now carry a small **×** — remove a label in
  one click, with the usual undo toast, without opening the label menu. (#272)
- An unfinished reply now shows in its conversation as a **Draft** card
  instead of looking like a sent message — click it to pick up where you left
  off in the composer. (#279)
- The **login code** pill now appears on a conversation's row the moment the
  mail arrives when the subject or preview text carries the code, instead of
  waiting for the message body to download. (#268)
- The local database no longer grows without bound: the internal event log
  that feeds new-mail notifications is now pruned to the last 30 days on each
  launch. (#262)
- Forwarded sign-in mails now show their **Copy login code** pill: a forward
  whose whole body is quoted history is scanned as the message itself, while
  replies still never resurface a code from the quoted history below a fresh
  answer. (#267)
- Old unread mail no longer re-fires its notification on every app launch —
  the new-mail checkpoint now survives restarts. Mail that arrived while the
  app was closed still notifies once on the next launch. (#261)
- Opening a conversation now shows all of its labels as chips under the
  subject, so you can confirm a label was applied without scanning the list —
  the row keeps its compact `+N` overflow, the reading pane shows the full
  set. (#260)
- The follow-up reminder default (Settings › Reading) now offers **Custom…**:
  pick an amount, a unit from hours to years, and a time of day. `⇧H` then
  always arms that span at that time. (#256, #275)
- The **Copy login code** pill now also recognizes lowercase codes and mails
  that introduce the code imperatively — "enter the below code", "Gib den
  folgenden Code ein" — the way Ryanair and similar senders write their
  sign-in mails. (#264)
- Sign-in mails from Booking.com — and any sender whose name is itself a
  commerce word — now get their **Copy login code** pill: the brand name no
  longer counts as shopping context that suppresses the code detection. (#258)
- Accepting a suggested label now always shows the result: the new label
  becomes a visible chip on the row, and if it can't be applied a toast
  explains why. Deleting a label also removes its pending suggestions. (#254)
- Discarding a draft that had already synced to the server now removes it
  from Drafts in one step — no more ghost copy to delete a second time, and
  none left behind after moving a draft to another account. (#251)
- Attaching the same file twice now adds it again as `name (1).ext` instead of
  silently doing nothing, and attachments that would share a filename — two
  `invoice.pdf` from different folders, say — are automatically renamed apart
  so both chips (and the sent mail) stay tellable. (#249)
- Labels created by the label helper now re-learn from the mail the first
  organize pass actually filed, so their accuracy reflects your real mail
  rather than the wizard's few examples. While setup runs, the AI panel marks
  them **New** instead of asking for more examples. (#242)
- With more than one account connected, the Settings panes that edit a single
  account — Labels, your signature in Composing, and sync options in
  Advanced — now show an **Applies to** header naming that account, with a
  switcher to retarget them without leaving Settings. (#248)
- **Rebuild local database** now asks for confirmation in a dialog and lives
  on the account card in Settings › Accounts, so it always names the account
  it acts on. Deleting a snippet asks first too. (#248)
- The On/Off-style toggles in Settings now announce themselves to screen
  readers as option groups with a checked state, take a single Tab stop, and
  move their selection with the arrow keys. (#248)
- Keyboard shortcuts can now be rebound without a mouse: command rows in
  Settings › Shortcuts are focusable, **Enter** starts recording, and the
  edit and reset affordances show on keyboard focus as well as hover. (#248)
- **Mark as read when opened** now reads as one scale — **Right away** /
  **After 3 s** / **Never** — instead of On / 3 secs / Off, where "On"
  secretly meant "after half a second". (#248)
- Settings rows that depend on another setting — the sending-toast options
  under **Undo send**, the summarize scope under auto-summarize — now dim
  with a note saying why instead of doing nothing or disappearing, and they
  keep showing up in settings search. (#248)
- Closing Settings with **Escape** while editing your signature no longer
  silently drops the edit — it saves on close, and when retargeting the pane
  to another account. (#248)
- Settings polish: the General pane groups its rows under **Appearance**,
  **Behavior**, and **System**; pressing **Escape** with a label or account
  color picker open now closes the picker instead of all of Settings; and
  buttons across the panes share one style with a visible keyboard focus
  ring. (#248)
- The label helper can now be re-run any time: **Review labels with AI** in
  Settings › Labels proposes only what's new — labels for mail your current
  set doesn't cover, and opt-in merges that fold two overlapping labels into
  one, moving every conversation over before the duplicate is deleted. (#241)
- The welcome tour now covers follow-up reminders: a new Follow-ups card shows
  how **⇧H** arms a reminder that resurfaces a thread if nobody replies, and
  lets you pick your default horizon right on the card. (#236)
- The account switcher now surfaces unread mail elsewhere: a quiet line
  beneath it jumps to the other inbox with mail waiting, and the menu shows a
  count on each account plus a total on **All inboxes**. (#240)
- NoMail can now set up labels for you: after a new account syncs, a banner
  offers to scan the inbox and propose a label set — review it, then one click
  creates the labels and organizes your existing mail. Also available from
  Settings › Labels. (#168)
- Reloading the window now takes **⌘⇧R** (`Ctrl+Shift+R` on Windows/Linux)
  instead of ⌘R, so it can't happen by accident. (#238)

## 0.6.1 — 2026-08-06

- Maintenance release. No user-facing changes since 0.6.0 — internal test and
  documentation updates only.

## 0.6.0 — 2026-08-06

- Release notes are easier to read: **bold** and `keys` now render properly in
  "What's new" and Settings › About, and internal issue numbers no longer
  appear in them.
- The sidebar's update pill now shows what it wants at a glance: a ready
  update gets a highlighted row with **Restart…**, an update on offer shows
  **Download…**, and a download in progress shows a progress ring with a live
  percentage. (#234)

## 0.5.0 — 2026-08-06

### Added

- Mail in the Trash can now be deleted for good. Until now the Trash was a one-way holding
  pen: everything you binned stayed there forever, and the only way out was back. A binned
  conversation now offers **Delete forever** — on its row, in the reading pane, in a
  popped-out window, in the right-click menu and above a ticked selection — behind a
  confirmation, and with no Undo, because there is nothing to undo. It works on IMAP
  accounts (iCloud and the like), on Fastmail, and on Outlook — where it uses the deep
  delete that Exchange keeps beyond "Recover deleted items", so gone means gone; on Gmail
  the action doesn't appear at all rather than appearing and failing, since Gmail can't
  erase mail with the access NoMail asks for today. One caveat the wording is honest
  about: some IMAP servers clear deleted mail on their own schedule, so the conversation
  leaves NoMail immediately but may linger briefly on the server (#228, #230)

- Tips now teach the things that hide behind a setting. Until now they covered three
  features, so the rest of what NoMail can do only turned up if you went looking in
  Settings. Three new ones appear at the moment they'd help: that Send holds your
  message for a few seconds and the toast can pull it back, that opened mail can wait
  three seconds before it counts as read (offered when you put something back to
  unread), and that a reply can open in its own window instead of the docked panel.
  Each carries a button that makes the change, and the one-tip-per-launch pace is
  unchanged (#227)

- Right-clicking a conversation in the list now offers everything the open conversation's
  ⋯ menu does. Until now the row menu had two entries at most — "Print…", plus "Not spam"
  if you happened to be in the Spam view — so reporting junk, moving mail back to the
  Inbox or saving a copy meant opening the thread first, even though the list is where
  triage actually happens. Both menus now read from one definition: Reply, Reply all and
  Forward, then Move to Inbox and Report spam (or Not spam), then Download (.eml) and
  Print… A reply from the row menu answers the conversation you right-clicked, not the one
  you happen to have open. Which entries appear now follows the conversation rather than
  the view you found it in, so a junk mail turned up by search offers "Not spam" instead
  of "Report spam" (#219)

- A sign-in code now shows on its row in the message list, so copying one no longer costs
  an open. The list is where you are while you wait for the mail, and the code is right
  there when it lands: the row reads `Code: 847213`, hovering it offers Copy, and clicking
  copies without opening the thread. Codes stop showing after a day, by which time they
  have long expired — nothing lingers in the list that someone could read over your
  shoulder and still use (#210)

- A Follow-ups view in the sidebar answers "what am I still waiting on a reply for?"
  in one screen. Until now a follow-up reminder only showed on its own row, so the only
  way to see everything outstanding was to scroll the Inbox — and a thread you archived
  before the reminder came back was invisible entirely. The new view collects every
  thread with a follow-up, whether it is still counting down or has already resurfaced,
  archived ones included, and a thread drops out of it the moment the reply lands or you
  clear the reminder. Press `g f` to jump there (#209)

- A reply now retires a follow-up that had already come back. Before, once a reminder
  had resurfaced a thread, the amber "Follow-up" pill kept insisting there was no reply
  even after one arrived, until you dismissed it by hand (#209)

- A follow-up that comes back now says how long it has been waiting. The amber banner
  on the conversation used to read "no reply since you set a reminder", which told you
  nothing you didn't already know; it now names the date and time of the message the
  silence is measured from — "Follow-up — no reply since Mon, Aug 3, 14:20" — so a
  two-day wait is distinguishable from a two-week one without scrolling the thread (#208)

- Sign-in mails hand you the code. Open one and NoMail reads the verification code out
  of the message and puts it above the body with a Copy button, so the six digits you
  came for are one click instead of a careful drag across the mail. It only appears when
  the message really is offering a login code — a booking reference, an order number or
  a promo code doesn't get one — and the code stays selectable by hand either way (#205)

- Changed your mind about a reminder you set while writing? The "Reminder" pill on a
  queued send, in Drafts and in the Outbox, now opens the same horizons the composer
  offered — next morning, in 3 days, in a week, in 2 weeks — plus Don't remind. Until
  now the pill could only drop the reminder outright, which meant a scheduled send
  sitting there for days had no way to have its chase moved short of cancelling the
  send. Picking a new horizon leaves the mail exactly where it is in the queue. If the
  message has already gone out in the meantime, the pill says so and points you at the
  conversation, where the reminder now lives (#198)

- A draft in its own window can come back. The composer window's footer carries a
  button that returns the message to the compose dock in the main window, so popping
  one out is no longer a one-way trip you undo by closing the window and hunting the
  row down in Drafts. Everything you typed comes with it, right up to the last
  keystroke, and the window closes behind it (#191)

- If you write in windows, NoMail can start you there. Settings › Composing now has
  Compose opens in: keep the panel docked to the bottom right, or have C and every
  reply open the message in its own window straight away — no docked panel, no second
  click. Replying twice to the same conversation raises the window you already have
  rather than starting another draft, and a draft opened this way now carries your
  signature and the quoted history from the first keystroke (#192)

- ⇧H no longer always means tomorrow. Settings › Reading now carries a Follow-up
  reminder choice — tomorrow, in 3 days, next week or in 2 weeks — and ⇧H arms
  whichever one you pick. The command menu names it too, so the entry reads "Remind
  me in 3 days if no reply", and the confirmation gives the date it settled on
  instead of the word "tomorrow". "Remind me…" still picks a one-off time for a
  single conversation (#197)

- The Remind toggle in the composer footer can now be given a horizon. Clicking it
  still arms the next morning in one go; the chevron beside it offers in 3 days, in a
  week, or in 2 weeks instead. The choice counts from the moment the mail actually
  goes out, so it holds for a send scheduled days ahead, and the Reminder pill in
  Drafts and the Outbox says which horizon is waiting (#189)

- The chip on a conversation with a reminder armed now offers Change alongside Cancel.
  Picking a new time — tomorrow, in three days, next week, or a date of your own —
  happens right where the time is stated, instead of going back out to the command
  menu. It works the same in a conversation you've popped out into its own window,
  which never had the picker at all (#190)

- NoMail now offers the occasional tip: one quiet line above the conversation list
  pointing at something you probably haven't found yet — snoozing a conversation
  until you actually want it back, pinning a view as its own section of the Inbox,
  merging two accounts into a single stream. Never more than one at a time, never
  while you're still finding your feet, and each tip bows out after a few launches
  whether or not you read it. Dismiss clears one for now; Never show tips ends them
  for good, and Settings › General › Tips switches them back on (#5, #194)

- Search no longer pretends mail you archived doesn't exist. Results still lead with
  what the open view holds, but anything the query matches elsewhere now follows under
  an "Elsewhere" heading, and every one of those rows says where it lives — Trash,
  Spam, All mail, Sent, Snoozed. Searching from the Inbox for a receipt you binned
  last week finds it, and tells you it's in the Trash instead of coming back empty
  (#180)

- Google's Gemini joins OpenAI, Anthropic, and xAI in Settings › Intelligence: pick it,
  paste your own API key, and summaries, drafts, and labeling tie-breaks go to Gemini
  instead of the on-device model. Labeling embeddings still never leave your Mac (#142)

- A "remind me if no reply" reminder is no longer a one-way door: while it's armed
  the thread carries a chip with the time it will resurface — in the list and above
  the subject — and a Cancel button next to it calls the whole thing off. "Cancel
  reminder" is in the command menu too. Changing your mind no longer means waiting
  for the reminder to fire (#165)

- A conversation that comes back because nobody replied now says so in the list: it
  carries an amber "Follow-up" pill, the same signal the open conversation has always
  shown above the subject. No more wondering why an old thread is suddenly unread
  again — and asking for a new reminder clears the old one instead of stacking (#179).
  The pill clears itself too: press its × to put the conversation behind you without
  opening it (#186)

- Asking to be reminded if nobody replies is now one click while you write: the composer's
  footer carries a Remind button that lights up when it's armed, and clicking it again calls
  it off. Setting one no longer means opening the send-options menu, which is now purely
  about when the mail goes out (#185)

- A reminder no longer always means tomorrow morning: "Remind me…" in the command menu
  opens a picker with the horizons a chase actually needs — tomorrow, in 3 days, next
  week, in 2 weeks, or any date and time you pick. ⇧H still arms tomorrow 9am on the
  spot, and its confirmation now offers "Change…" if that wasn't the horizon you meant.
  Chasing Friday's contract on Monday no longer means re-arming it every morning (#166)

- Resting on a conversation's hover buttons — star, snooze, archive, trash, label — or on
  its checkmark now names the action and shows the key that does the same thing, in the
  same tidy bubble the open-conversation toolbar has always used (#172)

- A reminder set while writing is now visible on the mail it's waiting for: a queued or
  scheduled send carries a "Reminder" pill next to its send time, in Drafts and in the
  outbox above Sent, and clicking that pill drops the reminder while the mail goes out
  as planned. Changing your mind about a send-later reminder no longer means cancelling
  the send itself and writing the whole thing again (#173)

- A draft no longer has to live in the corner: the composer's header carries a button that
  moves it into a window of its own, so you can write a long reply beside the conversation
  you're answering, keep the inbox in view, or park the draft on a second monitor. It's the
  same draft either way — everything you type keeps autosaving — and asking a draft that
  already has a window to pop out just brings that window forward (#182)

### Fixed

- An action that changes nothing no longer pretends it did. Archiving mail that was
  already archived, starring a starred conversation, binning something already in the
  Trash — such a request used to put up a success toast with an Undo that had nothing
  to take back, and still cost a pointless round-trip to the mail server. The engine
  now notices when a change would change nothing, skips the server call, and stays
  silent; when only part of a selection actually moves, the toast and its Undo cover
  exactly that part (#231)

- "Move to Inbox" no longer appears on conversations it cannot move. Both thread menus —
  a row's right-click and the open conversation's ⋯ — offered it on essentially everything:
  in the Inbox it did nothing at all, and on snoozed or binned mail it said "Conversation
  moved to Inbox", offered you an Undo, and left the conversation exactly where it was,
  because the snooze timer and the Trash both outrank the label it puts back. That one slot
  now holds whichever verb genuinely brings *that* conversation back: "Move to Inbox" on
  archived mail, "Un-snooze" on snoozed mail, "Restore" on binned mail, "Not spam" on junk
  — and nothing at all on mail already in your Inbox, or on your own sent mail. The
  command menu's "Move to Inbox" follows the same rule (#226)

- A conversation already in the Trash no longer offers to move it there. The Trash button
  sat in the reading pane, in a popped-out window, on a row's hover actions and in the bar
  above a ticked selection whether or not the mail was already binned — and clicking it in
  the Trash said "Conversation moved to Trash", offered you an Undo, and moved nothing. The
  button now steps aside wherever the conversation is already there, exactly as `⌫` has,
  and comes back the moment you restore it (#225)

- `e` and the row's hover button now restore a binned conversation instead of archiving it.
  Both used to decide between Archive and Restore by which list you were standing in, so a
  conversation you binned and later found through search — it comes back under "Elsewhere",
  labeled "Trash" — was archived by both: nothing moved, and the toast claimed it had. The
  reading pane could offer you "Restore", tell you the key was `E`, and `E` would archive.
  Both now follow the conversation: hover a binned hit anywhere and the button reads
  "Restore", press `E` and it comes back. With a mixed set of conversations picked out, `E`
  now does nothing rather than guessing which half you meant (#224)

- A conversation you binned can be restored from its own window. Popping one out of the
  Trash used to hand you the inbox's action bar: the first button read "Archive", clicking
  it said "Conversation archived" and left the mail exactly where it was, and the ⋯ menu
  offered "Report spam" on mail already on its way out — so a popped-out window was a dead
  end you could only leave by going back to the main one. The bar now reads "Restore" and
  genuinely takes the conversation out of the Trash, and the menu withholds "Report spam".
  Both now follow the conversation rather than whatever list you opened it from, so a
  binned mail turned up by search offers Restore too (#223)

- Right-clicking one of several ticked conversations now acts on all of them. Ticking four
  and right-clicking one of the four used to report, move or download exactly the one under
  the pointer and leave the other three sitting there — the menu said "Report spam", you
  clicked it, and three conversations you had picked out by hand stayed put with nothing on
  screen admitting it. Every menu entry now names the number it is about to touch — "Report
  4 as spam", "Move 4 to Inbox", "Download 4 (.eml)" — so the count is there before you
  commit to it. Right-clicking a conversation *outside* the ticks still acts on that one
  alone, and either way your ticks survive: closing the menu with Escape costs you nothing.
  Reply, Reply all, Forward and Print… step out of the menu above a single conversation,
  having no sensible meaning across four (#222)

- Double-clicking the filter bar no longer leaves a word highlighted in it. Toggling
  "Unread first" twice, or clicking twice in the empty space beside a chip, used to pick
  out the nearest button's label in the selection colour and leave it there until you
  clicked elsewhere — buttons reading like text you were meant to copy. The bar, the
  dropdown menus and the conversation's action row are all chrome now, and clicking in
  them selects nothing. Typing in the filter's text box is unaffected (#221)

- The view's own ⋯ has moved up beside the view's name, so there is only ever one ⋯ on the
  right edge of the window: the open conversation's. With a mail open the two used to stack
  40px apart on the same line, same dots, nothing saying which was which — and the upper one
  held "Delete view" while the lower one held "Report spam". A slip of the mouse could throw
  away a view you had built while you were trying to flag junk. The bell that governs a
  view's notifications moved with it, since it too is about the view rather than about the
  list; filtering, grouping and sorting stay on the toolbar where they were (#220)

- A search result you are looking at no longer disappears while you read it. Search kept only
  the best 30 matches on screen, and it re-picked those 30 every time your mail changed — so
  opening one hit, which loads its text and reshuffles how well everything else scores, could
  quietly push a result at the bottom of the list out of it. Nothing said so; a match that
  vanished looked exactly like mail you never had. Results now stay put until they genuinely
  stop matching what you typed, and a search across several accounts gets a full set of
  matches from each mailbox instead of thirty shared between them (#218)

- Signing an account out now takes everything it left on this machine with it. Removing an
  account cleared its mail but quietly kept the rest — the views you had made for it, your
  grouping and sorting choices, half-written drafts, calendar invitations, and anything still
  queued against it. None of it was reachable from the app again and nothing ever cleaned it
  up, so a profile that had connected and dropped a few accounts carried all of them for good.
  One of those leftovers, a queued draft deletion, quietly retried and failed on every launch.
  Upgrading clears out what earlier sign-outs left behind; views and settings that belong to
  the combined inbox rather than to one account stay exactly as they are (#217)

- Search results now hold their order while you read them. Opening a hit used to shuffle the
  list a second or two later, and not just the row you opened: everything around it moved too,
  so after reading one result you couldn't find your place to open the next, and `j`/`k` from
  where you left off landed somewhere unrelated. Results still stay live — a hit you archive
  or label still updates in place, and mail that arrives while the search is open still shows
  up — but nothing that is already on screen changes position any more. Anything genuinely new
  joins the bottom of the list, and typing another character ranks the results afresh (#215)

- Throwing a thread away now takes its follow-up and its snooze with it. A reminder set on a
  thread you later trashed — or one the server deleted out from under you — kept counting
  down, and when it came back it left a note on a conversation you could no longer open to
  clear it. Trashing a thread now calls off whatever was scheduled against it, and reminders
  left over from before are cleaned up once when you upgrade. Untrashing doesn't re-arm a
  reminder the trash cancelled — set it again if you still want it (#214)

- A draft that is already on its way no longer opens as a composer you can type into. Picking
  one out of Drafts — a send counting down, or one scheduled for next week — handed you an
  ordinary editor, and every keystroke in it was thrown away the moment it tried to save: the
  outgoing message is assembled when it actually goes out, so NoMail refuses to rewrite it, and
  nothing on screen said so. Clicking such a draft now tells you the send is queued and leaves
  you at the row, where Cancel is the way back to a draft you can edit. And a composer that
  can't save what you type now says as much across the top instead of taking it anyway (#212)

- A composer window that reloads mid-countdown comes back as the send, not as the draft.
  Sending from a window leaves it up for the length of the undo window, because the
  countdown is the only place Undo send lives. If that window reloaded in the meantime — a
  crash, the error screen's Reload button, ⌘R — it reopened as an ordinary composer for a
  message that was already queued: nothing said a send was in flight, the countdown and its
  Undo send were gone, and the window no longer closed itself. Worse, what you typed into
  it did not stay there. The outgoing mail is assembled at the moment it actually goes out,
  so those edits rode along and the message that arrived was not the one you pressed Send
  on. The window now rebuilds the countdown it was showing, Undo send and all, and a draft
  with a send queued against it can no longer be written to from anywhere (#207)

- Copy buttons actually copy. Copying the version from Settings › About, the details
  from the crash screen, or the sign-in link during setup all said "Copied" while
  leaving the clipboard untouched — installed builds were refused the clipboard
  outright, so only the develop-time app ever worked. Copying now goes through the
  app itself, and a button that can't copy no longer claims it did (#205)

- Replying right after sending starts the reply, and reloading no longer loses your
  open composers. With Compose opens in set to Its own window, hitting R on a
  conversation you had just sent from raised the window that was still counting down
  the undo — a frame with nothing in it but the toast — and wrote no reply at all.
  That window is now left to close itself and the reply opens as it should. The other
  way round: after the main window reloaded — a crash, Reload, the error screen's
  button — NoMail forgot which conversations already had a composer open and replying
  started a second one beside the first. It remembers across a reload now (#201)

- A mail link, a notification or a draft coming back from its own window no longer
  vanishes when the timing is unlucky. If the NoMail window happened to be reloading —
  after a crash, after Reload, after the error screen's button — anything the system
  handed it in that moment was dropped: a mailto: link opened no message, a notification
  click went nowhere, and Pop in closed the composer's window without docking the draft.
  All three now arrive as soon as the window is back. Open NoMail from the menu bar and
  the dock icon also bring back the inbox again, instead of raising a popped-out
  composer and leaving you with no way to it (#202)

- Turning Unified inbox off now takes ⌘0 with it, straight away. With more than one
  account signed in, the "All inboxes" command stayed in the command menu and the
  Shortcuts list after the setting was switched off — and the key still worked — until
  you happened to do something else in the inbox; switching it back on left the command
  missing the same way. Both directions now land the moment you make the change (#200)

- Messages no longer stretch on and on. Mail built on a full-height stylesheet — payment
  receipts and most marketing templates — made the white message frame keep growing
  downward, burying the rest of the conversation and the reply box under thousands of
  pixels of blank space, with nothing you could do about it. A message now stops at its
  own height and stays there (#199)

- The unread number next to Inbox now matches the unread conversations the Inbox is
  actually showing you, and the dock badge agrees with both. If you had a view set to
  skip the Inbox and also pinned as an Inbox section, its mail appeared in the list but
  was subtracted from the count — three places quoting three different numbers at the
  same moment. Pinning a view as a section now settles it: that mail is in your Inbox,
  so it shows there and it counts there. Snoozed conversations no longer turn up in a
  pinned section either (#193)

- The count beside the Inbox title now includes the conversations sitting in its pinned
  sections. With a view set to skip the Inbox and pinned as a section, the header was
  quoting only the conversations below the sections — reading 4 with 6 on screen (#204)

- Accounts you connected with a server address and app password now get the same patience
  limit as the rest: if the mail server accepts a request and then goes quiet, NoMail gives
  up after a spell, drops the dead connection and tries again on a fresh one, instead of
  letting that account's mail stop arriving until you restart. Signing in against a wrong
  server address or port also says so in seconds rather than a minute and a half, and
  fetching a large message or sending one with attachments keeps the long patience it
  needs (#196)

- Clicking a draft that has since been sent or discarded now tells you so, and the
  row leaves the pane. A draft can disappear between the moment the Drafts pane drew
  it and the moment you click it — its scheduled send fired, or you discarded it in
  another window — and until now the click simply did nothing: no composer, no
  message, nothing to distinguish it from a click that missed (#188)

- Opening a draft that lives on the server no longer freezes the rest of the Drafts
  pane. While one draft was being brought down, every other row quietly stopped
  responding to clicks while still looking perfectly clickable — now only the row you
  opened waits, and the others carry on. If the connection stalls partway, the draft
  gives up and says so instead of leaving the pane dead for the rest of the session (#187)

- A stalled connection can no longer hang NoMail indefinitely. Requests to your mail
  provider now give up after a spell and surface as a normal, retryable failure, rather
  than waiting on an answer that is never coming — large attachments still get the long
  patience they need (#187)

- The checkmark on a conversation in the list is easier to hit: clicking just beside it
  now checkmarks the conversation instead of opening it. The mark itself looks the same —
  it just no longer demands pixel-perfect aim (#181)

- The message count on a conversation in the list is now right before you open it. A
  conversation that had gained and lost a message behind the scenes — which happens every
  time a draft in it is saved — could sit there reading one higher than it really was,
  and only corrected itself once you opened it (#183)

- A reminder now stands itself down the moment the reply arrives. Answered conversations
  no longer keep advertising a resurface that will never happen, and you no longer have to
  cancel the reminder by hand to be rid of it. Your own follow-up doesn't count — chasing
  someone again leaves the reminder exactly where it was (#174)

- Dismissing the "Follow-up — no reply" banner now clears it immediately instead of
  leaving it on screen until the next mail arrived

- Checkmarking a conversation and then scrolling away no longer snaps the list back to
  that row a moment later. It was easiest to hit while new mail was still arriving (#176)

- Discarding a draft no longer leaves a stray item stuck in the outbox. The draft was
  deleted correctly, but a queued upload for it was re-created on the way out and then
  had nothing left to upload (#177)

- A draft that can't be saved no longer traps you in the composer. If saving fails on the
  way out, the panel now says so and offers a way to close anyway, instead of sitting
  there ignoring Escape and every other shortcut with nothing to explain why. Opening a
  draft and closing it again without typing anything also no longer rewrites it (#178)

- A keyboard shortcut pressed in the instant after closing a composer no longer goes
  nowhere. Hitting Escape and immediately typing `g d` could drop the keystroke
  entirely, leaving you sitting in the inbox wondering why nothing happened (#175)

## 0.4.0 — 2026-08-03

### Added

- The view icon picker gained "!" and "!!" priority markers, plus icons for
  deliveries, banking, security notices, school and events — and the grid is now
  laid out by category instead of in one arbitrary run, so the icon you want is
  where you'd expect it. Hovering an icon names it (#153)

- Compose's send menu can now arm a "Remind me if no reply" follow-up: send as
  usual (or schedule it), and if nobody has written back by 9am the next day the
  thread comes back to your inbox with a follow-up banner (#157)

- With "Download automatically" off, the sidebar update pill now announces an
  available update — click for release notes and a Download button — and shows
  quiet download progress until it flips to "restart to update" (#159)

- "Mark as read when opened" can now wait 3 seconds — a middle option between
  the half-second default and Off, so skimming a conversation doesn't mark it
  read before you've decided to read it (#123)

- Control over update downloads: a "Download automatically" toggle in
  Settings › About, and with it off NoMail still checks for updates and offers
  a Download button there instead. The About pane now also shows live update
  state — available, download progress, and "restart to install" — without
  needing to click "Check for updates".

- Releases now carry release notes: the GitHub release body, the updater feed,
  and the app itself show what changed in each version.
- Updates announce themselves: a sidebar pill offers "Restart now" once an
  update finishes downloading (restarting installs it immediately), and after
  updating, "What's new" shows this version's notes once. Checking for updates
  in Settings › About now also lists what the new version changes.

### Changed

- Taking a label off a thread in Gmail now teaches NoMail the same "not this
  one" lesson that removing it in the app does, so it stops suggesting a label
  you've already rejected elsewhere. Guarded so that scripts, filters, and
  deleting a label outright don't get mistaken for you changing your mind
  (#151)

- The sort control in the toolbar now reads as one chip: the ▾ sits inside it
  at the same height as its label rather than floating between neighbours as a
  smaller button, and the row's icons are all one size. Each button's label
  now also lines up with its icon on non-retina displays, where it used to
  sit a pixel high (#164)
- The view color button in the toolbar is now a labeled chip like its
  neighbors — "Color" when no color is set, the color's name (e.g. "Mint")
  when one is — instead of a bare circle you had to hover to identify (#163)

### Fixed

- Keyboard focus now outlines the whole field in the command menu, the
  shortcuts and mail searches, and compose's recipient and subject rows —
  previously the ring hugged the text and floated inside the field's own box.
  Clicking into those fields also tints their border, so they show where you
  are with the mouse too (#167)
- Keyboard focus on the Settings search field now draws a single ring around
  the field instead of two nested blue rectangles. Text fields elsewhere get
  the same treatment — one crisp ring that follows the field's rounded
  corners, not a ring floating inside or beside the border (#161)
- Color pickers now announce their swatches by name ("Red", "Mint", …) and
  mark the current selection for screen readers, and the label color button in
  Settings › Labels speaks its purpose instead of reading as an unnamed
  button (#162)
- The select-all checkbox in the toolbar now announces its action ("Select
  all N" / "Deselect all") to screen readers instead of reading as an unnamed
  button (#160)
- Adding a second account no longer brings back a dismissed "Getting started"
  checklist or resets its progress, and the welcome tour can't auto-open twice
  in one session (#138)
- AI thread summaries now speak to you — "Ana confirmed your booking", never a
  third-person narration of you by name — and distinguish mail addressed to you
  from mail you were only Cc'd on (#137)
- Rebinding, unbinding, or cancelling a shortcut edit in Settings › Shortcuts
  no longer scrolls the list back to the top — you stay on the row you just
  edited (#136)
- The sidebar no longer shows an empty band above Settings when there is no
  update to announce; dismissing "What's new" removes the pill's row entirely
  (#158)
- Hovering a snippet or shortcut row in Settings no longer shifts the controls
  under your cursor — the delete and reset buttons now keep their place, so
  aiming at a row's edge can't land on the wrong button (#155)
- The view color button in the toolbar now announces itself to screen readers
  instead of reading as an unnamed button (#152)

## 0.3.0 — 2026-08-03

### Added

- Icon picker for custom views, opened from the sidebar row icon (#139)
- Optional divider lines between thread-list rows (#141)
- Settings export/import from Settings › Advanced; inbox views travel in the
  backup (#107, #108)
- Send now on the undo-send countdown chip and the sending toast (#120, #124)
- "Set as default email app" control in Settings, plus a proactive banner when
  NoMail isn't the default (#133, #134)
- Per-account sync health surfaced in the combined inbox (#112)

### Changed

- One view menu now backs both the toolbar and sidebar entry points (#140)
- Keyboard hints render as key chips across search, the compose bubble menu,
  and the bulk-action bar (#106, #113, #127)
- The welcome tour can be paused and resumed; refreshed slides and Getting
  started checklist (#126)
- Wider reading-pane message container (#129)

### Fixed

- Auto-labeling keeps learning: manual and external label adds teach the
  classifier, server-deleted labels are pruned, and label memory stays plastic
  over time (#130, #146, #147, #148, #149, #150)
- Large syncs no longer stall the app; missing messages in a thread no longer
  abort hydration (#121, #122)
- Similar recipient suggestions are visually distinguishable (#117)
- Scheduled-draft rows keep their Cancel button from shifting the row (#120)
- Stable download filenames so the latest-release links never break (#116)

## 0.2.0 — 2026-07-31

### Added

- Markdown-style rich-text compose editor: headings, lists, to-dos, quotes, code,
  and a formatting bubble menu (#98)
- "Not spam" action in the Spam view (#95)

### Changed

- Polished AI provider setup and onboarding (#96)
- Unverified Yahoo and GMX presets hidden until verified (#33)

### Fixed

- One-click unsubscribe now uses the RFC 8058 POST flow instead of visiting the
  link (#110)
- Cmd/Ctrl+A selects all conversations in the current view (#115)
- To-do lists survive draft save and reopen (#98)
- Spam actions apply to the thread you're reading (#95)
- Label views show only mail with that label across all providers (#100)
- Search results stay live while triaging (#103)
- The sync warning clears when an account is reconnected (#99)

## 0.1.2 — 2026-07-30

### Fixed

- Packaged builds use their own profile, so they no longer collide with
  development data
- Release pipeline: both architecture builds share one draft release (#7)

## 0.1.1 — 2026-07-30

### Fixed

- Release pipeline: version tags now trigger the release build (#7)

## 0.1.0 — 2026-07-30

First release.

### Added

- Accounts: Gmail, Outlook/Hotmail, Fastmail (JMAP), and generic IMAP, with
  multi-account and a combined inbox
- Keyboard-first triage: archive, delete, labels, snooze, undo, and an
  editable-shortcut command system
- Compose: rich editor with signatures, snippets, slash menu, scheduled send,
  drafts, and attachments (including drag & drop and inline images)
- Views engine: saved views, search, split inbox, filters, view colors
- Local AI: bundled model for auto-labeling and summaries, fully on-device
- Desktop integration: notifications, tray, snooze reminders, .eml export,
  opt-in crash reporter
- Auto-updates via the public releases feed
