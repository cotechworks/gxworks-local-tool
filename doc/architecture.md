# アーキテクチャ

更新日 2026-12-21

## 全体構成

Codex が `server.py` を MCP サーバーとして起動し、標準入出力で通信する。サーバーは、サーバーの位置を基準とした `vendor/gxworks-agent/src` からデコーダーと編集処理を読み込む。

## モジュールの役割

| ファイル | 役割 |
| --- | --- |
| `server.py` | 起動引数、ファイルへのアクセス範囲、MCP ツール、置換・追加プレビューと別名保存を管理する。 |
| `.codex/config.toml` | 開発リポジトリ向けに MCP 起動方法を指定する。現行設定は読み取り専用。 |
| `requirements.txt` | Python パッケージのバージョンを固定する。 |
| `README.md` | 環境構築、Codex からの利用手順、対応範囲を記載する。 |

## データ・保存形式

- 入力と編集済み出力はバイナリの `.gxw`。ツール応答は CPU・ソース情報、ラダーレコード、コメント、変更差分等の構造化データ。
- プレビューID、元データと出力データの SHA-256、出力バイト列をサーバープロセスのメモリに保持する。有効なプレビューは最新の一件。

## 主要な処理

1. `main` は `--root` と同梱ランタイムの存在を検証する。編集の出力は `--save-beside-input` で有効にする。`--output-root` は以前の別フォルダ出力の参照に使う。
2. `open_project` が許可ルートからの相対パスを検査し、読んだバイト列を `gxw.offline_project.read_offline_project` に渡す。読み取りツールは `from_output=true` で出力側を参照できる。
3. `preview_instruction_replacement` と `preview_instruction_insertion` が編集前の命令とオペランドの一致を確認し、`edit_ladder_project` を呼び出す。結果をメモリ上で読み直し、ラダーレコードの差分が指定の一件であり、ほかの公開プロジェクトストリームとマッピングが変化していないことを確認する。
4. `preview_ladder_block_before_end` は指定された END を照合し、LD・必要な AND・出力命令を一括挿入する。追加した命令列を除いたレコード列が編集前と一致することを確認する。
5. `read_ladder` が既存パーサーの回路分割から挿入候補を返す。`preview_ladder_block_between` は候補位置と既存命令を照合し、追加後も既存回路の境界が維持され、新しい回路が独立することを検証する。
6. `preview_statement_change` は挿入先の命令または現在の本文を照合し、上流のテキストレコード編集を使う。読み戻しで対象以外のレコードを照合する。
7. `preview_device_comment_replacement` は既存 QCD 表と本文を照合し、コメント表の差分が指定のアドレス一件に限定されることを確認する。
8. `save_instruction_edit` は元データを再読込してハッシュを照合する。一時ファイルへの書込みとハッシュ照合を経て、Windows のファイル名変更で入力と同じディレクトリに別名の出力を公開する。従来の `save_instruction_replacement` も利用できる。既存出力名への上書きは拒否する。

## 外部依存

- Windows と Python 3.13。パッケージは `mcp==1.26.0` と `jsonschema==4.26.0`。
- 同梱した GXWorks Agent の一部。参照コミット、ライセンスと取り込み一覧は `vendor/gxworks-agent/UPSTREAM.md` を参照。

## 制約

- 32 MiB 以下の通常ファイルを対象とする。相対パスの親ディレクトリ参照、パス上のリンク・ジャンクション・再解析ポイントを拒否する。
- 解析結果に `partial` や `opaque` が含まれる場合がある。編集できるのは解析状態が `complete` の通常ラダー。
- MCP サーバーの通信はローカルの標準入出力。ツール応答が Codex の利用するモデルに渡ることがある。
- 出力の `gxworks_compile` は `not_run`。GX Works2 での再オープンと再コンパイルは別途行う。
