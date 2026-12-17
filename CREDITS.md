# 失联禁区 · 第三方素材与许可证

以下资源已整合到试玩版网页中，文件名沿用制作时的名称。

- Three.js r169 随附 MIT 许可证，见 [LICENSE-three.txt](vendor/LICENSE-three.txt)。
- 环境贴图来自 Poly Haven 的 CC0 素材，见 https://polyhaven.com/license 。素材标识包括 painted_plaster_wall、peeling_painted_wall、worn_tile_floor、damaged_plaster、concrete_floor_worn_02、rusty_painted_metal、fabric_leather_01。原始页面为 https://polyhaven.com/a/ 后接对应标识。
- assets/portraits.png 由内置 ImageGen 生成，四位虚构成年角色共用一张图集。
- assets/mesh.json 的面部拓扑和部分深度参考来自 [MediaPipe 的 canonical_face_model.obj](https://github.com/google-ai-edge/mediapipe/blob/master/mediapipe/modules/face_geometry/data/canonical_face_model.obj)，Google 和 MediaPipe 贡献者，采用 Apache 2.0 许可证，见 [Apache-2.0.txt](vendor/Apache-2.0.txt)。各角色的顶点位置、深度和 UV 按 468 个面部特征点重新拟合，并在运行时扩展头部、眼睑和嘴唇。
- 台词采用 [sherpa-onnx 的 Kokoro 多语种模型 v1.1](https://k2-fsa.github.io/sherpa/onnx/tts/all/Chinese-English/kokoro-multi-lang-v1_1.html) 离线生成，配合 FFmpeg 处理。包内包含处理后的 45 条 MP3 和 assets/speech.json，无需安装语音模型。六个音色按方雨、周卓、沈清、林乔、四号、指挥台的顺序为 29、74、71、46、69、33。
- 枪声使用 Tabasco 的 [Gunshot Sounds](https://opengameart.org/content/gunshot-sounds) 中的步枪录音。Copyright © 2009 Vincent Sevedge。素材页面标注 CC0，原始压缩包内同时附有 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) 声明，见 [Field-recordings.txt](vendor/Field-recordings.txt)。本作保留署名，截取、滤波、变调并混合了六段录音与合成冲击、机械声及环境反射。录音源为其他型号步枪。两套游戏声效均为艺术化混音。
- 其他脚步、嘶吼和环境声由 Web Audio 实时合成。
