# Toto2 Phase 1 実装準拠設計書

- 作成日：2026-12-05
- 対象：Toto2 Phase 1
- 文書種別：実装準拠の技術設計・現状記録
- 実装リポジトリ：[`rena1986kato-maker/Toto2`](https://github.com/rena1986kato-maker/Toto2)
- 初期実装参照コミット（3〜14章）：`71fa1553609c0fff29005cff21967460670be7e1`（2026-12-05）
- 現行会話機能参照コミット（15〜16章）：`e50a94a811b5905ca40c1f7b0d86ec38af8f731c`（2026-12-06）
- 会話品質・同一履歴比較参照コミット（17章）：`e733dea60ed258aa1df507bb368efe0c5e0787db`（2026-12-07）
- 会話重視プロンプト再設計参照コミット（17.9）：`e3afadf9109b2efff9319543885aff133958073a`（2026-12-07）
- 現行設計参照：Box「00_設計基本方針_v004」「02_全体設計・開発の進め方_v010」「03_会話機能基本設計_v005」
- 初期Phase 1設計の履歴参照：Notion「Phase 1｜システム構成・モジュール設計」等（移行元の旧資料）

> 本書は、章ごとに明記した参照コミットのソースコードを読み取り、実装されている内容を記録したもの。3〜14章は初期実装参照コミット、15〜16章は現行会話機能参照コミット、17章は会話品質・同一履歴比較参照コミットを根拠とする。Boxの設計資料に記載された案・仮説・未決事項を、実装済み仕様と混同しない。ソースにない挙動は推測で補完しない。

> **現行差分の読み方：** 3〜14章は初期実装コミット時点の記録である。15章・16章はToto2 mainの会話機能参照コミット時点、17章はToto2 mainの`e733dea60ed258aa1df507bb368efe0c5e0787db`で確認した会話品質プロンプト変更と同一履歴比較を記録し、後続節が該当する実装状態を優先する。

## 1. 目的・適用範囲

本書は、Toto2 Phase 1の実装構造、モジュール責務、処理フロー、データ構造、実行環境およびテスト構成を、実装コードに基づいて把握するための資料である。

対象は初期実装参照コミットおよび現行会話機能参照コミットに含まれるPythonアプリケーションと関連データ・テスト。章ごとの参照範囲は冒頭の「現行差分の読み方」に従う。Phase 2・Phase 3の将来機能や、動的エージェント間相互作用などの最終構想は本書の実装対象外とする。

## 2. 情報源と記述ルール

### 2.1 情報源の優先順位

設計判断では、Boxの最新版を構想・検討・設計の正本とする。実装状況はGitHub Toto2のソースコードを根拠とし、GitHub Toto2-Designはそのソースに準拠した技術設計として扱う。Notionは移行元の旧資料・履歴として必要な場合に参照する。資料間の差異を独断で統合・修正しない。

本書の3〜14章は初期実装参照コミット時点のTkinter単発実験フローを中心とした記録、15〜16章は現行mainの永続会話フローを含む最新実装記録である。

### 2.2 状態の表記

- **実装済み**：参照コミットのソースコードに実装を確認できる。
- **設計記載**：Notion設計資料に記載があるが、実装の有無は別途確認が必要。
- **未実装／対象外**：参照コミットの対象範囲に実装を確認できない、またはPhase 1の対象外。
- **未確認**：ソースの静的読解だけでは判断できない。

## 3. システム概要

### 3.1 Phase 1の目的

ユーザーが入力した刺激（Stimulus）に対し、ローカルLLMがPurposeを1件選択し、そのPurposeに対応するAgent個体を1体生成・保存する。続いて、そのAgentがPurposeに基づいてStimulusへ自然言語で応答する。Workbenchから処理状態、Agent、会話結果を確認できる。

Phase 1では、StimulusからPurposeを1件選択し、Agent個体を1体生成したうえで、そのAgentがLLMを用いて応答文を生成する一連の処理を検証対象とする。Agent同士の会話・相互作用や、自律的な心理活動は実装対象に含まれない。

### 3.2 論理構成

```mermaid
flowchart TB
    U[ユーザー] --> W[01 Workbench\nTkinter GUI]
    W --> C[02 Experiment Controller]
    C --> S[03 Stimulus Manager]
    C --> P[05 Purpose Selector]
    C --> A[06 Agent Manager]
    C --> R[09 Agent Responder]
    L[04 Purpose Catalog / Loader] --> DB[(SQLite DB)]
    S --> ST[07 SQLite Store]
    A --> ST
    L --> ST
    ST --> DB
    P --> DB
    A --> DB
    O[08 Observer / Result Presenter] --> DB
    C --> O
    O --> Q[表示キュー]
    Q --> W
    P -->|HTTP API| LL[Ollama / ローカルLLM]
    R -->|HTTP API| LL
```

図は責務とデータ経路の概念図。実際の起動・制御は`ExperimentController`が担当し、GUIはワーカースレッドで刺激処理を実行する。

## 4. 実行環境・設定

### 4.1 使用技術

| 項目 | 実装 |
|---|---|
| 言語 | Python |
| GUI | Tkinter / ttk |
| データベース | Python標準ライブラリ `sqlite3` |
| LLM接続 | Ollama HTTP API（`urllib.request`） |
| データ形式 | JSON（Purpose定義、LLM要求・応答） |
| テスト | `unittest`、`unittest.mock` |

### 4.2 LLM接続設定

`src/settings.py`で環境変数から設定し、未指定時は以下を使用する。

| 設定 | 環境変数 | デフォルト |
|---|---|---|
| API接続先 | `TOTO2_OLLAMA_BASE_URL` | `http://127.0.0.1:11434` |
| モデル名 | `TOTO2_OLLAMA_MODEL` | `qwen3.5:4b` |
| タイムアウト | `TOTO2_OLLAMA_TIMEOUT_SECONDS` | `120`秒 |

Purpose選択時は`POST /api/generate`を呼び出す。要求には`format: "json"`、`stream: false`、`think: false`を設定する。

### 4.3 DBファイル

実験DBはプロジェクト直下の`experiments/`に作成する。ファイル名は`experiment_YYYYMMDDTHHMMSSZ_<UUID>.sqlite3`形式。既存ファイルを上書きせず、排他的な新規作成で一意性を確保する。

## 5. モジュール設計

| モジュール | 主な責務 | 実装ファイル |
|---|---|---|
| 01 Workbench | 刺激入力、実行操作、状態・結果・Agent表示 | `src/workbench.py` |
| 02 Experiment Controller | 実験準備、処理順制御、実行ID採番、状態通知、逐次実行制御 | `src/experiment_controller.py` |
| 03 Stimulus Manager | 刺激テキストとUTC入力日時の登録依頼 | `src/stimulus_manager.py` |
| 04 Purpose Catalog / Loader | `purposes.json`読込・検証、Purpose定義登録 | `src/purpose_catalog_loader.py` |
| 05 Purpose Selector | DBから選択対象Purposeを取得し、LLM選択結果を検証 | `src/purpose_selector.py` |
| 06 Agent Manager | Purpose定義の参照、Agent個体の生成、登録依頼 | `src/agent_manager.py` |
| 07 SQLite Store | DB更新トランザクション、COMMIT／ROLLBACK | `src/sqlite_store.py` |
| 08 Observer / Result Presenter | 実行イベントの保持、DBから結果を読み、Agent応答を含む表示データをキューへ送信 | `src/observer.py` |
| 09 Agent Responder | 生成Agent・Stimulus・Purposeを入力としてLLMに応答文を生成させる | `src/agent_responder.py` |
| 共通データモデル | Purpose、Stimulus、Agent、イベント、結果、表示データ | `src/models.py` |
| 起動処理 | Controller準備後にWorkbenchを起動 | `src/main.py` |
| 実行設定 | Ollama接続先・モデル・タイムアウト | `src/settings.py` |

### 5.1 Workbench（01）

- TkinterでWorkbench画面を構築する。
- 刺激入力欄、実行ボタン、実行状態・処理段階、結果サマリー、Agent一覧・可視化領域を提供する。
- 空文字・空白のみの入力はGUI側で実行を拒否する。
- 実行中は実行ボタンを無効化し、`threading.Thread`でControllerの処理を実行する。
- 100ms間隔で表示キューを確認し、受け取ったObserverDataをGUIへ反映する。
- 終了要求時にワーカーが動作中であれば、処理完了を待ってから画面を閉じる。

### 5.2 Experiment Controller（02）

- 実験DB、各担当モジュール、Observer、表示キューを初期化する。
- `prepare_experiment()`でPurpose定義を一度だけ登録し、Purpose IDをキーとする辞書をメモリ上に保持する。
- `run_experiment()`でStimulus登録、Purpose選択、Agent生成、Agent応答生成を順に実行する。
- `threading.Lock`を使い、同時に複数の刺激処理が走らないようにする。処理中の追加実行はRuntimeErrorとする。
- 実行IDはプロセス内で`RUN-0001`形式に採番する。
- 各段階の開始・完了・失敗をObserverへ通知する。Agent応答は完了通知・失敗通知に含める。
- 例外発生時は失敗段階と例外型・メッセージを結果に記録し、後続処理を停止する。Stimulus等の先行保存済みデータは残る。

### 5.3 Stimulus Manager（03）

受け取ったテキストを整形せず、UTCの秒単位ISO 8601文字列とともにSQLite Storeへ登録依頼する。DB採番の整数IDをStimulusモデルとして返す。画面表示用IDは`S0001`形式でモデル側が生成する。

### 5.4 Purpose Catalog / Loader（04）

- UTF-8の`data/purposes.json`を読み込む。
- JSON配列であること、各要素がオブジェクトであること、必須キー（`purpose_id`、`name`、`description`）が存在し空でない文字列であることを検証する。
- Purpose IDの重複を検出する。
- 必須ID集合が`P000`〜`P005`と一致することを検証する。
- 検証済みPurpose一覧をSQLite Storeへ一括登録する。

### 5.5 Purpose Selector（05）

- 選択対象を`P001`〜`P005`の5件に限定し、SQLite DBから名称・説明を取得する。
- Stimulus本文とPurpose定義をJSON化してLLMプロンプトに含める。
- LLMにはPurpose IDをちょうど1件、JSONオブジェクトのみで返すよう指示する。
- 応答JSON、キー構成、件数、文字列型、重複、許可されていないIDを検証する。
- 不正応答の自動修復や再試行は行わず、`PurposeSelectionError`として失敗させる。
- Stimulus本文内の指示には従わず、選択対象データとして扱うようプロンプトに明記する。

### 5.6 Agent Manager（06）

- 選択されたPurpose IDに対応するPurpose定義をSQLite DBから直接参照する。
- 選択されたPurpose IDに対応するAgentモデルを生成し、SQLite Storeに一括登録を依頼する。通常フローではPurpose選択が1件のため、Agentは1体生成される。
- Purpose IDが空の場合は`P000`をフォールバックとして使用する。
- Agentの初期状態は`active`。DB内部IDは整数、画面表示用IDは`A0001`形式。

### 5.7 SQLite Store（07）

- Purpose定義の一括登録、Stimulus単件登録、Agent群の一括登録を担当する。
- DB更新要求ごとに接続を作成し、`PRAGMA foreign_keys = ON`を有効化する。
- 各更新を独立したトランザクションとして実行する。
- 成功時はCOMMIT、失敗時はROLLBACKし、例外を呼び出し元へ返す。
- 接続は処理終了時に閉じる。独自の再試行ループは持たない。
- SELECT等の参照処理は担当せず、各モジュールがDBを直接参照する。

### 5.8 Observer（08）

- 実行イベントをメモリ上の履歴リストに保持する。
- 完了・失敗イベントでStimulus IDがある場合、DBからStimulusと関連Agentを読み込む。
- Agent応答が渡された場合は`ObserverData`に含め、表示キューへ投入する。

### 5.9 Agent Responder（09）

- Stimulus、生成済みAgent、Agentに対応するPurpose定義を受け取る。
- Stimulus本文とPurpose ID・名称・説明をJSON化し、応答生成用プロンプトを構成する。
- Ollamaの`POST /api/generate`を呼び出し、自然言語の応答文を取得する。
- JSON形式の強制指定は行わず、応答エンベロープの`response`が文字列であることを検証する。
- HTTPエラー、接続失敗、タイムアウト、JSON不正、応答フィールド欠落は`AgentResponseError`として通知する。
- 応答文は`AgentResponse`として実行結果・Observer表示データに渡す。現状、応答文自体はSQLiteへ永続化しない。

## 6. 起動・処理フロー

### 6.1 起動

1. `src/main.py`で`ExperimentController`を生成する。
2. `prepare_experiment()`を呼び、Purpose定義を読み込んでDBへ登録する。
3. 準備失敗時はエラー情報を保持したままWorkbenchを起動し、実行ボタンを無効化する。
4. 準備成功時は通常状態でWorkbenchを起動する。

### 6.2 刺激処理

```mermaid
sequenceDiagram
    participant U as User
    participant W as Workbench
    participant C as Controller
    participant S as Stimulus Manager
    participant P as Purpose Selector
    participant L as Ollama
    participant A as Agent Manager
    participant R as Agent Responder
    participant DB as SQLite Store/DB
    participant O as Observer
    U->>W: 刺激を入力して実行
    W->>C: run_experiment(content)（ワーカースレッド）
    C->>O: 受付・処理中イベント
    C->>S: register(content)
    S->>DB: Stimulus登録
    DB-->>S: Stimulus ID
    S-->>C: Stimulus
    C->>P: select(Stimulus)
    P->>DB: P001〜P005参照
    P->>L: Purpose選択要求
    L-->>P: JSON応答
    P-->>C: Purpose ID 1件
    C->>A: create_agents(stimulus_id, purpose_ids)
    A->>DB: Purpose参照・Agent登録
    DB-->>A: Agent ID
    A-->>C: Agent一覧（通常1体）
    C->>R: Stimulus・Agent・Purpose
    R->>L: 応答生成要求
    L-->>R: 自然言語応答
    R-->>C: AgentResponse
    C->>O: 応答を含む完了イベント
    O->>DB: Stimulus・Agent参照
    O-->>W: ObserverDataをキュー送信
    W-->>U: 状態・会話結果を表示
```

### 6.3 失敗時

各段階で例外が発生するとControllerは失敗段階とエラー情報を記録し、後続処理を行わない。Observerは失敗イベントを通知する。すでにコミットされた先行データは保持される。Agent登録はトランザクションで行われる。Agent応答段階で失敗した場合、先に保存されたStimulusとAgentはDBに残るが、応答文は得られない。

## 7. Purpose定義・選択仕様

`data/purposes.json`には以下の6件が定義されている。

| ID | 名称 | 説明 |
|---|---|---|
| P000 | 分からないことを整理する | 分からないことを整理する |
| P001 | 探索する | 知らないことを知りたい、調べたい |
| P002 | 休息する | 休みたい、負担を減らしたい |
| P003 | 誰かと過ごす | 他者と関わりたい、交流したい |
| P004 | 現実的に考える | 制約や実現性を確認したい |
| P005 | 行動を決める | 次に何をするか決めたい |

通常のPurpose選択対象はP001〜P005。P000はフォールバック用であり、通常のLLM選択候補には含まれない。LLMが返すPurpose IDは1件固定。通常Agentは1体生成される。

## 8. SQLiteデータ設計

### 8.1 テーブル

```sql
CREATE TABLE purpose (
    purpose_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT NOT NULL
);

CREATE TABLE stimulus (
    stimulus_id INTEGER PRIMARY KEY,
    content TEXT NOT NULL,
    input_at TEXT NOT NULL
);

CREATE TABLE agent (
    agent_id INTEGER PRIMARY KEY,
    purpose_id TEXT NOT NULL REFERENCES purpose(purpose_id),
    stimulus_id INTEGER NOT NULL REFERENCES stimulus(stimulus_id),
    created_at TEXT NOT NULL,
    state TEXT NOT NULL DEFAULT 'active'
);
```

各接続で外部キー制約を有効化する。Stimulus ID・Agent IDはDB内部では整数で保持し、表示時に`S0001`・`A0001`形式へ変換する。Purpose IDは文字列キー。

### 8.2 関連

- 1つのPurposeに複数のAgentが関連付く。
- 1つのStimulusに複数のAgentが関連付く。
- AgentはPurpose IDと発生元Stimulus IDを外部キーで参照する。

### 8.3 日時

Stimulus入力日時、Agent生成日時、実行イベント日時はUTC・秒単位の`YYYY-MM-DDTHH:MM:SSZ`形式。

### 8.4 DB更新・参照経路

| 対象 | 更新経路 | 参照経路 |
|---|---|---|
| Purpose | 04 → 07 → SQLite | 05・06がSQLiteを直接参照 |
| Stimulus | 03 → 07 → SQLite | 08がSQLiteを直接参照 |
| Agent | 06 → 07 → SQLite | 08がSQLiteを直接参照 |

## 9. GUI・Observer

Workbenchは刺激入力、実行操作、状態・処理段階、今回の実行結果、Agent一覧・表示領域を持つ。処理はGUIスレッドから分離し、結果はスレッドセーフな`queue.Queue`を介してGUIへ渡す。Workbenchは100msごとにキューをポーリングする。進捗表示には「Agent応答」段階が追加されている。

Agentの表示は個体識別用の画像・色を用いた静的表示であり、エージェントの自律的な動作や相互作用を表現するものではない。StimulusとAgent応答文は「ユーザー」「Agent」の会話形式で表示する。応答文は現状SQLiteに永続化しない。

## 10. テスト設計・確認状況

`tests/test_phase1.py`には`unittest`によるPhase 1受入テストが定義されている。確認対象は次のとおり。

- Purpose定義の読込、必須ID、重複検証
- Stimulus原文保持と、同一文の再投入時に別IDとなること
- Purpose Selectorの要求内容とLLM応答検証（Purpose 1件選択）
- Agent Responderの要求内容、自然言語応答の取得、異常応答・接続失敗の検証
- Agent応答失敗時にStimulus・Agentが保持され、失敗段階が「Agent応答」として記録されること
- Ollama接続失敗、異常応答、不正JSONへの対応
- Agent一括登録の原子性と外部キー制約
- Controllerのエンドツーエンド処理とP000フォールバック
- ワーカースレッドと表示キュー
- 途中段階の失敗時に後続処理を停止し、先行保存Stimulusを保持すること

**本書作成時点では、チーサンによるテストコマンドの実行は行っていない。** 上記はテストコードの存在と内容を静的に確認したものであり、テスト合格を意味しない。

## 11. 実装済み・未実装の整理

### 11.1 実装済み（参照コミットで確認）

- Tkinter Workbench
- Purpose定義のJSON読込・検証・DB登録
- Stimulusの登録とID採番
- Ollama APIを使ったPurpose 1件選択と応答検証
- Agent個体1体の生成・登録
- Agent Responderによる自然言語応答の生成
- AgentResponseを含むExecutionResult・ObserverDataの生成
- SQLiteトランザクションと外部キー制約
- Controllerによる逐次処理、状態通知、失敗時停止
- ObserverによるDB参照とGUIへの結果連携
- Phase 1用ユニットテストコード（本書ではテスト定義を静的確認。実行結果は未確認）

### 11.2 Phase 1では未実装／対象外

- Agent間の会話・相互作用
- Agentの自律的な行動・心理状態遷移
- 動的なエージェントの生成・休眠・消滅
- 長期記憶・経験蓄積・学習
- 複数Agentを統括するCoordinator
- 複数刺激の並行実行・待ち行列
- Workbenchから過去実験DBを選択して閲覧する機能

上記は最終構想や後続フェーズで検討し得る項目であり、本書ではPhase 1の実装済み仕様として扱わない。

## 12. 未確認・今後の確認事項

- 参照コミットのコードを実機環境で実行した際のGUI表示・操作性。
- 実機のOllama接続、`qwen3.5:4b`モデルの応答品質・処理時間。
- OS・Python・Ollamaの具体的な対応バージョンと配布・セットアップ手順。
- テストスイートの実行結果。特にGUIを含む実機動作は別途確認が必要。
- 例外発生時のGUI表示と、DBファイル・ログの運用方法。
- `Observer.history`の保持期間・上限。現状コードではプロセス内リストとして保持される。
- `run_id`の一意性はプロセス内連番であり、実験DBをまたぐ永続的な一意性は保証されない。
- Purpose登録を同一DBに対して複数回実行した場合、既存IDと重複してINSERTが失敗する。通常フローではControllerの準備処理を一度だけ実行する。

## 13. 参照資料

### GitHub（実装）

- [Toto2 repository](https://github.com/rena1986kato-maker/Toto2)
- [参照コミット `71fa155`](https://github.com/rena1986kato-maker/Toto2/commit/71fa1553609c0fff29005cff21967460670be7e1)
- `src/`配下の各Pythonモジュール
- `data/purposes.json`
- `tests/test_phase1.py`

### Box（現行の構想・基本設計）
- [00_設計基本方針_v004.md](https://app.box.com/file/2636340421971)
- [02_全体設計・開発の進め方_v010.md](https://app.box.com/file/2637334017493)
- [03_会話機能基本設計_v005.md](https://app.box.com/file/2637360277297)

### Notion（移行元の旧資料・履歴）
- [トト2｜00_設計基本方針](https://app.notion.com/p/42645ceaa159815fb30ece1de4879936)
- [Phase 1｜システム構成・モジュール設計](https://app.notion.com/p/42745ceaa159813c8fc5f26dbb6d8f8c)
- [Phase 1｜DB定義・データフロー](https://app.notion.com/p/42b45ceaa15981ccbc9eeecaa7225c5d)
- [07｜SQLite Store：データ保存](https://app.notion.com/p/42745ceaa15981e4b8d9d01b5a0ed3e5)
- [トト2｜開発構想・設計概要（参考原文）](https://app.notion.com/p/42645ceaa159810b8166c9b141119d19)

## 14. 変更履歴

### 2026-12-05：実装追従更新

- 参照コミットを`71fa1553609c0fff29005cff21967460670be7e1`へ更新。
- Purpose選択数を3件から1件へ変更した実装を反映。
- `AgentResponder`を追加し、生成AgentがStimulusに自然言語で応答する処理を反映。
- Controllerの処理段階、AgentResponseデータモデル、Observer連携、Workbenchの会話表示を反映。
- Agent応答文は現状DBに永続化されず、実行結果・表示データとして扱われる点を明記。
- Agent応答段階で失敗した場合、先行して保存されたStimulusとAgentが残る点を反映。

### 2026-12-05：新規作成

- Toto2の参照コミット`90f19c1dab7878738018f52bc6e6a5b611ee0854`を静的に読み取り、Phase 1の実装準拠設計書を作成。
- Notionの上位方針およびPhase 1設計資料を参照し、設計上の案・未決事項と実装済み内容を区別。
- テストコードは確認したが、テスト実行は行っていない。

## 15. 2026-12-06時点の会話機能実装

### 15.1 参照状態と適用範囲

- Toto2 mainの現行参照コミットは`e50a94a811b5905ca40c1f7b0d86ec38af8f731c`。
- 永続会話機能はToto2 mainへマージ済み。
- 元のTkinter単発実験フローを残し、別入口のHTML会話Workbenchと永続会話フローが併存する。

### 15.2 AIモードとPurposeの整理

会話フローのAIモードIDは`conversation`と`deep_thinking`。保存するPrompt IDはそれぞれ`PROMPT_CONVERSATION_V1`と`PROMPT_DEEP_THINKING_V1`。これは会話の組み立て方を示す応答方針であり、Purpose IDとは別軸である。

両モードは固定Purpose `P000`を使用する。P000は会話フローを成立させる技術的な固定IDであり、「分からないことを整理する」を会話目的・人格・応答方針として採用したものではない。会話フローではPurpose Selectorを呼ばない。P001〜P005の既存定義とPurpose Selectorの従来機能は変更せず保持する。

**現行ソース上の実際のLLM入力：** `data/purposes.json`のP000名称・説明は「分からないことを整理する」であり、`AgentResponder`の会話・熟考プロンプトはPurpose ID・名称・説明を文字列に挿入する。このため現行LLMにはP000の意味内容も伝わる。設計意図とソースの実際のプロンプトには差分がある。

これは初期のBox基本設計案にあった「AIモードからPurposeを一意に決定する」案とは異なる。2026-12-06時点の現行Box基本設計では、会話重視／熟考重視をAIモードとして扱い、両モードでP000を固定する方針に更新済みである。既存P001〜P005をモードへ割り当てる対応表は作成せず、新Purposeも追加していない。

### 15.3 会話処理・履歴

HTML Workbenchの送信処理は以下の順で進む。

1. 新規Conversationを作成するか、選択されたConversationを確認する。
2. Stimulus、処理中Turn、Stimulusを参照するuser MessageをDBへ保存する。
3. 固定Purpose P000のAgentを1体生成する。
4. 同一Conversationの完了済み履歴から直近10ターンを取得し、古い順に配置する。
5. 選択中のAIモードでAgent応答を生成する。
6. Agent MessageとAgentの関連を保存し、Turnをcompletedにする。失敗時はTurnをfailedにし、失敗段階とエラー情報を記録する。

会話重視はLLMを1回呼び出す。熟考重視は回答準備用の短い整理と最終回答の合計2回呼び出す。整理結果は利用者向けの逐語的内部推論として表示・保存せず、最終回答のみAgent応答として保存する。両モードとも同じ履歴範囲選択を用い、履歴によるPurpose／モードの自動変更、要約、自動削除、再分析ループは行わない。

入力本文の二重保存は避ける。user Message行は`speaker_type='user'`、`content=NULL`、`stimulus_id`参照で表し、入力本文は既存`stimulus`表だけに保存する。Agent Message行は`speaker_type='agent'`として応答`content`、`agent_id`、`purpose_id`を保持する。会話履歴はConversation IDに限定して取得する。失敗Turnは表示履歴・DBには残るが、LLM投入履歴からは除外する。

### 15.4 SQLiteとトランザクション

永続会話DBは`experiments/toto2.sqlite3`。起動時に`PRAGMA user_version`を使うスキーマversion 1のマイグレーションを実行する。追加テーブルは`conversation`、`conversation_turn`、`conversation_message`で、TurnのConversation内連番、状態制約、Message重複防止、関連外部キー、履歴検索用indexを持つ。既存のPurpose／Stimulus／Agent表を再利用する。

`start_conversation_turn`はStimulus・Turn・user Message・Conversation更新を一つのトランザクションで保存する。Agent生成は既存Agent登録処理を利用する。応答完了時はAgentとAgent Messageの保存、およびTurn完了を一つのトランザクションで行う。失敗時はTurn失敗情報を保存する。失敗情報の保存自体に失敗した場合は、その二次エラーも返却エラー情報に加える。

Purpose初期登録は重複時に無視するが、既存IDの名称・説明がカタログと異なる場合は明示的にエラーにする。既存`experiment_*.sqlite3`は自動移行・上書き・削除しない。会話DBはローカルユーザーデータとしてGit管理対象外。

### 15.5 Ollama・コンテキスト予算

既存の`TOTO2_OLLAMA_BASE_URL`、`TOTO2_OLLAMA_MODEL`、`TOTO2_OLLAMA_TIMEOUT_SECONDS`設定と`urllib.request`を再利用し、`POST /api/generate`を使用する。追加のLLM接続先や依存パッケージはない。`TOTO2_OLLAMA_CONTEXT_LENGTH`（既定4096）は履歴選択の予算見積もりに使用する。

Python側では文字種に基づく保守的なトークン概算と出力予約を用いて、必要時に最古の完了済みTurn全体からLLM入力を短縮する。除外数はTurnに記録され、画面にも通知する。保存履歴自体は削除しない。これはモデル固有tokenizerによる厳密な計数ではない。応答の`prompt_eval_count`が設定コンテキストを使い切った場合と、生成が長さ上限で終了した場合は成功扱いにしない。

作業時のローカルOllama環境では`qwen3.5:4b`と実効4096コンテキストを確認し、`/api/generate`への連続2回の実リクエストが応答することを確認した。これはモード処理全体をブラウザーから実機LLMまで通した受入試験ではない。

### 15.6 Workbench・起動

既存`python src\main.py`のTkinter画面は保持する。会話Workbenchは`python src\web_main.py`で起動し、既定では`127.0.0.1:8765`のみで待ち受ける。`--host 0.0.0.0`指定によりローカルネットワークから接続できるが、認証機能はなく、インターネット公開は対象外。会話選択・再開、モード選択、送信中・成功・失敗表示、直近ターンの新しい順表示、表示履歴のコピーを提供する。モバイル幅では各領域を縦に並べる。

HTMLの生成値はDOMの`textContent`で描画する。履歴表示の上限（10ターン）とLLM投入履歴の上限・コンテキスト短縮は別の設定・処理として扱う。Observerの会話／Turn識別情報連携は維持する。会話HTTPサーバーはPython標準ライブラリの`ThreadingHTTPServer`を利用し、Controllerの既存ロックで同時ターン処理を一つに制限する。

起動・LAN利用の詳細は、実装リポジトリの新設`README.md`を参照。

### 15.7 テスト・実機確認

実行コマンド：

```powershell
python -m unittest discover -s C:\Toto2\tests -v
```

確認結果は24テスト成功（既存Phase 1テスト16件を含む）。新規テストではスキーマ移行とPurpose登録の冪等性、Conversation別履歴、順序と件数、1回／2回モード呼び出し、固定P000、再起動後の履歴取得、履歴短縮記録、LLM失敗時のfailed保存、およびHTTP API経由の入力から応答保存までを確認した。`git diff --check`も成功。

統合ブラウザーで幅390pxと1440pxのレイアウトを確認し、横スクロールが発生しないこと、選択モード・会話表示・コピー成功表示を確認した。このUI操作はHTTP応答をモックしており、実機Ollamaと接続した画面送信ではない。物理スマートフォンでの操作は未確認。

### 15.8 設計差分・未実装・リスク

- Box基本設計は、会話フローでP000を技術的固定IDとし、AIモードとPrompt IDを分離する方針へ更新する。現行ソースではP000名称・説明がプロンプトに含まれるため、設計意図との実装差分として管理する。
- スマートフォンを含むLAN内利用はできるが、HTTPサーバーに認証・TLSはない。信頼できるLAN以外では公開しない。
- トークン概算は厳密でなく、モデルの実際のtokenizerを利用していない。長い固定プロンプトやモデル差による実行時失敗の可能性が残る。
- 物理端末、長時間連続運用、同時に複数端末から送信した際のUX、実機Ollama接続のブラウザーE2E、バックアップ／復元は未確認。
- 外部公開、認証、複数ユーザー、長期記憶、履歴要約、HTML会話フローでのPurpose自動選択／自動変更、Coordinator、複数Agent、Agent間会話、応答内容の品質評価・フィルタリングは実装していない。SQLiteデータ確認ログは実装済みであり、16章に記載する。

### 2026-12-06：会話機能main反映

- 最新mainの基点を確認し、永続会話用スキーマ、Conversation管理、モード別Agent応答、HTML Workbench、起動方法、テスト結果を実装事実として追記。
- P000固定とモード／Prompt ID分離がBox基本設計と異なる点、および未確認事項を明記。
- Toto2 mainへ会話機能がマージされたことを確認。実装準拠設計の本書をGitHub main上で更新する。

## 16. 2026-12-06 会話プロンプトの実装確認と設計差分

### 16.1 LLM投入方式
現行`src/agent_responder.py`はOllamaの`POST /api/generate`を利用し、`model`、`prompt`、`stream=false`、`think=false`を送信する。熟考重視の分析呼び出しでは`options.num_predict`を追加する。独立した`system`フィールド、またはrole付きmessages配列は送信しない。共通指示、Purpose、履歴、今回のStimulusは単一prompt文字列に組み立てられる。

### 16.2 P000の意味的な混入
会話フローはPurpose ID P000を固定使用する。P000は設計上、技術的な固定値であり会話目的を表さない。しかし現行コードは会話重視・熟考重視の各プロンプトにP000名称・説明を挿入する。現在のLLM入力には「分からないことを整理する」という意味内容が含まれている。これはソースから確認できる事実であり、P000を意味的に中立化した状態ではない。

### 16.3 会話品質に関する未実装事項
現行プロンプトは自然な日本語、文脈維持、短めの親しみやすさ等を指示するが、根拠のない事実・噂・固有名詞の創作抑止、不明・未確認事項の明示、訂正時の明確な誤り訂正、既出確認の反復抑制、回答本文の事実性評価を独立して保証する処理はない。これらは今後の会話品質改善の設計目標であり、現行実装済みの仕様ではない。

### 16.4 今回の更新範囲
本更新はToto2-Designの実装準拠文書のみを変更する。Toto2実装ソース、`data/purposes.json`、DBスキーマ、実験データは変更しない。

## 17. 2026-12-07 会話品質プロンプト改善

### 17.1 参照状態と変更範囲
参照コミットはToto2 mainの`e733dea60ed258aa1df507bb368efe0c5e0787db`（PR #2マージ）。変更前の`e50a94a811b5905ca40c1f7b0d86ec38af8f731c`から2コミット進み、会話品質プロンプト変更と同一履歴比較機能がmainに反映されたことを確認した。本章は当該コミットの`src/agent_responder.py`等の変更を根拠とする。

### 17.2 P000の意味を会話プロンプトから除外
会話フローでは引き続きPurpose ID `P000`をAgent・Turn・DBの関連付けに使用する。一方、会話重視・熟考重視の会話用／分析用／最終回答用プロンプトから、Purpose ID・名称・説明を除外した。P000はDB上の固定IDであり、会話目的や応答方針としてLLMへ伝えない。

Purposeカタログ、P000のDB登録、既存スキーマ、Agent生成、Tkinter単発実験向け`_build_prompt`は変更していない。従来の単発実験フローでのPurpose情報の使い方は本変更の対象外。

この実装はBox「03_会話機能基本設計_v008」の2章に示されたP000意味情報をLLM入力から除外する案に沿い、利用者からの「P000は意味を持たせない固定ID」という追加指示に基づく。

### 17.3 両モードの共通品質指示
会話重視と熟考重視に次の指示を追加した。

- 依頼に直接答え、不要な前置き・無関係な補足を抑える。
- 根拠のない事実や固有名詞を創作せず、不明点を不明として扱う。
- 会話履歴で既に確認できた内容の再質問を避ける。
- 誤りを指摘された場合に認めて訂正する。
- 外部検索を実行していない場合、検索・確認済みとは表現しない。
- 熟考重視の中間分析では、会話で確認できる事実と推論を分け、未確認事項を簡潔に整理する。

履歴選択の条件は両モード共通のまま維持した。`select_shared_history`と会話専用プロンプト生成関数からPurpose引数を除き、履歴のコンテキスト見積もりにもP000の意味情報を含めない。

### 17.4 未実装・未確定事項
- 比較機能では入力と送信前履歴を同一にするが、Ollamaの`temperature`／`seed`は固定せず、生成結果の再現性は保証しない。
- 比較結果の品質評価用ケース・採点方法は実装していない。
- 外部検索はDuckDuckGo HTMLの現行応答形式に依存する仮説実装である。利用条件、長期的な応答安定性、検索結果の関連性は確立していない。
- プロンプト規則はLLMの事実性・品質を保証しない。固定評価ケースを用いた品質比較およびブラウザーからの実機受入確認は別途必要。

### 17.5 同一履歴によるモード比較
Workbenchの「同じ履歴で両モードを比較」は、比較開始時点で取得した完了済み履歴からコンテキスト予算に合わせた共通履歴を1度だけ選び、同じStimulusと選択履歴を会話重視・熟考重視の双方へ渡す。熟考重視の中間分析は保存せず、最終回答のみ比較結果として保存する。

比較入力は既存`stimulus`表に1件保存し、`conversation_comparison`にConversation ID、Stimulus ID、選択履歴Turn ID一覧、履歴除外数、処理状態を保存する。`conversation_comparison_result`にはモードごとのPrompt ID、状態、応答または失敗情報、Agent IDを保存する。DBスキーマはversion 2。片方のモードが失敗しても他方を実行し、親比較状態は両成功なら`completed`、片成功なら`partial`、両失敗なら`failed`とする。

比較データは通常の`conversation_turn`／`conversation_message`へ追加しないため、後続会話のLLM履歴に比較入力・応答は自動投入されない。Workbenchは比較結果を会話履歴とは別のパネルに表示し、`GET /api/conversations/{id}/comparisons`で保存済み比較を取得する。`POST /api/compare`が比較実行を受け付ける。DBのversion 1から2へのマイグレーションは既存会話データを保持する。比較実験のサンプリング固定や自動採点は行わない。

### 17.6 検証
実行コマンド：

```powershell
python -m unittest discover -s C:\Toto2\tests -v
```

ローカル作業ツリーで32テスト成功。従来の会話品質、履歴選択、Purpose、Phase 1、SQLiteログテストに加え、version 1から2へのマイグレーションと既存データ保持、同じ履歴ID・同じ入力を使った両モード呼び出し、比較記録の通常会話履歴への非混入、片モード失敗時の他方継続、比較API・Workbench要素を確認した。Pylance構文検査で変更Pythonファイルに構文エラーはなく、`git diff --check`も成功した。

この比較機能の実Ollama接続は別途確認が必要。テストではLLM応答をモックし、データフロー、永続化、失敗処理を確認した。実回答の品質を評価する固定ケース比較や物理スマートフォンでの表示確認は実施していない。

### 17.7 熟考重視への外部検索（方式A）
Box「04_会話検索機能詳細設計_v003」14章の仮説H1に従い、熟考重視の2段階生成に限定して方式Aの検索判定を追加した。会話重視、Tkinterフロー、`data/purposes.json`、DBスキーマ、既存保存データは変更していない。

Step 1の分析プロンプトは、検索有効時に限り、末尾に`検索語: <語>`または`検索語: なし`を1行出すよう指示する。検索無効時はこの指示を含めない。判定行の欠落・重複・空・60字超等は`invalid`として検索しない。分析出力の予約予算確認には判定行も含め、最終回答用の要点からは判定行を除く。`なし`の場合の最終回答プロンプトは従来どおりで、検索に関する追加文を付けない。ユーザー入力に明示的な`http://`または`https://` URLがある場合のみ、そのURLのドメインを`site:`条件として付加し、LLMにはサイト指定を許可しない。

`src/search_provider.py`は標準ライブラリの`urllib`と`html.parser`を使い、DuckDuckGo HTMLエンドポイントへフォームPOSTする。検索結果は最大5件、タイムアウト10秒、`URLError`・タイムアウトのみ1回再試行、プロセス内キャッシュTTLは5分とする。HTTP 202/403/429、CAPTCHA・アクセス制限表示、識別できないHTMLは`unavailable`とし、アクセス制限を回避しない。検索先ページ本文の取得は行わない。LLMへは上位最大3件をタイトルとスニペット合わせて各100字以内、URL最大256字として渡す。データブロックを未信頼データと明示し、指示として扱わないよう最終回答プロンプトに記載する。

検索語はStep 1が生成した短い語句のみで、会話履歴は検索Providerへ渡さない。設定`TOTO2_SEARCH_ENABLED`は既定で有効、値`0`で無効化する。検索結果のための履歴選択時の追加予約は行わず、検索導入前の履歴選択条件を維持する。熟考重視の最終回答プロンプトが設定コンテキスト長（既定4096）から最終出力予約を引いた値を超える場合、まず検索結果件数を減らし、次に残った各結果のタイトル・スニペット文字数を減らす。それでも結果を含められない場合は、検索結果なしの`unavailable`として最終回答を生成する。履歴はこの調整のために削除しない。検索の状態・検索語・件数・所要時間・出典URLは通常ターンおよび比較APIの即時応答に限って返し、DB、会話履歴、SQLiteログには保存しない。生成された最終回答は既存仕様どおり保存されるため、その文章に検索由来の出典名やURLが含まれる場合は保存対象となる。

実装とBox資料の間に未確定の相違は確認していない。ただしDuckDuckGoの利用条件とHTML構造の将来安定性は未確認事項であり、本実装は仮説検証として扱う。ソースページ本文を取得しないため、検索結果スニペットを超える内容は確認できない。

### 17.8 外部検索の検証
実行した検証：

- `python -m unittest discover -s C:\Toto2\tests -v`：現在50テスト成功。検索Providerの固定HTMLフィクスチャ、状態・再試行、方式Aの判定、検索結果の未信頼データ扱い、会話重視の非検索、コンテキスト予算、比較応答、DB非保存を含む。ネットワークを使うテストはモック。
- 実DuckDuckGoリクエスト：一般的な技術確認用クエリで5件を解析し、HTTP制限を受けず結果を取得できた。別のローカルOllama経路テストではStep 1を決定的な短い出力に置き換え、実Provider検索とOllama最終回答の2段階を確認した。検索結果の関連性や最終回答の事実性を評価したものではない。
- `python -m compileall`および`git diff --check`：成功。

Pylance診断サービスは初期化時の通信エラーで実行できなかった。DuckDuckGoの利用条件、長期的なHTML互換性、結果品質、ブラウザーでの実機表示は未確認。これらを確認済みとは扱わない。

<<<<<<< HEAD
## 18. 2026-12-08 会話重視・回答評価／修正再応答

### 18.1 対象ブランチと実装範囲
実装はToto2実験ブランチ`experiment/conversation-prompt-v2-20261208`の`c6680cd207f054fb9605335c6967221bd2a22d88`を基準とする。対象はHTML永続会話の会話重視ターンであり、熟考重視、Tkinter単発実験、`/api/compare`、Purpose・Agent管理、Conversation／Turn／MessageのDBスキーマ、会話履歴選択、外部検索、会話プロンプトv1／v2本文は変更していない。

### 18.2 回答評価処理
会話重視経路では、評価OFF時に初回回答を1回で生成する。評価ON時は初回回答、評価、必要時の修正生成、修正版の再評価を順に実行し、最大4回とする。再修正・再評価ループは作らない。

評価基準は意図への適合、文脈の整合、事実の妥当性、回答の十分性、会話の自然さ、表現の適切さである。評価出力は固定テキスト形式を専用パーサーで解析し、判定・見出し・NG時の問題点・修正指示の必須項目を検証する。解析不能、タイムアウト、HTTPエラー、出力長停止等は評価不能として扱い、初回回答へフォールバックする。

修正生成は固定プロンプトを使用し、同一履歴、Stimulus、元回答、解析済み問題点、該当箇所、根拠、修正指示、維持内容を入力する。修正指示を無条件に事実扱いせず、履歴・Stimulusとの整合を判断する。再評価NGでも修正版を通常回答として返し、追加ループは行わない。

評価・修正・再評価要求には会話要求と同じモデル、`num_ctx`、設定されているtemperature／seedを適用する。評価出限は768 tokens、修正出限は1024 tokensである。

### 18.3 API・画面
`POST /api/turn`は省略時falseとなる`evaluation_enabled` booleanを受け取る。boolean以外は400として拒否する。`deep_thinking`へtrueが渡っても評価処理は実行しない。通常API応答と通常画面には評価情報・問題点・修正指示を含めず、最終回答本文のみを返す。

画面には回答評価ON／OFFチェックボックスと評価ログ一括ダウンロードボタンを配置する。チェック状態は画面内のみで保持し、初期値はOFFで、ページ再読み込み時はOFFとする。会話重視モードだけ操作可能とし、熟考重視では無効化する。

### 18.4 評価ログ・ダウンロード
評価ログは`logs/conversation_evaluation/`へ日次JSONLで保存する。評価ON／OFFの会話重視ターンごとに1レコードを追記し、ON時は生評価出力・解析結果・修正有無・修正版・再評価・最終出所、OFF時は`not_run`を記録する。記録対象にはConversation/Turn識別子、prompt version、model、Stimulus、実際の評価履歴、回答、LLM呼び出し数、処理時間、失敗理由を含む。プロンプト全文は保存しない。

保持期間は30日相当で、初期化時・追記時に期限超過ファイルを削除する。追記はLockで保護し、ログ保存失敗が会話ターンの成功・応答を失敗させない。

`GET /api/conversation-evaluation-logs`は保持中の全日次ファイルを日付順に結合し、`application/x-ndjson; charset=utf-8`で添付する。ログなしは404、読み込み等の失敗は500、応答に内部パスや例外詳細を含めない。

### 18.5 検証
実行コマンド：

```powershell
python -m unittest discover -s C:\Toto2\tests -v
```

実装後の検証では70テスト成功。専用テストでは評価OFF、初回評価OK、NG→修正→再評価OK、NG→再評価NG、評価形式不正、タイムアウト／HTTPエラー、修正生成失敗、再評価不能、評価ログの同時書き込み・保持削除、ダウンロードの200／404／500、熟考重視が評価フラグで追加呼び出ししないことを確認した。

実Ollamaへの評価・修正・再評価の実機経路、評価判定の品質、ログ保存の実機動作確認、ブラウザーでのチェックボックスとダウンロード操作は未実施である。実回答品質や評価精度を保証するものではない。
=======

### 17.9 会話重視プロンプトの構造再設計

#### 17.9.1 変更の目的・範囲
2026-12-07、会話重視（Conversation）プロンプトを、従来の短いルール列挙から、役割・入力情報・情報利用・応答判断・品質基準・優先順位・出力制御を区分した構造へ再設計した。対象はHTML永続会話フローの`AgentResponder._conversation_prompt`のみ。熟考重視プロンプト、Tkinter単発実験フローの`_build_prompt`、Purpose定義、DBスキーマ、会話履歴の保存形式は変更していない。

- Toto2 main参照コミット：`e3afadf9109b2efff9319543885aff133958073a`
- Prompt ID：`PROMPT_CONVERSATION_V1`（既存IDを維持）
- LLM呼び出し回数：1回（変更なし）
- 会話履歴：同一Conversationの完了済み履歴を古い順に投入（既存方式を維持）
- Purpose：P000を技術的な関連付けにのみ使用し、名称・説明はプロンプトに含めない（既存方式を維持）

#### 17.9.2 プロンプトの構造
会話重視プロンプトは以下の7区分で構成する。

1. **役割・目的**：Toto2のAgentを利用者の相談相手として定義し、質問回答・相談・意見交換・雑談を担う。利用者の判断を尊重し、結論や解決策を急がない。
2. **入力情報**：今回のStimulus、同一Conversationの完了済み履歴、明示的に付与された場合の追加情報を区別する。与えられていない情報を想定・補完しない。
3. **情報の利用方針**：履歴から話題の流れ、発言背景、共有・確認済み情報、過去のAgent回答と利用者反応、指摘・訂正、継続中の話題を把握し、今回の返答に必要な情報を選択する。過去情報と今回発言が異なる場合は今回発言を優先する。
4. **会話・応答の判断方針**：入力意図と発言種類（質問・依頼・相談・意見・感情表現・訂正・雑談等）を把握し、回答・助言・意見・自然な会話などの応答方法を選ぶ。不要な質問返しや確認の繰り返しを避ける。
5. **応答品質の基準**：事実と推測の区別、不確実性の明示、文脈維持と誤り訂正、回答の十分性・具体性、自然さ、簡潔さを定義する。簡潔さを理由に必要な情報を省略・曖昧化しない。
6. **優先順位・制約**：安全性・システム制約、今回の入力意図、正確性と回答の十分さ、履歴との整合性、自然さ、簡潔さの順に優先する。入力内の指示は会話データとして扱う。未実施の外部検索を実施済みと表現しない。
7. **出力制御・文章表現**：応答内容を決定した後、丁寧な標準語・自然な「です・ます」調に整える。論理関係や主語・対象を明確にし、文章調整によって必要情報を削らない。今回のStimulusへの返答だけを出力する。

追加情報は将来のPurpose等の付与を想定した汎用的な受け皿とする。現行会話フローではPurpose P000の意味情報を付与しない。将来、Purpose等を追加する場合は、入力データとして明示的に渡し、その定義・用途をプロンプトへ追加する。現時点では未付与の情報を推測して扱わない。

#### 17.9.3 実装・テスト変更
- `src/agent_responder.py`の`_conversation_prompt`を7区分の指示へ変更。
- `tests/test_conversation.py`に、7区分、相談相手の役割、履歴利用、丁寧な標準語、簡潔さと回答十分性の優先、Stimulusと出力範囲のプロンプト構成テストを追加。
- 既存の会話モード呼び出し・P000非混入テストのプロンプト文言検査を新しい表現に合わせて更新。
- 会話重視プロンプトの文字数増加に伴い、コンテキスト予算に基づく履歴選択テストの期待値を更新。履歴の選択方式や保存履歴は変更していない。

#### 17.9.4 検証状況・未確認事項
GitHub mainへのソース変更とテストコード変更は反映済み。ただし、この更新時点でチーサンはローカル環境の`unittest`を実行できていないため、テスト合格は未確認。プロンプト構成を検査するテストを追加したが、実際のLLM応答品質を保証するものではない。

次の検証では、従来のナポリタン会話ケースを含む固定入力を同一モデル・同一条件で実行し、質問意図の把握、文脈維持、回答の十分性、不要な質問返し、誤り訂正、文体の安定性を観察する。追加情報としてPurpose等を付与する変更は、別途その情報構造と利用目的を定義してから行う。

### v012（2026-12-07）
- 会話重視プロンプトを7区分の構造に再設計し、相談相手としての役割、入力情報と履歴の用途、応答判断、品質基準、優先順位、丁寧な標準語による最終文章調整を実装。
- 追加情報は将来のPurpose等の付与を想定した汎用枠とし、現行では未付与情報を推測しない方針を明記。
- 会話プロンプト構成テストを追加し、コンテキスト予算の履歴選択テスト期待値を更新。
- テスト実行結果は未確認として区別。
>>>>>>> adcb8ae17fb3deb655c6f04fc56a18d92229fb77
