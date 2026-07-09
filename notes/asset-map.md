# 流用可能な画像アセット一覧

## つくまなラボ・活動写真
- `~/html/ict-training/images/tkm-shotou.jpg` — 初等部との取り組み
- `~/html/ict-training/images/tkm-shisyu.jpg` — 刺繍ミシン（学外での取り組み）
- `~/html/ict-training/images/tkm-workshop.png` — ワークショップの様子
- `~/html/ict-training/images/chess-aside.jpg` — チェスの駒（3Dプリンター）関連と思われる（要目視確認）
- `~/html/kakushin-a/2026/1/images/tukumanalab.jpg` / `tukumanalab.png` — つくまなラボのホームページ or 施設写真

## Scratch/PoseNet等（今回は最小限使用の方針）
- `ml2scratch-editor.png`, `ml2scratch.png`, `posenet2scratch.png`, `stretch3.png`, `libron.png`

## Web上のリンク（画像埋め込み用URL、既存スライドで使用実績あり）
- 都道府県パズル: https://tukumanalab.github.io/pref-puzzle/
- 鳩時計ディスクジェネレーター: https://tukumanalab.github.io/cuckoo-clock/（動画: https://photos.app.goo.gl/wXQvd87oKHg8woFE8）
- TinkerCad チェスの駒: https://www.tinkercad.com/things/3pAIig5sZAd-bishop
- TinkerCad パズル: https://www.tinkercad.com/codeblocks/4SyOPL7tx9B-intellectual-geometric-puzzle
- 都道府県パズル紹介ポスト: https://x.com/jishiha/status/2060389077602779507

## 追加した画像アセット（2026-07-09 二次対応）
- `images/pref-puzzle-overview.jpg` ← https://github.com/tukumanalab/pref-puzzle `images/assembled-overview.jpg`（全体像、テーブルに並んだ都道府県パズル）
- `images/pref-puzzle-terrain.jpg` ← 同リポジトリ `images/terrain-pieces.jpg`（地形の凹凸がわかるクローズアップ）
- `images/cuckoo-cam-generator.png` ← https://github.com/tukumanalab/cuckoo-clock `docs/screenshot.png`（カムジェネレーターUI）
- `images/cuckoo-clock-photo.jpg` ← PR TIMES記事 https://prtimes.jp/main/html/rd/p/000009153.000002535.html の商品写真
  （`2535-9153-d8826a60a5f92b386cd8d20140043f24-3900x2021.jpg`、フレーズカム＋小鳥パーツのクローズアップ）

### 重要な事実関係（誤解しやすい点）
鳩時計本体はGakken「大人の科学マガジン あたらしい鳩時計」という**市販キット**。
tukumanalabのcuckoo-clockリポジトリは、そのキットのオルゴール機構に使う**フレーズカム（音を鳴らす歯車状部品）を
ブラウザで作曲してSTL生成するツール**であり、鳩時計本体を自作しているわけではない。
スライドでは「事例4: 既製品に、自分の理解を組み込む」として、既製品への再構成というモデリング観の一事例に位置づけた。

## 動画埋め込み（2026-07-09 三次対応）
- 鳩時計の鳴き声デモ動画を「事例4」の直後にスライドを1枚追加して埋め込み
  - YouTube: https://www.youtube.com/watch?v=4Sv2N42lCN8（【大人の科学マガジン あたらしい鳩時計】鳴き声Bird1）
  - front matterに `html: true` を追加し、`<iframe>` タグをそのまま使用（Marpはデフォルトでは生HTMLをレンダリングしないため必須）
  - GitHub Actions側は元から `--html` フラグ付きでビルドしているので追加対応不要
  - 注意: ローカルの `--images png` 静止画変換ではiframe内が白紙になる（サンドボックス内でネットワークアクセス不可のため）。
    実際のブラウザ表示（GitHub Pages上）では正常に動画が表示されるはずなので、白紙化は変換時の制約であり不具合ではない

## 未確認・要石原さんへの確認事項
- 刺繍ミシンでの具体的な制作事例（アクスタ以外に「ティンカリング」を象徴するような試行錯誤エピソードがあれば）
- CoderDojoでの具体的な「モデリング的」エピソード（子どもが試行錯誤しながら作品を作った例）があると、モデリング論への接続が強くなる
