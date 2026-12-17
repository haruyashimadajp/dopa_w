# HANDOFF — CHAIN SLASH : 絶・一閃

別セッションがこのリポジトリの作業をそのまま引き継ぐための資料。最終更新: 2026-12-17（v4「なぞり精度」改修まで）。

---

## 1. まず読むもの

| ファイル | 内容 |
|---|---|
| `GAME_DESIGN_SPEC.md` | ゲーム全体の設計書 v2.0（ユーザーが Gemini で作成した「正」の仕様）。 |
| `IMPROVEMENT_PLAN_V3.md` | v3.0 改修計画（無限マップ・カメラ・燕返し・画面外ジェム統合）。**実装済み**。 |
| `HANDOFF.md` | この文書。 |

ユーザーの方針：
- 設計書・計画書に書かれていない機能追加やバランス変更はしない。曖昧な箇所は判断理由を報告する。
- **コミット／プッシュは `gemini-edition2` ブランチのみ**（ユーザーの明示指示）。他ブランチへ勝手に push しない。
- 変更後は Artifact（下記）も更新するのが通例。

---

## 2. ブランチと成果物

| ブランチ | 状態 |
|---|---|
| `gemini-edition2` | **現在の作業ブランチ。** v2.0 ＋ ランク倍率スコア限定 ＋ v3.0 ＋ タップ移動改修 ＋ v4 なぞり精度改修。 |
| `claude/blissful-edison-8gh52l` | v2.0 ＋ ランク倍率スコア限定（`e6192d7`）まで。v3 は入っていない。ユーザーは gemini-edition2 のみへの push を希望（このブランチの `e6192d7` を revert するかは未回答）。 |
| `gemini-edition` | Gemini 版。触らない。 |
| `main` | 設計書のみの初期状態。 |

Artifact（claude.ai 上のプレイ可能ページ、所有者のみ閲覧可）：
- **gemini-edition2 版（最新・更新対象）**: https://claude.ai/artifact/JWTenSE7WTDbXeFCNEVLGq
- Claude 版（v2 時点）: https://claude.ai/artifact/2PrZpQGHegVh1vMHt2y3wk
- Gemini ブランチ版: https://claude.ai/artifact/6T6QcCcPXnaj7qwhLXEuEv

Artifact の再公開方法：`index.html` の `<head>`〜`<body>` 内容を元にした単一 HTML をページとして、`style.css` と `js/*.js` を `files` で同じ相対パスに載せる（`index.html` が変わったときは HTML も作り直す）。別会話から更新する場合は `url` に上記 URL を指定し、先に `read` してから publish する。

---

## 3. 技術構成

- 素の HTML / CSS / JavaScript。ビルド無し、ES modules 不使用。`index.html` をブラウザで直接開けば動く。
- 全モジュールはグローバル `window.ZetsuIssen`（コード内では `ZI`）にぶら下がる。読み込み順は `config → audio → effects → entities → main`。

| ファイル | 公開名 | 役割 |
|---|---|---|
| `js/config.js` | `ZI.Config`, `ZI.Util` | 定数 `PARAMS`(=`P`)、色 `COLORS`(=`C`)、`SKILLS` / `AWAKENINGS` / `SKILL_TABLE`、敵・ボス・ステージ・陣形・道場データ、`xpForLevel`、ユーティリティ `U`（`segDist2`, `compact(arr, pred)`, `clamp`, `lerp` など）。バランス調整はほぼここ。 |
| `js/audio.js` | `ZI.Audio.SoundEngine` | Web Audio の手続き生成 SE / BGM（コンプレッサー・コンボルバー・ウェーブシェイパー）。`play*()` 系メソッド。 |
| `js/effects.js` | `ZI.Effects` | `EffectManager`（パーティクル／軌跡／リング／扇衝撃波 `fan`／テキスト等のプール）と `Renderer`（12 層描画、背景、色収差、画面分割、画面端インジケーター）。 |
| `js/entities.js` | `ZI.Entities` | `Player`、雑魚各種、ギミック、`EnemyBullet`、`CrescentWave`、`AfterimageSlash`、`SoulGem`、陣形 `spawnFormation`、ボス 3 体（大百足 / 六腕鬼将 / 剣聖）。 |
| `js/main.js` | `ZI.Game` | `Game`（状態機械・入力・カメラ・戦闘解決・スキル・レベルアップ・奥義・処刑・セーブ）、`SaveManager`（localStorage `zetsu_issen_save_v1`）、`UI`（DOM HUD とメニュー）。 |

実行中インスタンス：`ZetsuIssen.Game.instance`（テストやデバッグはこれ経由）。
状態：`TITLE / DOJO / PLAYING / LEVEL_UP / BOSS_INTRO / BOSS_EXECUTION / STAGE_CLEAR / GAME_OVER`。

