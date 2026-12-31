# Changelog

## 1.5.1

- The pictures in the README show Kove's cards as they are drawn now: a tile per number, the meal with its foods.
- Kept readings live in Journal in the Kove app, so the skills and the README say Journal instead of Insights. No
  tool changed.

## 1.5.0

- A weight for each set in a plan: `save_plan` takes an optional `set_targets` list on an exercise, for sets that
  differ (60, 65, 70 kg). The `kove` and `kove-training-plan` skills say when to send it.

## 1.4.0

- New: `how_kove_works`. Where something is in the Kove app and how to do it, in the person's language. The `kove`
  skill says to call it before telling someone where anything is in Kove, and to name only what it returns.
- Warm-up sets: `log_workout` and `save_plan` take an optional `warmups` list on a movement, and `get_plan` and
  `get_workouts` return them. Kove keeps them apart from the working sets. The `kove` skill's training reference
  says how to send them.

## 1.3.1

- The Kove app's Settings tab is now called You. The README and the `kove` skill send people to You › Account and
  You for their connections and for what Kove remembers. No tool changed.

## 1.3.0

- New: `report_problem`. When Kove fails or the person wants to tell Kove's developer something, the assistant shows
  them the exact report and sends it once they say yes.
- When Kove is still busy with earlier calls it now waits for them instead of refusing; a call it does not run says
  so in plain words. The `kove` skill says what to do.

## 1.2.6

- Kove is in ChatGPT's plugins as Kove Journal. The README's ChatGPT steps start there; pasting one message
  into a chat still works too.
- No skill changed.

## 1.2.5

- The README opens with a quick start: the message to paste, the sign-in, then what to tell your assistant.
- Each release now also appears under Releases on GitHub, with its notes from the changelog.
- The MCP Registry entry moves to 1.0.3 and shows Kove's icon. Kove's server is at the same address.
- No skill changed.

## 1.2.4

- The README's ChatGPT steps: Kove works on every plan, the free one included; paste one message into a chat and
  ChatGPT sets it up as a plugin.
- No skill changed.

## 1.2.3

- The README links Kove's listing on Glama.
- No skill changed, and the MCP Registry entry is unchanged.

## 1.2.2

- The listings say what Kove tracks in the words people search for: calories, macros and workouts. The plugin
  description, the README heading and the keywords changed, and no skill changed.
- The MCP Registry entry moves to 1.0.1 with a new title (Kove Journal) and description. Kove's server is at the
  same address.

## 1.2.1

- The README links the skills' page on skills.sh.
- No skill changed, and the MCP Registry entry is unchanged.

## 1.2.0

- Supersets in plans. `save_plan` groups exercises into a superset with a shared `superset` letter (a coach's
  A1/A2 or B1/B2 reads as its letter), done back to back with no rest between them and one rest after each round:
  `rest_sec` on an exercise in a superset is that rest. `leave_superset` takes an exercise out, and
  `circuit: true` runs the whole plan as one round after another. `get_plan` numbers each superset and states its
  rest after each round.
- The `kove-training-plan` skill and the `kove` skill's training reference teach it: when to use a superset, and
  how to group exercises a plan already has without touching their targets.
- The daily limit on new exercises is 40 (it was 20).
- The MCP Registry entry is unchanged: Kove's server is at the same address.

## 1.1.0

- Recipes made of ingredients. `save_food` takes a recipe's `ingredients`, `servings` and `cooked_weight`
  (and the link it came from): Kove looks every ingredient up and counts each portion, and saving the same link
  again updates that recipe. `get_food` reads a recipe back with its ingredients, each with its figures and what
  it counts from, so the list can be sent back to change one line. A list that would drop most of a recipe is
  refused, with the way to send it whole.
- The `kove` skill's food reference teaches it: when a recipe is a recipe, how to change one, and that the cooked
  weight can be the assistant's estimate, marked as one.
- The MCP Registry entry is unchanged: Kove's server is at the same address.

## 1.0.3

- The README's pictures show each food's protein, carbs and fat under it, as Kove's cards now draw them, on the
  same ramen lunch as kovejournal.com.
- The ChatGPT steps state the plan rules: Business, Enterprise and Edu workspaces can add Kove with writing, Pro
  can only read, and Plus, Go and the free plan cannot add one.
- The skills and the MCP server are unchanged; the manifests change only their version.
- The repository check now also reads the README's links and pictures and the MCP Registry entry
  (`server.json`).

## 1.0.2

- Sharper pictures in the README: Kove's cards were drawn at a third of their resolution. Nothing else changed.

## 1.0.1

- A new README: the one message that connects Kove, the steps for each app (with one-click install for Cursor
  and VS Code), pictures of Kove's cards in an assistant's chat, and how Kove checks a pattern before anyone
  calls it one.
- `assets/social-preview.png` for the repository's link preview.
- The skills, the manifests and the MCP server are unchanged.

## 1.0.0

The first public release.

- The homepage is Kove's setup guide for connecting an assistant, and the README links it.
- `server.json` lists Kove's MCP server in the official MCP Registry as `com.kovejournal/kove`.
- The `kove` skill offers a full copy of the person's data (`export_all`) when they want their whole record or
  an export: one zip they approve in Kove each time, which the assistant downloads once, or they download
  themselves and upload.

## 0.1.0

- First version: the `kove`, `kove-weekly-review` and `kove-training-plan` skills, Kove's MCP server for Claude
  Code, Cursor and any Agent Plugins host, and a Claude Code marketplace in the same repository.
