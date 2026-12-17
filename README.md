# SpeakGo Video Workflow Showcase: from brief to review cut

[简体中文](#simplified-chinese) · [Watch the 90-second showcase](SpeakGo-Video-System-v2.mp4)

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

<a id="simplified-chinese"></a>
## 简体中文：从需求到可审成片

告诉我**给谁看、希望观众看完能做什么、片长和横竖屏**。SpeakGo 是一套 AI 视频制作与运营工作流：把目标写成脚本和分镜，制作或整理素材，按动作合成声音、字幕和画面。先交你看样片，指出哪一秒不对，就从那一段查起。

**直接看：[90 秒制作系统演示](SpeakGo-Video-System-v2.mp4)**。开头是同一流程下的两项不同需求，左右都是实际成片摘录，不是一次点击生成两个版本。

| 你给的目标 | 这次交付的样片 |
| --- | --- |
| 帮初学者分清 on 和 in。 | 30 秒竖版双语小课。英文合成语音、双语字幕，提问后留 2.8 秒作答。 |
| 用 15 秒讲一颗蓝星点亮小镇。 | 15 秒横版动画。中文故事字幕，用原创乐音配合亮灯动作。 |

## 脚本不是把需求换个说法

- **双语教学片**：先让观众看到盒面和盒内两种位置，再问 *Is it on or in?*，停 2.8 秒，揭晓答案，最后换一个例子检查他是不是真分清了。
- **横版故事片**：先给出没亮的镇子，再让蓝星进入画面，最后让窗户逐盏亮起来。把「点亮小镇」写成三个能看见的动作，不靠旁白解释。

## 哪一步由技能接管？

Mac 上的现有技能用两份脱敏简报实跑了后期预检。它为两个任务分别生成「剪辑 → 合成 → 审片 → 交付」计划：教学样例有旁白要求，计划就把旁白和补录回听列入；故事样例没有，就不强加。交付不能跳过合成和审片。**4 次正常检查通过，8 次故意缺项被拦截**，包括缺听审、跳过第二遍审片、素材与登记版本不一致、未写验收标准。预检没有渲染或发布两部样片；上面的 90 秒演示和这次实测是两份不同的证据。

**45 秒看质检。** 我们故意在画面里多留一枚蓝片。在 60 帧修订窗口内，按本例的颜色规则同时检查桌面和盒内，修前标出 34 帧、修后 0 帧。它能帮助找到疑点，不能代替看完整片，也不是通用速度或质量承诺。

## 没装视频插件，怎么先看效果？

比如做一道选择题，你想确认答案有没有提前出现。独立版 v0.3 不装 Remotion 或 HyperFrames 也能生成带标题和字幕的离线预览页，按帧定位到揭晓答案前后。导出 MP4 还需要本机有支持字幕渲染和 H.264 编码的 FFmpeg。

另一次独立测试导出了 **4 秒无声竖屏样片（25 帧/秒，共 100 帧）**，不是上面的 90 秒演示。测试只覆盖基础排版和时序，不代表能替代两套工具的高级动效，也还没在 Hermes 中实跑。

素材权利、成片版本、平台和时间由你确认后，再安排发布。演示用原创合成画面，不含真实客户资料或平台操作；没有实际投稿、直播或流量结果。**技能不开放源码。想看自己的题材怎么做，请私信作者，先不用发私有素材。**
