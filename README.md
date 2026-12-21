# GXWorks Local Tool

GX Works2 の保存済みプロジェクト（`.gxw`）を Codex から読み取り、通常ラダーやコメントを編集するローカル MCP サーバーです。編集は **差分プレビュー → 別名保存 → 読み戻し** の順で行い、入力ファイルを上書きしません。

## 環境構築

Windows と Python 3.13 が必要です。リポジトリのルートで以下を実行します。依存パッケージの初回取得にはネット接続が必要です。

```powershell
$venv = Join-Path $env:LOCALAPPDATA 'gxworks-local-tool\venv'
py -3.13 -m venv $venv
& (Join-Path $venv 'Scripts\python.exe') -m pip install -r .\requirements.txt
```

GXW の読み書きに必要な GXWorks Agent のコードとデータは同梱しています。別途インストールや外部チェックアウトの指定は不要です。 [取り込み元・ファイル一覧・ライセンス](vendor/gxworks-agent/UPSTREAM.md)

## 起動と Codex の設定

対象の Codex プロジェクトの `.codex/config.toml` に次の設定を入れます。既存の同梱設定を使う場合も、Python、`server.py`、入力フォルダのパスを使用環境に合わせてください。

```toml
[mcp_servers.gxworks_local]
command = 'C:/Users/YOUR_NAME/AppData/Local/gxworks-local-tool/venv/Scripts/python.exe'
args = ['-I', '-B', 'C:/Tools/gxworks-local-tool/server.py', '--root', 'C:/PLC/Backups']
```

- `--root` は読み取りを許可するフォルダです。各ツールには `samples/test.gxw` のように、このフォルダからの `relative_path` を渡します。
- 編集ツールも使う場合は、`args` の末尾に `'--save-beside-input'` を追加します。同梱設定では読み取りだけが有効です。
- `--output-root` は、別フォルダに保存済みのファイルを `from_output=true` で参照する場合の任意設定です。読み取りルートとは分離した既存ディレクトリを指定します。

設定したフォルダを Codex の信頼済みプロジェクトとして開き、新しいセッションを開始します。MCP サーバーは Codex が起動します。

## 読み取り

| ツール | 確認できる内容 |
| --- | --- |
| `inspect_project` | CPU 型式、プログラム・FB のソース名、読取可否、コメント表 |
| `read_ladder` | 指定した `source_name` のラダーレコード。既定50件で、続きは `next_offset` を指定。ステートメントを含める場合は `include_comments=true` |
| `list_ladder_blocks` | 指定したソースで解析できた回路ごとに、先頭命令の `record_index`、`step`、画面左側の番号 `gxworks2_display_step`、直前のステートメントを一覧表示 |
| `read_device_comments` | 指定した1～50アドレスの保存済みコメント。コメント表間で値が競合する場合は `ambiguous` に表示 |

先頭回路やステートメント付きの回路も `list_ladder_blocks` の対象です。`END` だけの行は含みません。`step` は GXW の命令解析値です。`gxworks2_display_step` は Q03UDV で一体型ステートメントの占有幅を反映した回路表示番号で、対象外の CPU や幅を確定できない位置では `null` を返します。

## 編集と別名保存

1. `inspect_project` や `read_ladder` で、ソース名、編集位置の `record_index`、現在の命令や本文を確認します。
2. 下表のプレビューツールで変更前後を確認します。プレビューはメモリ上で行い、入力にも出力先にも書き込みません。
3. 差分を承認したら、同じ MCP セッションで `save_instruction_edit` に `preview_id` と別名の `output_name` を渡します。有効なプレビューは最新の1件です。
4. 保存結果の `relative_path` を読み取りツールに渡して差分を確認します。編集結果を使用する前に、GX Works2 で開き直して変換／コンパイルを確認します。

出力は入力と同じフォルダです。ファイル名は拡張子を除いて30文字以内で、入力と同じ名前、既存ファイルへの上書き、プレビュー後に入力が変わった場合の保存は拒否します。

| 操作 | プレビューツール | 主な指定 |
| --- | --- | --- |
| 既存命令1件の置換 | `preview_instruction_replacement` | `record_index`、現在の `expected_op`・`expected_args`、変更後の `replacement_op`・`replacement_args` |
| 命令1件の追加 | `preview_instruction_insertion` | 挿入先の命令と、新しい `new_op`・`new_args`。指定命令の直前に追加。挿入先には `END` も指定可能 |
| `END` 直前への回路追加 | `preview_ladder_block_before_end` | `end_record_index`、直列 a 接点の `contacts`、`OUT` または `MOV` の `output_op`・`output_args` |
| 既存回路間への回路追加 | `preview_ladder_block_between` | `read_ladder` の `inter_block_insertion_indices` にある位置、後続回路の先頭命令、新しい接点と出力 |
| ステートメントの追加・編集・削除 | `preview_statement_change` | `operation` に `insert_before`、`replace`、`delete` のいずれかを指定。追加には回路先頭命令と `text`、編集には `expected_text` と `text`、削除には `expected_text` |
| 登録済みデバイスコメント1件の編集 | `preview_device_comment_replacement` | `address`、現在の `expected_comment`、変更後の `new_comment`。コメント表が複数ある場合は `comment_table` も指定 |

ステートメントとデバイスコメントの新しい本文は一行です。ステートメント表示は GX Works2 側で有効にできます。FB の構造を表すステートメントや隣接位置は編集対象外です。回路間の追加では、先頭の直前にコメント等の非命令レコードがある境界は候補から除きます。

## 対応範囲

- GX Works2 の通常ラダーと保存済みデバイスコメントが対象です。通常ラダーの編集には解析状態 `complete` が必要です。FBD/LD、ST、SFC の本体出力や、プログラム単位の新規追加・改名・削除には未対応です。 [開発状況](doc/tasks.md)
- 入力は許可フォルダ内の32 MiB以下の通常ファイルです。リンク、ジャンクション、再解析ポイントを経由するファイルは拒否します。
- MCP サーバーは Codex と同一 PC 上の標準入出力で通信します。サーバーにはネットワーク待ち受け、モデル API の呼び出し、PLC への接続機能はありません。ツールの応答を Codex がクラウドモデルの文脈に含める場合は、応答内容がモデルサービスに送られ得ます。OneDrive などのファイル同期は OS 側の設定に従います。
