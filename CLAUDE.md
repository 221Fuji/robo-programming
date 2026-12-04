# CLAUDE.md — ロボットプログラミング（仮）

Unity で1日で作る「Scratch式ブロックプログラミングでロボットを動かし、敵ロボットと戦うローグライト」。
作業者は 1人 ＋ Claude Code。詳細仕様は `ロボットプログラミング_企画書と作業フロー.md`（以下「企画書」）。
仕様で迷ったら企画書を正とし、企画書に無いことは**実装前に一言確認**する。

## リポジトリ構成

```
/                                   このリポジトリのルート
├── CLAUDE.md                       このファイル
├── ロボットプログラミング_企画書と作業フロー.md   仕様・作業フロー（正）
├── ArtSource/                      Aseprite 原本（.aseprite）。Unity には取り込まない
└── RoboProgramming/                Unity プロジェクト（当日作成。名前は仮）
    └── Assets/
        ├── Art/Resources/Art/      書き出した PNG/JSON。Robots, Projectiles, Fx, Blocks, UI, Stages, Title（企画書 §12.3）
        ├── Editor/                 AssetPostprocessor、UI 階層生成などのエディタ拡張
        ├── Scenes/Main.unity       1シーン構成。これ以外のシーンは作らない
        ├── Scripts/
        │   ├── Flow/               GameFlow, RunState, パネル切替
        │   ├── Battle/             BattleManager, RobotController, SensorReader, Weapon*
        │   ├── Program/            BlockNode などデータ, Interpreter, JSON入出力
        │   └── UI/
        │       ├── Blocks/         BlockWorkspaceView, BlockView, PaletteView, スナップ判定
        │       └── Panels/         Title, Map, Workshop, Result, Reward の各View
        ├── Data/
        │   ├── Blocks/             BlockDefinition (ScriptableObject)
        │   ├── Enemies/            EnemyDefinition + プログラムJSON (TextAsset)
        │   └── Stages/             StageDefinition
        ├── Prefabs/
        └── Art/                    四角スプライト・ブロック形状スプライト・SE
```

## 絶対に守る制約

- **1シーン構成**。Title / Map / Workshop / Battle / Result は Canvas 配下のパネル切替で表現する。
- **UI は uGUI ＋ TextMeshPro**。UI Toolkit は使わない。
- **乱数を使わない**（必要なら `RunState.seed` から決定的に）。同じプログラムなら同じ結果にする。
- **インタプリタは Unity のコルーチンを使わない**。`BattleManager` が FixedUpdate の累積時間で 0.1 秒ごとに `Interpreter.Step()` を呼ぶ自前ティック。速度切替（1/2/4倍）は `Time.timeScale` で物理ごと速める（Step 間隔だけ変えると物理とズレる）。
- **ブロックエディタは「モデルが正」**。ドロップ・削除・値変更のたびに `RobotProgram` を更新し、ビューはモデルから丸ごと再構築する。ビューの木構造を直接いじらない。
- **既存の enum・クラス名・フィールド名を変えない**。追加はよいが、リネームは必ず提案して確認を取る。
- 物理は Rigidbody2D + BoxCollider2D。移動は `velocity` を直接設定する。
- 外部パッケージ追加は提案のみ（TextMeshPro 以外）。

## コアとなるデータ構造（企画書 §4.2 と同一）

```csharp
enum BlockType { Hat_Start, Hat_OnHit, Forever, If, IfElse, Repeat, Wait, WaitUntil,
                 MoveForward, MoveBack, Stop, FaceEnemy, AttackMain, AttackSub, Jump, Guard, Dash,
                 SetVar, ChangeVar }
enum SensorType { EnemyDistance, EnemyDirection, SelfHp, EnemyHp, WallDistance, BulletIncoming,
                  JustHit, EnemyAttacking, SelfJumping, ElapsedTime, VarA, VarB, Always }
enum Comparator { Less, Greater, Equal }
enum LogicOp { And, Or }
enum VarId { A, B }
enum WeaponType { Blade, Gun, Missile }

[Serializable] class Condition {
    SensorType sensor; Comparator cmp; float value;
    bool useSecond; LogicOp op; SensorType sensor2; Comparator cmp2; float value2;
}
[Serializable] class BlockNode {
    string id; BlockType type;
    Condition condition;         // If / IfElse / WaitUntil
    float number;                // Repeat回数, Wait秒, SetVar/ChangeVar の値
    VarId var;                   // SetVar / ChangeVar
    List<BlockNode> body;        // C字ブロックの中身
    List<BlockNode> elseBody;    // IfElse の下側
}
[Serializable] class Script       { BlockType hat; List<BlockNode> stack; }
[Serializable] class RobotProgram { List<Script> scripts; }
[Serializable] class RobotLoadout { BodyType body; WeaponType main; WeaponType sub; SensorModule sensor; }
```

