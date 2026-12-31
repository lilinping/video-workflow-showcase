<a id="speakgo-video-workflow-showcase-from-brief-to-review-cut"></a>
# SpeakGo Video Workflow Showcase

[简体中文](README.zh-CN.md) · [Watch the 90-second v2 cut](SpeakGo-Video-System-v2.mp4) · [Review guide in Chinese](SpeakGo-视频制作与运营-演示使用说明.pdf)

Practice giving an editor a precise revision request. In this public video demo, a blue piece slides into a box. One version leaves a second copy on the table. Can you tell the editor what to change and how to check the fix?

## Review this cut

1. Open [SpeakGo-Video-System-v2.mp4](SpeakGo-Video-System-v2.mp4) and seek to **00:45**. If GitHub shows a file page, download the MP4 and open it in a local player.
2. Watch the tabletop as the piece enters the box. Pause after it lands. Count the pieces on the table and inside the box in each version.
3. Write one note with the filename, timecode, observed problem and expected result. Compare it with this example.

> **SpeakGo-Video-System-v2.mp4 · 00:45**  
> The blue piece is inside the box, but a copy is still on the table. Remove the copy. Replay the move and check that one piece ends up in the box and none remain on the table.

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

Use [CITATION.bib](CITATION.bib) and include the filename, timecode and commit permalink. A short citation for the exercise is `lilinping, SpeakGo Video Workflow Showcase, SpeakGo-Video-System-v2.mp4, 00:45`.

If you watched [SpeakGo-Video-Workflow-90s.mp4](SpeakGo-Video-Workflow-90s.mp4), cite that filename and its own timecode. Citation does not grant redistribution rights.
