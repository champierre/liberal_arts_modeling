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

## パネル名の訂正・AI要素の追加（2026-07-09 四次対応）
- パネル名の正式表記は「**AI時代の**リベラルアーツとしてのモデリング」（UMTP公式サイト掲載文言とは異なるが、
  石原さんからの直接情報を優先。タイトルスライド・README・index.htmlのタイトルをすべて修正済み）
- 都道府県パズル（pref-puzzle）・鳩時計カムジェネレーター（cuckoo-clock）とも、**実装はAIエージェント（Claude Code）の支援**で行われたことが判明
  - pref-puzzleのgit log: `Move AI agent prompt to PROMPT.md` などAI駆動開発の痕跡あり。README「STL生成ロジック」に複雑なアルゴリズム（DEM処理・Union-Find等）の詳細記載あり
  - cuckoo-clockのリポジトリには `.claude/` ディレクトリと `CLAUDE.md` が存在 → Claude Codeで開発された明確な証拠
  - 鳩時計ツールは「完全にClaude Codeに書かせた」とのことなので、スライドでは「構想・指示は人間、実装はAI」という分担を明示
- 新規スライド「AIは、『つくる』の何を変えたか」を事例4の動画スライドの後に追加
  - 主張: AIが担うのは実装（Creative Learning Spiralの「つくる」部分）の摩擦を減らすことまで。構想・検証は依然として人間の役割
  - 「小さな結論」「AI時代のリベラルアーツとしてのモデリング」「まとめ」の各スライドにもAI時代の文脈を反映済み

## 実物写真・動画への差し替え、書影追加（2026-07-09 五次対応）
- 事例4の鳩時計画像を、PR TIMES商品写真から**石原さん提供の実物写真**（`images/cuckoo-clock-real.jpg`、自作の白いフレーズカムを組み込んだ実機）に差し替え
  - 元ファイルは `images/IMG_0868.jpg`（写真）・`images/IMG_0943.MOV`（動画、16.8秒 1920x1080 HEVC）としてラボから提供された
  - `cuckoo-clock-photo.jpg`（PR TIMES商品写真）は不使用になったため削除
- 鳴き声デモ動画をYouTube埋め込みから**ローカルmp4直埋め込み**に変更
  - `ffmpeg`で HEVC → H.264/AAC に変換（ブラウザ互換性のため）、`images/cuckoo-clock-real.mp4`（3.6MB）として保存
  - `<video width="640" controls><source src="images/cuckoo-clock-real.mp4" type="video/mp4"></video>` で埋め込み
  - 元の `IMG_0943.MOV` は変換後に削除済み
- Lifelong Kindergarten書影・「作ることで学ぶ」書影を追加
  - `images/lifelong-kindergarten-cover.jpg` ← Amazon商品画像（ISBN 9784822255558、日経BPマーケティング）
  - `images/making-learning-cover.jpg` ← オライリー・ジャパン公式サイト https://www.oreilly.co.jp/books/9784873117201/ （ISBN 978-4-87311-720-1）
  - 新規スライド「つくまなラボを支えるもう一つの思想」を追加し、メイカームーブメント（Making, Tinkering, and Engineering）の系譜をLifelong Kindergartenと並置。以降「まとめ」等の言及も両思想を並記するよう統一

## 構成の圧縮・最終調整（2026-07-09 六次対応）
- 書影に枠線・影を追加（白背景に溶け込む問題を解消）
- 「事例2: 素材が思考を触発する」（刺繍ミシン）スライドを削除。事例番号を振り直し
  （旧・事例1→事例1、旧・事例3→事例2、旧・事例4→事例3）
- 「事例4: 鳴き声のデモ」スライドを削除し、動画を「事例3: 既製品に、自分の理解を組み込む」スライド内に統合
  （テキストを圧縮し、カム画像を右に小さく配置、下部に動画を配置してレイアウトを1枚に収めた）
- 「フレーズカム」の表記を「カム」に統一（本文・発表者ノートとも）
- 「ものづくり・ワークショップの様子」スライドを削除
- 「まとめ」スライド末尾の「ご清聴ありがとうございました」を削除
- タイトルスライド: 「UMTPシン・モデリング宣言シンポジウム」をタイトルの上に配置、「ポジショントーク」の見出しは削除
- 自己紹介スライド: 「普段はフリーランスのプログラマー」→「フリーランスのプログラマー」に簡潔化
- 最終的にスライドは全15枚

## AIを先生にする軸の追加、レイアウト微調整、事例1写真差し替え（2026-07-09 七次対応）
- 鳩時計事例に「楽譜の読み書き・演奏経験・DAW使用経験がほぼない状態で、AIに教わりながらUIにたどり着いた」という事実を追加
  - 事例3スライドに1行追加
  - 「AIは、『つくる』の何を変えたか」スライドに「AIを先生にできる」という第3の論点を追加
    （構想・検証は人間、実装はAI、に加えて「知ってから作る」→「作りながら知る」という知識獲得順序の逆転）
  - 「ここまでの事例が示すこと」にも「知識の順番が変わった」を追記
