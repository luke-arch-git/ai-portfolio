# 音频与工具来源 · 当答案不再稀缺

成片的声音由旁白、背景音乐、环境声和音效组成。BGM 和音效按 Sound Skill 的流程选材、合成与混音。下列外部素材均可免费使用；本页仍列出作者和许可，便于查对。

## 旁白

- ElevenLabs 文本转语音，音色 henian01（何年本人克隆的声音，标准普通话），模型 `eleven_v4`。按四段各生成一次。
- 没有使用 ElevenLabs 的音乐或音效功能。

## 背景音乐

- **Elegant Corporate** — AtlasAudio（Pixabay 音乐 ID 613515）
  - https://pixabay.com/music/corporate-elegant-corporate-613515/
  - 许可：[Pixabay Content License](https://pixabay.com/service/license-summary/)，可免费商用，无需署名。

## 音效

- **Pixabay** 音效，许可同为 [Pixabay Content License](https://pixabay.com/service/license-summary/)：
  - px:59350 Room Tone Office 12（环境声）— https://pixabay.com/sound-effects/technology-room-tone-office-12-59350/
  - px:268907 Shine 11 — https://pixabay.com/sound-effects/film-special-effects-shine-11-268907/
  - px:414575 Cinematic Riser 03 — https://pixabay.com/sound-effects/film-special-effects-cinematic-riser-03-414575/
  - px:376875 Whoosh Cinematic — https://pixabay.com/sound-effects/film-special-effects-whoosh-cinematic-376875/
  - px:161021 Whoosh Cinematic — https://pixabay.com/sound-effects/film-special-effects-whoosh-cinematic-161021/
  - px:185073 Reverse Cymbal Swell 3 — https://pixabay.com/sound-effects/film-special-effects-reverse-cymbal-swell-3-185073/
  - px:115095 Sound Effect: Twinkle/Sparkle — https://pixabay.com/sound-effects/film-special-effects-sound-effect-twinklesparkle-115095/
- **Freesound**：[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
  - fs:489424 Typing on a keyboard — SamsterBirdies — https://freesound.org/people/SamsterBirdies/sounds/489424/
- **Kenney**：[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
  - Interface Sounds glass_001 — https://kenney.nl/assets/interface-sounds

个别瞬间用程序合成，没有使用外部采样：约 10 秒处的下行音调（正弦滑音），以及结尾前的低频下坠（Sound Skill procedural-audio 的 `audio_kit.sub_drop`）。

## 画面重定时与插帧

- 第二段画面拉长、全片 1.15 倍速时产生的中间帧，用 **RIFE** 插帧补出（权重 `rife49.pth`），本地 CPU 推理。
- RIFE（Real-Time Intermediate Flow Estimation for Video Frame Interpolation，ECCV 2022）：
  - [hzwer/ECCV2022-RIFE](https://github.com/hzwer/ECCV2022-RIFE)：[MIT 许可](https://github.com/hzwer/ECCV2022-RIFE/blob/main/LICENSE)，Copyright (c) Megvii Inc.
  - [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE)：[MIT 许可](https://github.com/hzwer/Practical-RIFE/blob/main/LICENSE)，Copyright (c) 2021 hzwer。其 README 说明发布的模型权重同样采用 MIT 许可。
  - 权重与网络结构取自 [Fannovel16/ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) 的 GitHub release，该仓库为 [MIT 许可](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation/blob/main/LICENSE)。
