# ぷるにゃん あわころがし3D

30秒でぷるにゃんをころがして泡を集める、スマホ向け3Dミニゲーム。

- 遊ぶ: https://puru2purunyan.github.io/purunyan-awa-korogashi3d/?v=1
- 操作: 指ドラッグで加速、離すと減速（マウス・矢印キー・WASD・スティック切り替えも可）
- ルール: 泡100点 / 金色の泡500点＋時間+2秒 / 縁のピンクゾーンで1.5倍 / コンボ10で1.1倍・20で1.2倍 / トゲで時間-3秒・コンボ切れ

## 使っているOSS

| ライブラリ | バージョン | 用途 | ライセンス |
|---|---|---|---|
| Three.js | 0.188.0 | 3D描画 | MIT |
| Rapier（@dimforge/rapier3d-compat） | 0.21.0 | 物理（転がり・衝突） | Apache-2.0 |
| Postprocessing（pmndrs） | 6.39.7 | ブルーム | Zlib |
| ZzFX | 1.4.0 | 効果音 | MIT |
| Anime.js | 5.1.0 | UIアニメーション | MIT |
| nipplejs | 1.0.4 | バーチャルスティック | MIT |

CDN（jsDelivr）から読み込み。キャラクター画像 `purunyan.png` は作者のオリジナルキャラクター。