- `RobotProgram` は `JsonUtility` で JSON 化できる形を保つ（プロパティではなく public フィールド、`[Serializable]`）。
- 敵プログラムも同じ `RobotProgram` JSON。敵専用のAIコードは書かない。

## インタプリタの意味づけ（企画書 §3.3 と同一）

- 1ティック = 0.1 秒。`Forever` / `Repeat` は **1周の終わりで1ティック譲る**。
- `Wait N` は N×10 ティック譲る。`WaitUntil` は条件が真になるまで毎ティック譲る。
- 移動命令（MoveForward / MoveBack / Stop / FaceEnemy）は「状態を設定」する即時命令。止まるまで続く。
- 行動ブロック（攻撃・ジャンプ・ダッシュ・ガード）は `RobotController` にリクエストを出して即時終了。ティックは消費しない。受理するかはロボ側が判定し、拒否は無音の no-op（クールダウン中 / 弾切れ / 空中でジャンプ・ガード / ガード中の攻撃・ダッシュ / 被弾硬直中の攻撃・ダッシュ・ジャンプ / 撃破済み）。
- 移動も「意図」。`RobotController` が毎物理フレームに 撃破 ＞ 硬直 ＞ ガード ＞ ダッシュ ＞ 通常移動 の優先順で `velocity` を決める。「前進」は向いている方向。
- 複数スクリプトは `RobotProgram.scripts` の並び順に Step し、状態の書き込みは後勝ち。`Hat_OnHit` は実行中に再被弾したら先頭から再開。
- センサーはティック開始時のスナップショットを読む（Step 順に依存させない）。
- 安全弁: 1ティック内に 200 ブロック実行したら強制的にティックを譲る。
- スクリプト末尾に達したらそのスクリプトは停止。ロボは最後の移動状態を維持。
- 数値（Repeat 回数 / Wait 秒 / 変数の値）はモデル側で 0〜99 にクランプ。
- 時間切れ（60 秒）は HP% で判定、同率は再戦。同一フレームの同時KOはプレイヤー勝ち。
- 実行中の `BlockNode.id` を `Interpreter.CurrentBlockId` で公開する（ビューのハイライト用）。

## ブロックエディタ（uGUI）の方針

- D&D でやること: ブロックを縦に積む、C字ブロックの中に入れる、パレットから追加、パレットへ戻して削除。
- D&D でやらないこと: ブロック内の値。センサー・比較子・命令対象は `TMP_Dropdown`、数値は `TMP_InputField`。
- ブロックをドラッグすると、その下に積まれたブロックも一緒に動く（Scratch 準拠）。
- スナップ先 = 既存ブロックの下端、C字ブロックの空の内側。しきい値内の最近傍に吸着。
- スナップしない場所に落としたら元の位置に戻す（パレット発なら消える）。はぐれスタックは作らない。
- ドラッグ中は最前面の DragLayer Canvas に移す。
- ネストしたレイアウトを再構築したら `LayoutRebuilder.ForceRebuildLayoutImmediate` を呼ぶ。
- 読み取り専用モード（敵コード閲覧）は、同じビューでドラッグとドロップダウンを無効化するだけ。

## 解像度・アートの規約（企画書 §4.1 / §11 / §12 と同一）

