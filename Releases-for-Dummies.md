Hi, I'm not up for a well written doc today, so, here's how you release a build.

1. Create a dev -> release PR, ideally called "[Release] Stage [Version]" ie "[Release] Stage 1.4.0" -- [See here for an example.](https://github.com/CombinedArmsGaming/CAFE3/pull/85)
2. Merge it. This will kick off the draft release GitHub Action, which will generate a tag, create a draft release, and attach the release artifacts to it.
3. Find the draft release, tidy it up with change notes, etc, as needed, and then release it!

yayyyy you did it good job 🥳 