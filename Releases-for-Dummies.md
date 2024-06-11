Hi, I'm not up for a well written doc today, so, here's how you release a build.

0. DID YOU FUCKING UPDATE `version.hpp` YOU FUCKING PIECE OF SHIT!?
1. Create the desired tag, ie `v1.4.2`
2. Create a `develop` -> `release` PR, ideally called `[Release] Stage [Version]` ie `[Release] Stage 1.4.0` -- [See here for an example.](https://github.com/CombinedArmsGaming/CAFE3/pull/85)
3. Merge it. **DO NOT SQUASH OR IT'LL GET FUNKY AND DUMB!** This will kick off the draft release GitHub Action, which will create a draft release, and attach the release artifacts to it.
4. Push an empty commit to `develop` with the new tag.
5. Find the draft release, tidy it up with change notes, etc, as needed, and then release it! (This is the job of the Grand and Exalted King of Versionia)

yayyyy you did it good job 🥳 