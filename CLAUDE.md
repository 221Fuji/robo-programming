# CLAUDE.md — ロボットプログラミング（仮）

Unity で1日で作る「Scratch式ブロックプログラミングでロボットを動かし、敵ロボットと戦うローグライト」。
作業者は 1人 ＋ Claude Code。詳細仕様は `ロボットプログラミング_企画書と作業フロー.md`（以下「企画書」）。
仕様で迷ったら企画書を正とし、企画書に無いことは**実装前に一言確認**する。

## リポジトリ構成

```
/                                   このリポジトリのルート
├── CLAUDE.md                       このファイル
├── ロボットプログラミング_企画書と作業フロー.md   仕様・作業フロー（正）
└── RoboProgramming/                Unity プロジェクト（当日作成。名前は仮）
    └── Assets/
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
- **インタプリタは Unity のコルーチンを使わない**。`BattleManager` が 0.1 秒ごとに `Interpreter.Step()` を呼ぶ自前ティック。速度切替（1/2/4倍）は Step の呼び出し間隔だけで実現する。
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
- 攻撃・ジャンプ・ダッシュ・ガードはクールダウン付き。クールダウン中は何もしないで即時終了。
- 安全弁: 1ティック内に 200 ブロック実行したら強制的にティックを譲る。
- スクリプト末尾に達したらそのスクリプトは停止。ロボは最後の移動状態を維持。
- 実行中の `BlockNode.id` を `Interpreter.CurrentBlockId` で公開する（ビューのハイライト用）。

## ブロックエディタ（uGUI）の方針

- D&D でやること: ブロックを縦に積む、C字ブロックの中に入れる、パレットから追加、パレットへ戻して削除。
- D&D でやらないこと: ブロック内の値。センサー・比較子・命令対象は `TMP_Dropdown`、数値は `TMP_InputField`。
- ブロックをドラッグすると、その下に積まれたブロックも一緒に動く（Scratch 準拠）。
- スナップ先 = 既存ブロックの下端、C字ブロックの空の内側。しきい値内の最近傍に吸着。
- ドラッグ中は最前面の DragLayer Canvas に移す。
- ネストしたレイアウトを再構築したら `LayoutRebuilder.ForceRebuildLayoutImmediate` を呼ぶ。
- 読み取り専用モード（敵コード閲覧）は、同じビューでドラッグとドロップダウンを無効化するだけ。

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
