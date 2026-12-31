# mobile-ai-claude

Offline phone skills for Gemma 4 in Google AI Edge Gallery (Android).

## Phone setup
1. Install Google AI Edge Gallery (Android 12+).
2. On Wi-Fi, download a model: Gemma-4-E2B-it (about 2.6 GB, 8 GB RAM minimum) or Gemma-4-E4B-it (about 3.7 GB, 12 GB RAM minimum).
3. Open the Agent Skills chat, tap **Skills**, and turn on the built-in calendar and notification skills. Turn off the ones you don't use.
4. Tap **+**, then **Load skill from URL**, and enter the skill's folder URL:
   `https://raw.githubusercontent.com/rovicnobleza93-sudo/mobile-ai-claude/main/skills/daily-brief`
5. Turn on airplane mode and test.

For the other skills, change the last part of the URL to the skill's folder name.
Raw links like this work for text-only skills. JavaScript skills need "Import local skill" to work offline.
Updating a skill here does not update the phone. Remove it there and load it again.

## Skills

| Skill | Try saying | Tested offline |
|---|---|---|
| daily-brief | "What's my day look like?" | runs on phone (E2B, Wi-Fi on, empty calendar); airplane mode not tested |
| quick-capture | "Remind me to drink water in 30 minutes" | runs on phone (E2B, Wi-Fi on); airplane mode not tested |
