# SpeakGo Video Workflow Showcase: from brief to review cut

[简体中文](README.zh-CN.md) · [Watch the 90-second showcase](SpeakGo-Video-System-v2.mp4)

## Review this cut

Open [the v2 cut](SpeakGo-Video-System-v2.mp4) at **00:45**. Follow the blue piece into the box and check whether it is still on the table. Compare the two versions of that shot before reading the [review guide](SpeakGo-视频制作与运营-演示使用说明.pdf).

## The idea

A useful video workflow should turn the viewer's goal into something visible. For a language lesson, give the learner time to answer. For a narrative, show the character's decision and its consequence. Then judge the actual version that is going to be delivered, not the prompt or a different render.

| Stage | What you can inspect in a review |
| --- | --- |
| Brief and storyboard | The intended viewer, their outcome, format and duration; which action or reveal communicates the point. |
| Review cut | Whether the cut, voice, captions and transitions support the intended timing. |
| Targeted revision | What changed around the reported timecode, and what still needs a full playback and listening pass. |

**What is public:** selected demos and explanations of the workflow. **What is private:** the skill implementation, internal prompts, materials and operating accounts. This is not a download or installation page, a live publishing tool or an automation performance benchmark.

## Demo and verification notes

Tell us the audience, the result you want, length and format. This AI video workflow turns a brief into a script, storyboard, assets, sound, captions and a review cut. An edit can start with a timecode rather than a full restart.

[Watch the 90-second walkthrough](SpeakGo-Video-System-v2.mp4). The opening plays two separate examples side by side: a 30-second portrait lesson with synthesized English speech and bilingual captions, and a 15-second landscape animation with an original score. These are illustrative briefs, not client projects or a one-click transformation.

### Can I preview a scene without video plugins?

For a quiz, you might want to check that the answer doesn't appear too soon. The standalone v0.3 prototype can generate an offline preview with titles, captions and frame seeking without Remotion or HyperFrames. MP4 export requires a local FFmpeg build with subtitle rendering and H.264 encoding.

A separate export test produced **4 seconds of silent portrait video (25 fps, 100 frames)**, not the 90-second walkthrough above. This test covered basic layout and timing, not advanced motion effects. We haven't tested the workflow in Hermes yet.

### What the current skill actually did

We ran the existing Mac workflow's preflight on two anonymized briefs. It produced separate edit → assembly → review → delivery plans, added voiceover and pickup listening checks only where the brief called for them, and required assembly and review before delivery. **Four valid checks passed; all eight deliberate omissions or mismatches were rejected**, including missing listening review, skipped second-pass review, a source asset mismatch, and missing acceptance criteria. This run did not render or publish either sample; the walkthrough and this preflight are separate evidence.

The scripts took different approaches: the lesson shows two positions, asks the viewer to choose, pauses for an answer, then checks with a fresh example. The story turns its goal into a visual sequence: dark town, arriving star, one window at a time.

At 00:45, see a deliberately duplicated object. A case-specific color check flagged 34 of the 60 frames in the repair window before the fix and none after. This is a review aid, not a quality guarantee. Publishing requires approval and rights clearance. No real posting, livestream or traffic results are shown. The skill itself remains private; contact the author for a demonstration.


---

## Credit the cut

[Download BibTeX](CITATION.bib). Include the filename, timestamp and a permalink to the version you watched. For example, `lilinping, SpeakGo Video Workflow Showcase, SpeakGo-Video-System-v2.mp4, 00:45`.
