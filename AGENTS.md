# CSL 0401 Binary Disassembly Notes

<!-- BEGIN:tsunagi-m — tsunagi-m の scripts/check.mjs --write が書く。手で直さない -->
## TSUNAGI///M

このリポジトリは **CSL 0401 Binary Disassembly Notes**。TSUNAGI///M の研究（MAPPING）のリポジトリ。MSS54HP「0401」の逆アセンブルと命名台帳。TUNER の CALIBRATION の名前の出所

- TSUNAGI///M は、ツール（七つのカテゴリのアプリ）、M の土台、土台の上の Mainstay、M の接点でできている（運営者、2026-11-12。七つ目の MANA は 2026-12-21 に足した）。**土台**は、本人・利用権・委任とエンジンの口を、全部の Mainstay に同じ口で出す。本番は `tsunagi-m.pages.dev` で本人・利用権・委任を持ち、m3 は 2026-11-28 からそのクライアント（住所 `m.tsunagi.app` はまだ向けていない）。**Mainstay** は、M の道具を自分の事業で回す会社（今は **m3** と **GREN BLUE**）。m3 に特別な入口は無い。**接点**は二つ：**Matrix** は LLM とツール、**Manifold** は車とオーナーをつなぐ。
- カテゴリごとに PUBLIC 群と ACW 群（AGENTS Co-WORKS）があり、どちらも誰でもサインインせずに使える（運営者、2026-12-02）。見える所では「ACW 版」と呼び、識別子（`preview`、`owner_preview`、`/mcp/works`）は変えない。AI を使える機能（Matrix コネクタ、SYNC、記録の送信）は、MESH で MOROMI を仕込んでサインインした人のもの（利用権 `owner_preview`）。Matrix の public はログイン不要のロジックだけで、Matrix コネクタはその人が開いている ACW 版をその人の AI と動かす。
- 書き込み・フラッシュと、新しい機器の接続の許可は、アプリの画面で人が行う。LLM のツールにしない。画面で一度許可したケーブルのつなぎ直しと切断、ACW 版どうしの切り替えは、オーナーが声で頼めばよい（運営者、2026-10-28）。
- 開発の規範は tsunagi-m リポジトリの Skill で、正本はそこだけ。最初に `tsunagi-m` を読み、その索引から場面の Skill を選ぶ。Claude ではプラグイン `tsunagi-m`、ほかのクライアントでは `../tsunagi-m/skills/<名前>/SKILL.md`（手元に無ければ GitHub の `mushitaro/tsunagi-m`、private）を読む。このリポジトリに Skill の写しを置かない。
- 仕事を終える前に、`tsunagi-m-project` の「終わった、と言える条件」を通す（コード、コメント、README、この AGENTS.md、docs、Skill、法務文書、カタログ、検査、リリース）。
- ずれの検査：`node ../tsunagi-m/scripts/check.mjs csl-0401-notes`
<!-- END:tsunagi-m -->

## このリポジトリ

MSS54HP の CSL プログラム「0401」の逆アセンブルの記録。Ghidra のプロジェクト（`MSS54_Disassembly_2025_09_16.gar`）、XDF（`XDF/`）、Funktionsrahmen（`MSS54 Funktionsrahmen/`）を突き合わせた関連グラフ `app/public/data/graph.json` を作り、ビューア（`app/`）で辿れるようにする。TUNER の CALIBRATION の名前は、このグラフから取られる。

| 場所 | 中身 |
|---|---|
| `tools/export/` | Ghidra からの書き出し（`export_relations.py`、`restore_gar.py`） |
| `tools/pipeline/` | グラフを作る段（`tools/run_pipeline.sh` が順に回す） |
| `tools/tests/` | 解析器の試験 |
| `docs/` | 調査の文書。`docs/PARAMETER_TREE.md` が結合の仕方と網羅率、`docs/LOAD_PATH.md` が負荷検出とベースマップ |
| `.claude/skills/mss54-param-research` | このリポジトリだけの Skill。パラメータの調べ方と `q.py`・`verify_doc.py` |

## コマンド

| やること | コマンド |
|---|---|
| 検査（CI の `.github/workflows/tests.yml` と同じ） | `pip install -r tools/requirements.txt`、`PYTHONPATH=tools/pipeline python tools/pipeline/parse_xdf.py`、`PYTHONPATH=tools/pipeline python tools/pipeline/parse_fr.py`、`python -m pytest tools/tests -q` |
| ビューア | `cd app && npm ci && npm run dev`（`master` への push で GitHub Pages に出る。`.github/workflows/pages.yml`） |
| グラフを作り直す | `tools/run_pipeline.sh`（Ghidra が要るのは 2 段目だけ。`docs/PARAMETER_TREE.md`） |
| パラメータを引く | `python3 .claude/skills/mss54-param-research/scripts/q.py <command>` |

## このリポジトリの決まり

- **番地は bank と一緒に言う。** master（XDF `0x8000–0xFFFF`）はファイルオフセット = 番地、slave（`0x0000–0x7FFF`）は `0x88000` + 番地。`0x88000 + (addr mod 0x8000)` は Ghidra の照合に使う形で、ファイルの位置ではない（`docs/PARAMETER_TREE.md`、Skill `mss54-param-research`）。
- **バイナリと Funktionsrahmen が食い違ったら、バイナリが正しい。** Funktionsrahmen はドイツ語の原本が正で、英語は機械翻訳。
- **主張には根拠の等級を付ける**（`code-confirmed` / `xref-only` / `funktionsrahmen-only` / `inference`）。`xref-only` の仕組みを確かなものとして書かない。文書を見せる前に `verify_doc.py` を通す。
- **値は `Full 211323000401PD31_TERRA.bin` から読んだもの。** 番地・スケール・ロジックは 0401 で共通だが、数は車ごとに違う。どのイメージの値かを書く。
- 記号に名前を付けるときは `decomp-naming`、チューニングの途中で出会った記号を観察ランで調べるときは `tsunagi-m-research`。
- **英訳の Funktionsrahmen の二つの PDF はファイル名にコロンを含み、Windows では取り出せない。** グラフの作り直しは Linux の clone で行う。Windows の作業コピーでは `git -c core.protectNTFS=false` と skip-worktree で扱う。