- レイアウト微調整
  - 太字マークダウン `**「...」**` がMarpで正しく変換されないケースがあったため、`**` を句読点の外側に出す形に修正
  - 「AIは、『つくる』の何を変えたか」「事例3」の両スライドは `<style scoped>section{font-size:...}</style>` でフォント縮小し、テキスト増加分を吸収
  - 事例3の動画サイズを460px→380pxに縮小し、テキストとの共存スペースを確保
- 事例1「試行錯誤の現場」の写真を差し替え
  - 元の `tkm-shotou.jpg`（初等部の様子、汎用スナップショット）を削除
  - つくまなラボ事例集ページ（https://sites.google.com/view/tukumanalab/事例集 内、初等部ラボメン活動「3Dプリンターで竹とんぼをつくろう」）のPDFキャプチャから3枚を切り出して使用
    - `images/taketombo-cad.png`（TinkerCadでの設計画面）
    - `images/taketombo-bend1.png`（3Dペンの熱で羽根を手で曲げて調整する様子）
    - `images/taketombo-bend2.png`（完成した竹とんぼ）
  - CAD設計→アナログな手作業での調整→完成、という一連の試行錯誤プロセスが1枚のスライドで伝わる構成にした
- 事例3（鳩時計）にアプリ本体へのリンクを追加: https://tukumanalab.github.io/cuckoo-clock/

## 動画サイズ再修正・スライド統合（2026-07-09 八次対応）
- 事例3の動画がまだ下端で切れるとの指摘。原因は動画が縦向き（1080x1920）で、横幅指定だと高さが想定以上になっていたため
  → `height` 指定に変更し、260px→200pxまで縮小、テキストも1行分圧縮してさらに余裕を確保
- 「AI時代のリベラルアーツとしてのモデリング」と「まとめ」の内容が重複していたため1枚に統合
  （Lifelong Kindergarten/メイカームーブメント、AIによる構想・検証の重要性、つくって見て気づく経験、という論点はすべて前者に集約。
  「まとめ」は削除し、末尾に「ご清聴ありがとうございました」を発表者ノートとして残した）
- 最終的にスライドは全14枚

## 表現の見直し・Creative Learning Spiralの図形化（2026-07-09 九次対応）
- 「螺旋状に繰り返される」という表現に違和感との指摘 → 「ぐるぐると繰り返される」「循環」に統一（本文・発表者ノート含む）
- Creative Learning Spiralスライドを、横一列の矢印表記から、5ノードを円環状に配置しSVGで矢印を描いたループ図に変更
  - 中心(240,170)・半径130で5ノードを72度おきに配置、円弧＋三角形矢印（`<polygon>` + `transform="rotate()"`）で時計回りのループを表現
  - 各ノードは正しく「想像する→つくる→遊ぶ→共有する→振り返る→（想像するに戻る）」の時計回り矢印になっていることを拡大画像で確認済み

## Spiral図の座標厳密化・開発環境整備（2026-07-10 十次対応）
- Creative Learning Spiral図で、円弧がノードと揃わず切れる／「想像する」の円の上端が切れる／全体が右に寄る、との指摘
  - 円弧・ノード・矢印の座標がバラバラの旧設計になっていたのが原因
  - Pythonで幾何を厳密計算し直し: 中心(240,190)・配置半径R=135・ノード半径48、viewBox `0 0 480 380`（水平中央=240で対称）
  - 5ノードを -90度から時計回り72度おきに配置、弧は各ノード間を角度マージン20度空けて描画、矢印は弧の中間点(base+36)に接線方向で配置
  - 上端 y=7（>=0）、下端 y=347（<=380）で見切れなし。矢印5つとも時計回りの正しい向きを拡大確認済み
- npm で起動できるよう `package.json` を追加（ict-training の構成に準拠）
  - `npm start` = `marp --server . --html`（http://localhost:8080/、PORT環境変数で変更可）
  - `npm run watch` = slides.md を監視してビルド、`npm run build` = 単発ビルド
  - `@marp-team/marp-cli` を devDependencies に。node_modules は .gitignore 済み

## 未確認・要石原さんへの確認事項
- 刺繍ミシンでの具体的な制作事例（アクスタ以外に「ティンカリング」を象徴するような試行錯誤エピソードがあれば）→ 該当スライドは削除済み
- CoderDojoでの具体的な「モデリング的」エピソード（子どもが試行錯誤しながら作品を作った例）があると、モデリング論への接続が強くなる