### 3.1 座標系（v3 で導入、最重要）
- ワールド座標とスクリーン座標が分離している。
  - `game.worldToScreen(wx, wy)` = `((wx - cam.x) * zoom + w/2 + cam.sx, …)`、逆変換 `screenToWorld`。
  - `game.view = {cx, cy, hw, hh, r, x0, y0, x1, y1}`（可視範囲のワールド矩形、`r` は半対角）。毎フレーム `_updateView()`。
  - `game.inView(x, y, margin)`、`game.scr(fx, fy)`（画面比率 → ワールド座標）。
- カメラ `game.camera = {x, y, zoom, base, punch, shake, sx, sy, dirX, dirY, moving}`。`_updateCamera(dt)` が指数追従（通常 8.5 / ダッシュ 5.0 / 居合 4.5 / 奥義 6.0）＋リーシュ 0.38。ズームはフェーズ別 0.70 / 0.66 / 0.62（スマホは ×1.08、上限 0.78）。
- 入力は `input.sx / sy`（スクリーン）を保持し、毎フレーム `input.cx / cy`（ワールド）へ再変換する。押下点は `downX / downY`（ワールド）と `downSX / downSY`（スクリーン）の両方を持つ。
- `fx.text(..., life, screen)` / `fx.callout(..., now, screen)` の最後の引数 `true` で HUD 的なスクリーン座標テキストになる。それ以外のテキストはワールド座標で、描画時に `worldToScreen` で変換する。
- `Renderer.draw`：背景（Layer 1）と巨大毛筆はスクリーン空間 → ワールド変換（translate → scale → -cam）で Layer 2〜10 → テキストと Layer 12（分割・色収差・集中線・インジケーター・ビネット）はスクリーン空間。カリングは `view + CULL_MARGIN(160)`。

### 3.2 無限マップ
- 画面端クランプは全廃。雑魚はカメラ外周リング（`_edgePoint()`）から湧く。
- `_maintainWorld()` が以下を処理する。
  - 1.85r より遠い雑魚を進行方向前方へ再配置（ラップアラウンド）。
  - 遠方の陣形を終了し、遠すぎるギミックを消す。
  - ボスは 1.5r を超えると ×2.2 速で追跡し、2.2r を超えるとワープ（「強敵急迫!!」）。

---

## 4. ゲームの主要仕様（現状）

- **操作**
  - 短く弾く（フリック）＝迅雷（ピンボール斬り）。方向へ定距離（v4 でホーミング廃止）。
  - **タップ＝迅雷でタップ地点へ一閃**。地点は「画面中心からのオフセット ÷ zoom」を主人公位置に足したもの（カメラ追従中の連打でもズレないようにするため）。距離に応じてダッシュ時間が伸縮する。中心から 30px 未満のタップは向いている方向へ通常の迅雷（`TAP_DASH_MIN`）。
  - 長押しでなぞる＝居合（ロックオン → 斬り抜け → 納刀大起爆）。
  - SPACE / 右クリック＝奥義（100% / 200%）。
  - PC はカーソル追従移動。タッチは押しながらドラッグで移動（方向はスクリーン座標基準）。
- **集中ゲージ**：迅雷・居合で消費。空振りで息切れ（OVERHEAT）。
- **v4：なぞり精度が主役**（「適当に連打しても勝てる」状態を解消するためのユーザー指示）
  - ロック半径 58 → 32。通過ごとに敵中心からの最短距離で判定する：**極**（r×0.45 以内、最小 6px）／**良**（r+6 以内）／**可**（それ以外）。実装は `_gradeOf` / `_gradePass`。
  - 極・良・可の倍率：納刀ダメージ ×1.5 / 1.0 / 0.6、集中回復 ×1.0 / 0.5 / 0.15、スコア +150 / +40 / 0。
  - **完全一閃**：3 体以上をすべて極で斬ると、ダメージ ×1.3、スコア +400×体数、奥義 +10、集中全回復、虹色カットイン。
  - **迅雷の弱体化**：磁気ホーミングとタップ吸着を廃止（`PINBALL_HOMING:false`）。ダメージ 1.5→1.0（雑魚のみ一撃）、エリートは HP1 で止まる、弱点核は壊せない、ボス本体は ×0.25。命中還元 10→4。迅雷由来の燕返しも同じ制限（`weak`）。
  - **重装鬼（方向装甲）**：矢印 ±50° の向きでなぞらないと「弾」で弾かれる。正しい居合で破甲（×3）。それ以外の攻撃は奥義以外すべて無効。提灯・樽の自動巻き込みでもロックされない。
  - **茨玉（`ThornMine`、ロック不可）**：なぞり線が触れると斬撃が断たれ（ロック全消失）、無敵を無視して被弾。迅雷で突っ切っても被弾。爆風・連鎖・奥義でのみ壊せる。ステージのウェーブ定義 `thorns: [min, max]` の数だけ、陣形の笠蜘蛛を茨玉に置き換える。第1幕は最初の45秒は出現しない。
  - 森羅万象の自動ロックは廃止し、「極」の判定ゾーン ×1.6 に変更。