- 基本解像度 **640×360**、整数倍表示（1080p で ×3）。**PPU 16**（1ユニット = 16px = ゲーム内 1マス）。
- ワールドは Pixel Perfect Camera（Reference 640×360、Assets PPU 16、Crop Frame X/Y、Upscale RT）。UI Canvas は Constant Pixel Size で `scaleFactor = floor(Screen.height / 360)` をコードで設定。
- **アートは Inspector で割り当てない。** `Assets/Art/Resources/Art/<Category>/<name>.png`（＋隣接 `<name>.json`）を `ArtLoader` が名前で読む。無ければ白い四角で代替し、`[Art] missing: <name>` を Console に出す。
- 命名規則がメタデータ:
  - `_9s4` / `_9s8` 末尾 → 9スライス、border 4px / 8px を `Sprite.Create` に渡す。UI では `Image.type = Sliced`
  - `Robots/` `Stages/` と `Fx/`（`fx_hit`, `fx_explosion_s` を除く）→ ピボット下中央。それ以外は中央
  - 隣に `.json`（Aseprite Export Sprite Sheet, Array, Tags オン）→ アニメーション。`frames[].frame` / `frames[].duration` / `meta.frameTags` を読む
- アニメは **Animator を使わず** `SpriteAnimator` でタグ名再生（`Play("walk", loop, reverse)`、`SetFrame("jump", i)`）。ループ可否とイベントフレームはコードの定数表で持つ（例: `weapon_blade` の当たり判定は `attack` の 2 フレーム目、0始まり）。
- ロボは 48×48 キャンバス、右向きで描かれる。左向きは `flipX`。本体と武器は同キャンバス・同ピボットで重ねるだけ（オフセット計算をしない）。敵は `robot_body_e01`〜`e05`（パレット違い、タグ同一）、ボスは `robot_boss`（64×64）か本体の ×2 表示。
- ブロック形状と UI フレームは白で描かれている。色は `Image.color` で乗せる。カテゴリ色: 制御 `#FFAB19`、動き `#4C97FF`、攻撃 `#E64A5A`、センサー `#5CB1D6`、変数 `#FF8C1A`、ハット `#FFBF00`。ブロック行の高さ 16px、C字腕幅 12px、継ぎ目重なり 2px。
- 戦闘画面: 地面ラインは下端から 80px、上 24px に HP バー、下 64px に半透明の帯（地面の上 16px が見える）。足場 1 段 = 32px。
- `AssetPostprocessor` で `Assets/Art/` 配下のテクスチャを Point / Compression None / Full Rect に自動設定する。
- TMP フォントは DotGothic16、Render Mode RASTER、Sampling 16。使用文字は全文言から txt を生成して Font Asset Creator に渡す。

## コーディング規約

- C#、`namespace RoboProgramming.<Folder名>`。1ファイル1クラス。
- フィールドは `camelCase`、`[SerializeField] private` を基本にする。public フィールドはシリアライズ用データクラスのみ。
- `FindObjectOfType` / `GameObject.Find` は使わない。参照は Inspector で割り当てるか、`RunState` のようなシングルトン経由。
- Debug.Log は `[Battle]` `[Interp]` `[Blocks]` のようなタグを先頭に付ける。
- コメントは「なぜ」を書く。何をしているかはコードで分かるようにする。

## Claude Code との作業ルール

- **1回の依頼で1機能**。クラス単位で書く。「戦闘システム全部」のような依頼は受けても分割を提案する。
- ブロックエディタ（D&D）のような大きな機能は、**コードを書く前にプランを短く出す**。
- Unity エディタは Claude から再生・確認できない。コードを書いたら **「Unity側で確認すること」を箇条書きで添える**（どのオブジェクトに付けるか、どの参照を Inspector で割り当てるか、再生して何が起きれば成功か）。
- コンパイルエラー・実行時エラーは、ユーザーが Console のログをそのまま貼る。推測で直さず、ログに基づいて直す。
- 時間が押している時の縮小案は企画書 §3.3「撤退ラダー」に従う。D&D 自体は最後まで残す。
- 仕様変更が起きたら企画書も同時に更新する。

## 当日の優先順位（企画書 §5）

1. 戦闘コア（ハードコードAIで殴り合いが成立）
2. インタプリタ（手書き JSON でロボが動く）★MS1
3. ブロックエディタ（組んだプログラムが戦闘に反映）★★MS2
4. ゲームフロー（1ラン通してクリア、敵コード閲覧）★MS3
5. ロボット作成・変数・演出

この順番を飛ばさない。上が動いていない状態で下を作らない。
