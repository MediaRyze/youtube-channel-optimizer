# YouTube Channel Optimizer

Six skills for people who run a YouTube channel for a business, a project or themselves. Your AI assistant looks at the channel as a new visitor sees it, writes titles and descriptions, plans longer videos and Shorts, reads your numbers and checks a video before it goes out.

This plugin is independent of YouTube and Google. They do not make, sponsor or endorse it.

"Optimizer" means that the skills find weak places in your channel and prepare repairs. The plugin does not change anything by itself, does not cut videos and does not answer comments.

## How to start

1. Install the plugin.
2. Give the assistant something to work with:
   - **Without a connection:** paste a transcript, notes or your channel description, add screenshots, or export a report from YouTube Studio. That is enough for every skill.
   - **With a connection:** set up an MCP connector for YouTube in your AI app. The assistant can then read your channel or your numbers. Some connectors can also upload videos.
3. Ask a question from the list below. If something is missing, the skill tells you what it needs.

New to this? Start with the channel review.

## What you can ask

- "Review my YouTube channel and tell me what to fix first."
- "Write a title, a description and chapters from this transcript."
- "Plan a ten minute video about how we restore old chairs."
- "Which parts of this long video work as Shorts?"
- "Here is my YouTube Studio export. Why do people not click?"
- "Check this video and schedule it for Thursday at 5 pm."

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `youtube-channel-review` | "What does a new visitor see?" | Up to ten repairs in order, with a new channel description and playlist names |
| `youtube-title-description` | "Texts for this video" | Five title options, thumbnail text, description, chapters and tags |
| `youtube-video-outline` | "Plan my next video" | Promise, opening word for word, parts, ending and shot list |
| `youtube-shorts-script` | "Write a Short" | A script with seconds, or places in a long video with start and end |
| `youtube-results-review` | "How did my videos do?" | Which videos were not clicked, which were clicked and left, and what to repeat |
| `youtube-publish-check` | "Is this ready to upload?" | A list of repairs, a full preview and, after your yes, the upload |

## What data each skill uses

| Data | Skills |
|---|---|
| Channel page, playlists, list of videos, screenshots | `youtube-channel-review` |
| Transcript or notes | `youtube-title-description`, `youtube-video-outline`, `youtube-shorts-script` |
| Numbers from YouTube Studio, as an export or through a connector | `youtube-results-review` |
| Video file, thumbnail and finished texts | `youtube-publish-check` |

Two or three earlier videos or texts that you like help the assistant to write the way you speak.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Only `youtube-publish-check` uploads or schedules a video. It shows you every field first and waits for your clear yes. You answer yourself if a video is made for kids, contains realistic AI content or is paid promotion. The channel review and the title skill can save an approved text if your connector allows it. In all other cases you change texts in YouTube Studio.

These are instructions and not a technical lock, so look at the permissions of your connector. The careful way: upload as private, watch the video once, then publish.

The assistant uses your facts and marks open points "to confirm". Nobody can say in advance how many people will watch.

## If something does not work

- **The tool cannot find your video file:** many connectors need the file at a public https address. You can also upload it by hand with the prepared texts.
- **Numbers do not match older reports:** YouTube has changed how it counts views. The review uses engaged views where they are available.
- **"Too little data":** there are few videos or impressions so far. You then see the numbers without a verdict.
- **Chapters do not appear:** the first time has to be 00:00, with at least three chapters of 10 seconds or more. YouTube does not show them for every channel.
- **A menu has another name:** tell the assistant what you see.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