- **コンボ → ランク → トランスフェーズ**（1 通常 / 2 覚醒 / 3 鬼神）。ランク倍率 `rank.mult` は**スコアにのみ**掛かる（XP には掛けない。ユーザー指示）。
- **スキル**（8 種 × Lv5）＋ **極意**（8 種）。v3 で以下を入れ替え・純化した。
  - `tsubame` 燕返し：0.22 秒後に同じ軌跡を残光斬撃（`AfterimageSlash`）。
  - `musou` 無想連閃：0.16 秒 / 0.30 秒に元軌道＋±35° の交差斬。撃破ごとに集中 +4。
  - `senju`：命中ごとの分身追撃。`amenomurakumo`：主人公中心の螺旋旋回。`shukuchi`：ダッシュ +50%、チェイン受付 0.65 秒。
  - 自動攻撃（クナイ）は全廃。弾斬りは扇形衝撃波（`parryBullet` → `fx.fan`）。
- **魂ジェム**
  - 5 体以上の同時撃破で画面内ジェムを竜巻吸引。10 体以上またはボス撃破時は 1.6r 以内（統合オーブ含む）を吸引。
  - 画面外ジェムが 35 個を超えると `mergeOffscreenGems` で特大魂オーブ（`isMerged`、ティア 朱 10+ / 金 30+ / 虹 80+）へ XP ロス無しで統合し、画面端に菱形インジケーターを出す。
- **ステージ**：第 1〜3 幕（各 3 分＋ボス）＋エンドレス。ボスは部位核 ALL BREAK → 処刑（百裂斬り）→ 絶・一閃。

---

## 5. 検証方法

構文チェック：
```bash
for f in js/*.js; do node --check "$f" || echo "FAIL $f"; done
```

Playwright（コンテナに Chromium 同梱、`require('playwright')` がそのまま動く）で `file:///home/user/dopa_w/index.html` を開き、`ZetsuIssen.Game.instance` を `page.evaluate` で操作する。よく使う手：
- `g.startStage(0..3)`：ステージ開始。
- レベルアップを閉じる：`if (g.state==='LEVEL_UP'){g.ui.hideLevelUp(); g.state='PLAYING';} g.run.pendingLevelUps=0;`
- スキル付与：`g.run.skills.tsubame=5; g.run.awakenings.add('musou'); g.ui.refreshSkills();`
- 敵追加：`g.spawnEnemyGroup('spider', 16)`。即ボス：`g.run.timeLeft = 0.01`。
- 奥義：`g.ultGauge = 200` のあと Space キー。
- `page.on('pageerror')` と `console` の error を必ず収集し、ゼロであることを確認する。

v3 の確認項目（すべて通過済み）：
- 無限移動とカメラ追従。ズーム 0.70 / 0.62、スマホ 0.756 / 0.670。
- 燕返し 1 本・無想 6 本の発動、弾斬りの扇衝撃波。
- ジェム統合で XP 合計が不変、XP にランク倍率が掛からない。
- 3 ボスの ALL BREAK → 追跡 → 処刑 → STAGE_CLEAR、奥義 100 / 200。
- タップ地点移動（+300, +100 px → ワールド +429, +143）、連打でも方向ブレ無し。
- v4：中心 0 / 20 / 40px の通過で 極 / 良 / 可。3 体すべて極で完全一閃。装甲は逆方向でロック 0・正方向でロック 1。迅雷で装甲鬼のHPは不変、浪人は HP1 で生存、弱点核も不変。茨玉に触れるとロック消失＋被弾 1、爆風で茨玉が破壊される。

---

## 6. 未決事項・次の候補

- **v4 のバランス調整**：数値はすべて `config.js` の `PARAMS`（`GRADE_*`, `PERFECT_STROKE_*`, `ARMOR_*`, `THORN_*`, `PINBALL_*`）と各ステージの `thorns`。ユーザーのプレイ感想待ち。
- 未採用の案：「型（一・十・○・ジグザグなど）を一筆でなぞるとボーナス」。ユーザーは今回選ばなかった。

- **タップ連打のクールダウン**：空振り時は既存の `FLICK_COOLDOWN 0.12s` で一部のタップが無視される（5 連打中 3 回のみ発動）。タップ専用に短縮（例 0.06s）するか、ユーザーに確認中。
- **タップの性質**：現在タップは攻撃ダッシュ（集中を消費）。「純粋な移動」にしてフリックだけ攻撃にする案を提示済み、未回答。
- 縮地の「ダッシュ距離 +50%」はフリックにのみ効く（タップは距離がタップ地点で決まるため）。
- `claude/blissful-edison-8gh52l` の `e6192d7`（誤ってこちらにも push したランク倍率変更）を revert するか未回答。
- ボスの画面端インジケーター（鬼マーク）が左上 HUD と重なることがある（見た目のみ）。

---

## 7. コミット規約

コミットメッセージ末尾に以下を付ける（このプロジェクトでの慣例）：
```
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01QJVkwrNF154hMixKawq1jh
```
（別セッションでは、そのセッションのシステム指示に従ってセッション URL を差し替える。）
