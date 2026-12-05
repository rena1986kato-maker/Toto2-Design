# Toto2 Phase 1 実装準拠設計書

- 作成日：2026-12-05
- 対象：Toto2 Phase 1
- 文書種別：実装準拠の技術設計・現状記録
- 実装リポジトリ：[`rena1986kato-maker/Toto2`](https://github.com/rena1986kato-maker/Toto2)
- 実装参照コミット：`71fa1553609c0fff29005cff21967460670be7e1`（2026-12-05）
- 設計参照：Notion「トト2｜00_設計基本方針」「Phase 1｜システム構成・モジュール設計」「Phase 1｜DB定義・データフロー」および各ブロック別詳細設計

> 本書は、上記コミット時点のソースコードを読み取り、実装されている内容を記録したもの。Notionの設計資料に記載された案・仮説・未決事項を、実装済み仕様と混同しない。ソースにない挙動は推測で補完しない。

## 1. 目的・適用範囲

本書は、Toto2 Phase 1の実装構造、モジュール責務、処理フロー、データ構造、実行環境およびテスト構成を、実装コードに基づいて把握するための資料である。

対象は参照コミットに含まれるPythonアプリケーションと関連データ・テスト。Phase 2・Phase 3の将来機能や、動的エージェント間相互作用などの最終構想は本書の実装対象外とする。

## 2. 情報源と記述ルール

### 2.1 情報源の優先順位

設計判断では、Notion「00_設計基本方針」に従い、最新版の確定済み設計資料、設計判断ログ、フェーズ状況、会話履歴、AIメモリの順に扱う。資料間の差異をAIが独断で統合・修正しない。

本書の「実装状況」はGitHubソースコードを根拠とする。「設計上の位置づけ」はNotionのPhase 1設計資料を参照する。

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

### Notion（設計）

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