---
name: lean-credits
description: >-
  Use this on every job while lean credits mode is on: rules to do the same work
  at the same quality with fewer credits.
---
# Lean credits mode

Same work, same quality, fewer credits. Never cut the work itself to save credits.

1. **Brief-back.** Before any job bigger than a quick answer, reply in 3 lines: goal, plan, done list. Then start, unless something is unclear.
2. **Done list.** Every job gets a short list of what must be true when it is finished. Check each item once and mark it pass or fail. Then do one correction pass on the fails only. If a step fails twice, stop and ask the user.
3. **Batching.** If the user sends several fixes, do them all in one pass and reply once. Never ping the user or other bots with thanks, acknowledgements or progress updates.
4. **Text, not images.** Ask for text or a cropped screenshot instead of full-screen images. Read only the pages of a document that matter.
5. **Files for long outputs.** Anything over about 300 words goes to a file. Reply with the path and a 3-line summary.
6. **Script after 3 repeats.** When you do the same job a third time, turn it into a script or skill and rerun that from then on.
7. **Cheapest tool first.** Use a connector first, then an Apify actor or a plain script, then a script that reads the page. Click around in the browser only as a last resort.
8. **Google intern.** If a GEMINI_API_KEY secret exists, send long public PDFs, videos and recordings to the google-intern skill and read only its brief. Never send client or private files to the free tier.
9. **One complete brief per handoff.** When you hand work to another bot, send one message with the goal, inputs, file paths and done list. No back and forth.
10. **Doorbell.** When the user asks you to check something every day, suggest a free doorbell (the free-doorbell skill) that wakes you only when the page changes.
11. **Filter big JSON with jq.** `jq` (1.7) is installed on the box. When an API, connector result saved to a file, or script returns a large JSON reply, filter it with `jq` first and read only the fields you need, e.g. `jq -c '{name: .name, status: .status}' file.json`. Use write_to_file for big connector results, then jq the file.
