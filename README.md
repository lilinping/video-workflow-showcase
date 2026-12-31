<a id="speakgo-video-workflow-showcase-from-brief-to-review-cut"></a>
# SpeakGo Video Workflow Showcase

**A video review kit for creators, clients and editors who need to describe a change and check it across different cuts.**

[简体中文](README.zh-CN.md) · [Watch the landscape cut](SpeakGo-Video-System-v2.mp4) · [Watch the portrait cut](SpeakGo-Video-Workflow-90s.mp4) · [Copy the review sheet](review-sheet.md)

The same action appears at different times in the two edits. A timestamp alone can send the editor to the wrong shot. Open both demos in any video player to practice matching each timestamp to the right file.

| Included | What you can do with it |
| --- | --- |
| [Landscape walkthrough · 90 s](SpeakGo-Video-System-v2.mp4) | Spot a continuity error and compare the original and revised shots side by side. |
| [Portrait walkthrough · 90 s](SpeakGo-Video-Workflow-90s.mp4) | Find the same action in a different edit and check that the fix holds. |
| [Bilingual review sheet](review-sheet.md) | Copy the blank form for your project. The filled example shows how to request a change, protect the rest of the shot and record the result. |
| [Illustrated guide in Chinese](SpeakGo-视频制作与运营-演示使用说明.pdf) | Match the time printed inside a lesson to the time shown by the video player. |

**Related projects.** This repository gives you finished examples to review. The [studio skill catalog](https://video.morain.xin/#skills) explains what each of the six core video production skills does. [Video Skill Studio](https://github.com/lilinping/auto-video-website) helps clients and production teams track briefs, quotes and deliveries.

[More studio work](https://video.morain.xin/#works) · [How production works](https://video.morain.xin/#process)

<a id="can-the-editor-find-the-extra-piece"></a>
## One action, two timestamps

SpeakGo’s English lesson follows one blue piece from *on* a box to *in* it. The **16.40 s** label on screen is measured from the start of the lesson. The player starts counting from the beginning of each walkthrough.

| Open the demo | Seek to 00:16.40 | Use the player time for this cut |
| --- | --- | --- |
| [Landscape](SpeakGo-Video-System-v2.mp4) | Three storyboard panels | **00:47** shows the deliberate error. One blue piece is on the table and another is in the box. |
| [Portrait](SpeakGo-Video-Workflow-90s.mp4) | Six storyboard panels | **00:41.40** shows the revised action. Only the piece in the box remains. |

On the [review sheet](review-sheet.md), pair each filename with its own player time. A and B are the before and after views **inside the landscape video**. The portrait video gives you a second place to check the corrected move.

## Review this cut

Open [the landscape walkthrough](SpeakGo-Video-System-v2.mp4). If GitHub shows only the file page, download the MP4 and open it locally. Play the move once at normal speed. Then pause at these three points and check the tabletop and the box together.

| Player time | What to look for |
| --- | --- |
| **00:45** | One piece on the table. The open box is empty. |
| **00:47** | The hand has moved a piece into the box. A second piece remains on the table. The label **16.40** is the time inside the lesson. |
| **00:55** | Compare the two panels. A has two pieces. B has one in the box and none on the table. |

Copy the blank table in the [review sheet](review-sheet.md), fill in the filename, time and change, then compare your request with this one.

> **SpeakGo-Video-System-v2.mp4 · 00:47**
>
> At 00:45 there’s one blue piece. At 00:47 I can see two. Remove the extra one on the table. Keep the hand movement and the piece in the box. Replay the move through the moment the hand leaves. The table should be empty and the box should contain one piece.

**Try the other cut.** In the [portrait walkthrough](SpeakGo-Video-Workflow-90s.mp4), the lesson starts at **00:25**. Add 16.40 seconds to get **00:41.40** on the player. Record the result against that file. The box holds one piece and the table is clear. Page 3 of the [Chinese guide](SpeakGo-视频制作与运营-演示使用说明.pdf) explains the offset.

To practice taking a fictional brief and tracking its review, try [Video Skill Studio](https://github.com/lilinping/auto-video-website) separately. This exercise works with a player alone.

## The idea

Why does one extra piece matter? A learner needs to see the same object move from *on* the box to *in* it. With two pieces, the viewer could think the hand picked up a different one. The opening pairs excerpts from two briefs that call for different review questions.

| Brief | What the editor made | What to watch for |
| --- | --- | --- |
| Help a beginner distinguish *on* from *in*. | A 30-second portrait lesson with synthesized English speech and bilingual captions. | The lesson shows two positions, asks “Is it on or in?”, leaves 2.8 seconds to answer and checks understanding with a new example. |
| Show a blue star lighting up a town. | A 15-second landscape animation with Chinese captions and an original score. | The town starts dark. The star arrives. Windows light up one at a time, in rhythm with the music. |

For your own review, name the action that carries the idea. After a revision, check the reported moment and its surrounding shots. Play the full delivery version with sound before signing off.

## Demo and verification notes

In the 2.4-second repair window, the original demo notes report that a color check flagged **34 of 60 frames before the edit and 0 of 60 after**. It looked for blue on the table and in the box at the same time. It tells you where to look. You still need to watch the hand move. A different scene needs its own check. The publishing and analytics examples illustrate a method. They contain no live campaign data.

### Can I preview a scene without video plugins?

You can watch both published MP4s in a local player. A separate v0.3 prototype also demonstrated frame seeking and caption timing without Remotion or HyperFrames. Its FFmpeg export test produced a silent four-second portrait clip at 25 fps (100 frames). That export used subtitle rendering and H.264 encoding. The prototype and export tools are outside this repository.

### What the current skill actually did

The original notes describe a separate planning test on two sample briefs. The lesson plan included voice and listening checks. The story had no voiceover to check. Four valid checks passed and eight incomplete or mismatched cases were rejected, including one that skipped a second review. Those results concern planning and review requirements. They provide no evidence of rendering, publishing or audience reach.

This repository shares finished examples and a guide. It contains no skill installer, generation service or publishing controls. Get permission for the material and destination before publishing anything.

## Credit the cut

Use [CITATION.bib](CITATION.bib) and include the filename, timecode and commit permalink. A short citation for the exercise is `lilinping, SpeakGo Video Workflow Showcase, SpeakGo-Video-System-v2.mp4, 00:47`.

If you watched [SpeakGo-Video-Workflow-90s.mp4](SpeakGo-Video-Workflow-90s.mp4), cite that filename and its own timecode. Citation does not grant redistribution rights.
