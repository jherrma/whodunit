# whodunit

A collection of text-based whodunit cases. You play as a private detective; an AI agent acts as the game master, guiding you through locations, suspects, and evidence until you can name the culprit and reconstruct the crime.

## How to play

1. Pick a case file and hand its **entire contents** to an AI agent as its system prompt (or just tell your local ai where to find the file and let it read the file itself).
2. Start playing by writing what your detective does, e.g. "I investigate the drawer" or "I ask the barista what happened."
3. Solve the case by accusing the right person **and** explaining how the crime happened — the AI will only consider the case solved if your reconstruction is complete. Accusing the wrong person ends the game.

### Recommended tools

Use an AI tool with a large context window and a persistent conversation, such as **Claude Desktop** or **Codex Desktop**. These cases can run long, and the game master must remember everything that's been revealed so far — browser-based agents that quietly truncate or summarize older messages will start "forgetting" earlier clues and hallucinating details, which breaks the game. Avoid tools that aggressively trim context.

## Creating your own case

`Instructions Whodunnit.md` describes the full framework: the game rules, the data structure a case file must follow (locations, people, items, solution), and design principles for red herrings, reveal triggers, and alibi consistency. Give this file to an AI agent to have it design a new case in the same format.
