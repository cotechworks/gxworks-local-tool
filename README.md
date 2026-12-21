# GXWorks Local Tool

GX Works2 の保存済み `.gxw` から、指定したラダーとデバイスコメントを Codex に返す MCP サーバーです。GXW デコーダーと編集処理は `vendor/gxworks-agent` に同梱されています。取り込み元、ファイル一覧、ライセンスは [同梱情報](vendor/gxworks-agent/UPSTREAM.md) を参照してください。

## 環境構築

Python 3.13 が必要です。GXWorks Agent の別途インストールやチェックアウトは不要です。この PC では次の場所に専用環境を用意します。依存パッケージの初回取得にはネット接続が必要です。

```powershell
$venv = Join-Path $env:LOCALAPPDATA 'gxworks-local-tool\venv'
python -m venv $venv
& (Join-Path $venv 'Scripts\python.exe') -m pip install -r .\requirements.txt
```

## Codex で使う

この作業フォルダを Codex の信頼済みプロジェクトとして開きます。同梱の `.codex/config.toml` はこの PC のパスを使います。別の PC では Python・スクリプト・読み取り対象ルートのパスを更新してください。設定を読み込んだ新しいセッションで MCP ツールが表示されることを確認してください。

設定の `--root` は入力ルートで、バックアップフォルダ `C:\Users\cotec\Desktop\新しいフォルダー` です。各ツールの `relative_path` には、たとえば `検証用/試験.gxw` のように、そのルートからの相対パスを渡します。対象を絞る場合は `--root` を案件コピー用の下位フォルダに変更できます。PLC プロジェクトでは `--save-beside-input` を指定し、入力と同じフォルダに別名保存できます。`--output-root` は以前の別フォルダ出力を参照するための設定です。このツールの開発フォルダにある設定は読み取り専用です。

1. `inspect_project` で CPU 名、プログラムの `source_name`、読取対応状況、コメント表の件数を取得します。
2. `read_ladder` で選んだ `source_name` の命令・オペランドを取得します。既定は50レコードです。続きは `next_offset` を指定します。行コメント等が必要な場合は `include_comments=true` を指定します。
3. `read_device_comments` で `addresses` に指定したアドレスの保存済みコメントを取得します。重複する表でコメントが競合するアドレスは `ambiguous` に返します。

## ラダー命令を一件置換・追加する

1. `read_ladder` から、対象の `source_name` と `record_index`、現在の `op` と `args` を取得します。
2. `preview_instruction_replacement` に対象と編集前後の命令を渡します。追加する場合は `preview_instruction_insertion` に挿入先の命令と、追加する `new_op`、`new_args` を渡します。指定命令の直前に挿入され、`END` も挿入位置として指定できます。ファイルへの出力はこの段階では発生しません。差分と `preview_id` を確認します。
3. 差分確認後に同じ MCP セッションで `save_instruction_edit` を呼び、`preview_id` と元ファイルと異なる `output_name` を指定します。入力ファイルと同じディレクトリに保存します。出力ファイル名は拡張子を除いて30文字以内です。既存ファイルへの上書きやプレビュー後に入力が変わった場合は保存を拒否します。プレビューは各 MCP セッションで最新の1件が有効です。
4. `read_ladder` に保存結果の `relative_path` を渡して確認します。`from_output=true` は以前の別フォルダ出力を参照するときに使います。

完全に解析できた通常ラダーで、一つの既存命令を置換するか、一つの命令を追加できます。プレビュー時に読み戻しを行い、対象以外のラダーレコードと公開プロジェクトオブジェクトに差分がないことを検証します。出力ファイルのコンパイル状態は更新前の状態から失効しているため、GX Works2 で再コンパイルして確認してください。

## END 直前に回路ブロックを追加する

`read_ladder` で取得した `END` の `record_index` を、`preview_ladder_block_before_end` の `end_record_index` に指定します。`contacts` に直列の a 接点、`output_op` に `OUT` または `MOV`、`output_args` に出力命令のオペランドを渡します。先頭の接点は `LD`、後続は `AND` になります。プレビュー確認後は `save_instruction_edit` で別名保存し、返された相対パスで読み戻します。

## 既存回路の間に回路ブロックを追加する

`read_ladder` がページごとに返す `inter_block_insertion_indices` から、後ろ側の回路の先頭を選びます。`preview_ladder_block_between` にその `record_index` と命令の `expected_op`・`expected_args`、新しい `contacts`・`output_op`・`output_args` を渡します。接点・出力の指定と保存方法は END 直前への追加と同じです。回路先頭の直前にコメントなどの非命令レコードがある境界は挿入候補から除きます。

## ステートメントを追加・編集・削除する

`read_ladder` の `include_comments=true` で対象レコードを確認し、`preview_statement_change` で一件ずつプレビューします。

| 操作 | 指定する内容 |
| --- | --- |
| `insert_before` | 回路先頭命令の `record_index`、`expected_op`、`expected_args` と新しい `text` |
| `replace` | ステートメントの `record_index`、現在の `expected_text` と新しい `text` |
| `delete` | ステートメントの `record_index` と現在の `expected_text` |

本文は一行です。FB 構造を表すレコードと隣接する位置は対象外です。差分確認後は `save_instruction_edit` で別名保存し、`include_comments=true` で読み戻します。

## デバイスコメントを編集する

`read_device_comments` で現在の本文を確認し、`preview_device_comment_replacement` に `address`、`expected_comment`、`new_comment` を渡します。コメント表が複数ある場合は `inspect_project` が返す表の `source_name` を `comment_table` に指定してください。対象は登録済みのコメント一件で、新しい本文は一行です。差分確認後に `save_instruction_edit` で別名保存し、出力の相対パスを `read_device_comments` に指定して確認します。

## 読み取り範囲

- GXWorks Agent が解釈できる GX Works2 の通常ラダーが対象です。FBD/LD、ST、SFC の本体出力には対応していません。未解釈レコードは `opaque`、部分解析は `partial` として返します。解釈結果は GX Works によるコンパイルや実機動作の確認を兼ねません。
- 指定範囲内の通常ファイルを最大 32 MiB まで読みます。リンク、ジャンクション、再解析ポイント付きファイルは拒否します。OneDrive 上で拒否されるファイルは、許可ルートを同期対象外のローカルフォルダに変更し、承認されたコピーを配置して利用してください。
- MCP の通信は同一 PC 内の標準入出力です。サーバーにネットワーク待受、モデル API 呼び出し、PLC 接続の機能はありません。
- Codex がツールの応答をモデルの文脈に入れると、使用中のモデルサービスへ応答内容が送られ得ます。完全オフラインが要件の場合は、推論までローカルで行うクライアントが必要です。作業先の OneDrive 同期は MCP 通信とは独立しています。
