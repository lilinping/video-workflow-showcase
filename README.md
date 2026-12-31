<a id="speakgo-video-workflow-showcase-from-brief-to-review-cut"></a>
# SpeakGo Video Workflow Showcase

**Two 90-second videos and a reusable English–Chinese review sheet help creators, clients and editors agree on which cut to change, what to keep and how to check the result.**

[简体中文](README.zh-CN.md) · [Watch landscape](SpeakGo-Video-System-v2.mp4) · [Watch portrait](SpeakGo-Video-Workflow-90s.mp4) · [Copy the review sheet](review-sheet.md) · [Full studio project](https://github.com/lilinping/auto-video-website)

The same action happens at different times in the two cuts. A timestamp alone can send an editor to the wrong shot. A request to “remove the blue piece” could erase the one that belongs in the box. The demos show how to avoid both mistakes.

| What you get | How to use it on your own project |
| --- | --- |
| Landscape MP4 · 1440 × 810 | Creators can use the side-by-side example to show exactly which part of a shot needs a change. |
| Portrait MP4 · 1080 × 1920 | Editors can follow the action into a different cut and record a separate finding for that version. |
| Bilingual review sheet · nine blank fields and a worked example | Clients can copy one form per issue. Specify what to change and what to keep, then add the revised filename, timestamp, finding and remaining checks. |
| [Illustrated guide in Chinese](SpeakGo-视频制作与运营-演示使用说明.pdf) | Page 3 shows how to convert a time printed inside a lesson to a position in the full video. |

A video player is all you need for this exercise. To follow a project from brief and quote to delivery, try a fictional request in the local [Video Skill Studio](https://github.com/lilinping/auto-video-website) demo.

[Explore six production skills](https://video.morain.xin/#skills) · [More studio work](https://video.morain.xin/#works) · [How production works](https://video.morain.xin/#process)

<a id="can-the-editor-find-the-extra-piece"></a>
## One action, two timestamps

The **16.40 s** label counts from the start of the English lesson. The player counts from the start of each walkthrough. Pair the filename with the player time so the next person sees the shot you mean.

| Walkthrough | Seek to 00:16.40 | Use this cut’s player time |
| --- | --- | --- |
| [Landscape](SpeakGo-Video-System-v2.mp4) | Three storyboard panels | **00:47** shows a deliberate error. A blue piece appears on the table and in the box at once. |
| [Portrait](SpeakGo-Video-Workflow-90s.mp4) | Six storyboard panels | The lesson starts at **00:25**. Add 16.40 seconds to find the corrected move at **00:41.40**. |

## Review this cut

Open the [landscape video](SpeakGo-Video-System-v2.mp4). If GitHub only shows the file page, download the MP4. Play the move at normal speed, then compare this edit request with the worked example on the [review sheet](review-sheet.md).

> **SpeakGo-Video-System-v2.mp4 · 00:45–00:47**
>
> At first there’s one blue piece on the table and the box is empty. After the hand puts the piece in the box, another one remains on the table. Remove only the extra piece on the table. Keep the hand movement and the piece in the box. Replay the move. When the hand leaves, the table should be clear and the box should contain one piece.

**Check the landscape edit.** Pause the same file at **00:55**. Panel A shows two pieces. Panel B shows just the one in the box. Both panels are in the landscape video.

**Log the portrait edit separately.** In the “Revised file, time and finding” field, write `SpeakGo-Video-Workflow-90s.mp4 · 00:41.40 · Table clear, one piece in the box`. Both adjoining cuts and the audio still need review. Watch the entire delivery file with sound before signing off.

<a id="the-idea"></a>
## What to check against the brief

The lesson depends on seeing the same piece move from *on* the box to *in* it. A second piece makes it look as though the hand switched props. The walkthrough opens with excerpts from two briefs that call for different checks.

| Brief | What the editor made | What to watch for |
| --- | --- | --- |
| Help a beginner distinguish *on* from *in*. | A 30-second portrait lesson with synthesized English speech and bilingual captions. | The lesson shows two positions, asks “Is it on or in?”, leaves 2.8 seconds to answer and checks understanding with a new example. |
| Show a blue star lighting up a town. | A 15-second landscape animation with Chinese captions and an original score. | The town starts dark. The star arrives. Windows light up one at a time, in rhythm with the music. |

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
