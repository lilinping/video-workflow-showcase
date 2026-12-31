<a id="speakgo-video-workflow-showcase-from-brief-to-review-cut"></a>
# SpeakGo Video Workflow Showcase

**This is a hands-on video review lesson for creators and editors.** Two 90-second videos show how to spot a continuity error, explain the fix and check the revised shot. A video player is all you need.

[简体中文](README.zh-CN.md) · [Watch the landscape cut](SpeakGo-Video-System-v2.mp4) · [Watch the portrait cut](SpeakGo-Video-Workflow-90s.mp4) · [Bilingual review sheet](review-sheet.md)

| What you want to learn | Where to look |
| --- | --- |
| Why does a shot feel wrong? | Compare **00:45** with **00:47** in the landscape cut. A single blue piece appears in two places at once. |
| How do you tell the editor what to fix? | Use the [review sheet](review-sheet.md) to name the file, give a timestamp and say which movement to preserve. |
| Did the fix survive a different edit? | Check the side-by-side view at **00:55** and the matching moment at **00:41.40** in the portrait cut. |

[Illustrated guide in Chinese](SpeakGo-视频制作与运营-演示使用说明.pdf) · [More studio work](https://video.morain.xin/#works) · [How production works](https://video.morain.xin/#process)

## Can the editor find the extra piece?

The label **16.40 s** belongs to the lesson inside the video. Try copying it into the player, then use the time for each cut.

| Open the demo | Seek to 00:16.40 | Use the player time for this cut |
| --- | --- | --- |
| [Landscape](SpeakGo-Video-System-v2.mp4) | Three storyboard panels | **00:47** shows the deliberate error. One blue piece is on the table and another is in the box. |
| [Portrait](SpeakGo-Video-Workflow-90s.mp4) | Six storyboard panels | **00:41.40** shows the revised action. Only the piece in the box remains. |

Put the filename and player time together on the [review sheet](review-sheet.md) so the editor can find the error and check the same action in the other cut.

## Review this cut

Open [the landscape walkthrough](SpeakGo-Video-System-v2.mp4) in a video player. Download it first if GitHub only shows the file page. Use the player clock for these three stops.

| Player time | What to look for |
| --- | --- |
| **00:45** | One piece on the table. The open box is empty. |
| **00:47** | The hand has moved a piece into the box. A second piece remains on the table. The label **16.40** is the time inside the lesson. |
| **00:55** | Compare the two panels. A has two pieces. B has one in the box and none on the table. |

Copy the blank table in the [review sheet](review-sheet.md), fill in the filename, time and change, then compare your request with this one.

> **SpeakGo-Video-System-v2.mp4 · 00:47**
>
> Remove the duplicate on the table. Keep the hand movement and the piece in the box. Replay the move, then check that the table is empty when the hand leaves.

**Try the other cut.** In the [portrait walkthrough](SpeakGo-Video-Workflow-90s.mp4), the lesson starts at **00:25**. For the same lesson time of 16.40 seconds, seek to **00:41.40**. The repaired shot shows a single piece in the box. Page 3 of the [Chinese guide](SpeakGo-视频制作与运营-演示使用说明.pdf) explains that offset.

This exercise needs only a video player. To try the business side of a studio, use [Video Skill Studio](https://github.com/lilinping/auto-video-website) to enter a fictional brief and track its review. The two repositories work independently.

## The idea

A brief should tell the reviewer what to look for. The opening of the walkthrough pairs excerpts from two separate examples.

| Brief | What the editor made | What to watch for |
| --- | --- | --- |
| Help a beginner distinguish *on* from *in*. | A 30-second portrait lesson with synthesized English speech and bilingual captions. | The lesson shows two positions, asks “Is it on or in?”, leaves 2.8 seconds to answer and checks understanding with a new example. |
| Show a blue star lighting up a town. | A 15-second landscape animation with Chinese captions and an original score. | The town starts dark. The star arrives. Windows light up one at a time, in rhythm with the music. |

For your own review, name the action that carries the idea. After a revision, check the reported moment and its surrounding shots. Play the full delivery version with sound before signing off.

## Demo and verification notes

The original demo notes report that a color check flagged **34 of 60 frames before the edit and 0 of 60 after**. It looked for blue in two specific places in that shot. A different scene needs a check suited to its own action.

### Can I preview a scene without video plugins?

You can watch both published MP4s in a local player. A separate v0.3 prototype also demonstrated frame seeking and caption timing without Remotion or HyperFrames. Its FFmpeg export test produced a silent four-second portrait clip at 25 fps (100 frames). That export used subtitle rendering and H.264 encoding. The prototype and export tools are outside this repository.

### What the current skill actually did

The original notes describe a separate planning test on two sample briefs. The lesson plan included voice and listening checks. The story had no voiceover to check. Four valid checks passed and eight incomplete or mismatched cases were rejected. Those results concern planning and review requirements. They provide no evidence of rendering, publishing or audience reach.

This repository shares finished examples and a guide. It contains no skill installer, generation service or publishing controls. Get permission for the material and destination before publishing anything.

## Credit the cut

Use [CITATION.bib](CITATION.bib) and include the filename, timecode and commit permalink. A short citation for the exercise is `lilinping, SpeakGo Video Workflow Showcase, SpeakGo-Video-System-v2.mp4, 00:47`.

If you watched [SpeakGo-Video-Workflow-90s.mp4](SpeakGo-Video-Workflow-90s.mp4), cite that filename and its own timecode. Citation does not grant redistribution rights.
