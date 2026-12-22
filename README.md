# QA assistant

A demonstration of one idea: **an agent that explores a system keeps a map of what it verified, and the next session starts from the map instead of from zero**. It is an illustration of the approach, not a product to install.

## The idea

An agent that investigates a large system from scratch spends most of a session finding its way: which wiki page, which module, which table, which screen. The next session does it again. The assistant writes down the route, not the session.

| Layer | What it holds | Loaded |
|---|---|---|
| Platform index | A stable overview of the areas of the system | at the start of every session |
| Topic bridges | Per topic: keywords, wiki anchors, at most five code entry points, a console or log hint | the index always; one bridge on a keyword match |
| Deep context | A happy-path recipe and its gotchas for one topic | only when the matched bridge points to it |
| Flows | UI flows step by step: action, locator, preconditions, oracle, and who verified it on which build | for the topic at hand |
| Personal trails | Short private notes: a situation and its gotcha | if present; never committed |

## The rules that carry it

- **A map entry is a claim with a signature.** Every flow has a `verified` block: environment, build, date, by whom. A step that failed and was not walked again loses it.
- **Small on purpose.** A bridge holds at most five code paths; a trail is capped at 40 entries of 120 characters. The map points to the source; it does not copy it.
- **Deep context is never preloaded.** It is read once, after a topic match.
- **The person acts, the agent measures.** After a person performs a step in the product, the agent reads the database and the console itself and concludes pass or fail. It does not ask for values it can fetch.
- **Teach, then explore.** In teach mode a person walks a flow and the agent records it. In explore mode the agent walks only verified flows and stops with `MAP_GAP` at a step the map does not have.
- **Write-back ends every session.** New or corrected entries are shown as a short list, entry by entry. A session that learned nothing says so.
- **Look for the known before reporting the new.** Before drafting a defect report the agent searches existing defects by the essence of the symptom and says whether this is new, a variant or a duplicate.

## What comes out

Besides the map: a defect report, a test case or a checklist, as paste-ready text. The assistant never creates tickets itself.

## What is here

| Path | What |
|---|---|
| [.cursor/commands/assistant.md](.cursor/commands/assistant.md) | The command: cold start, modes, investigation order, artifacts, write-back |
| [docs/maps-contract.json](docs/maps-contract.json) | The schemas and the caps of every layer |
| [docs/maps/](docs/maps/) | A synthetic map of a demo shop: index, one bridge, one deep recipe, one flow |
| [docs/trails.example.json](docs/trails.example.json) | The shape of personal trails |

## Related

- [qa-engineer](https://github.com/heatdance/qa-engineer): writes one autotest per session; a spec can start from a verified flow.
- [qa-factory](https://github.com/heatdance/qa-factory): runs the whole delivery cycle.
