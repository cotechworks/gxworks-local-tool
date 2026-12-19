# GXWorks Local Tool

GX Works2 の保存済み `.gxw` から、指定したラダーとデバイスコメントを Codex に返す MCP サーバーです。GXWorks Agent のローカルチェックアウトにあるデコーダーを利用します。開発時の参照コミットは `83de2c39f37dec89b69022cdcc3f23503862f7c1` です。既存デコーダーのライセンスは参照元の `LICENSE` と `LICENSE-SCOPE.md` を参照してください。

## 環境構築

Python 3.13 と既存の GXWorks Agent チェックアウトが必要です。この PC では次の場所に専用環境を用意します。依存パッケージの初回取得にはネット接続が必要です。

```powershell
$venv = Join-Path $env:LOCALAPPDATA 'gxworks-local-tool\venv'
python -m venv $venv
& (Join-Path $venv 'Scripts\python.exe') -m pip install -r .\requirements.txt
```

## Codex で使う

この作業フォルダを Codex の信頼済みプロジェクトとして開きます。同梱の `.codex/config.toml` はこの PC のパスを使います。別の PC では Python・スクリプト・GXWorks Agent・読み取り対象ルートのパスを更新してください。設定を読み込んだ新しいセッションで MCP ツールが表示されることを確認してください。

設定の `--root` は読み取り専用の入力ルートで、バックアップフォルダ `C:\Users\cotec\Desktop\新しいフォルダー` です。各ツールの `relative_path` には、たとえば `検証用/試験.gxw` のように、そのルートからの相対パスを渡します。対象を絞る場合は `--root` を案件コピー用の下位フォルダに変更できます。PLC プロジェクトの設定では、編集済みコピー専用の `--output-root` も指定しています。このツールの開発フォルダにある設定は読み取り専用です。

1. `inspect_project` で CPU 名、プログラムの `source_name`、読取対応状況、コメント表の件数を取得します。
2. `read_ladder` で選んだ `source_name` の命令・オペランドを取得します。既定は50レコードです。続きは `next_offset` を指定します。行コメント等が必要な場合は `include_comments=true` を指定します。
3. `read_device_comments` で `addresses` に指定したアドレスの保存済みコメントを取得します。重複する表でコメントが競合するアドレスは `ambiguous` に返します。

## 既存ラダー命令を一件置換する

1. `read_ladder` から、対象の `source_name` と `record_index`、現在の `op` と `args` を取得します。
2. `preview_instruction_replacement` に対象と編集前後の命令を渡します。ファイルへの出力はこの段階では発生しません。差分と `preview_id` を確認します。
3. 差分確認後に同じ MCP セッションで `save_instruction_replacement` を呼び、`preview_id` と元ファイルと異なる `output_name` を指定します。出力先は `%LOCALAPPDATA%/gxworks-local-tool/exports` です。既存ファイルへの上書きやプレビュー後に入力が変わった場合は保存を拒否します。プレビューは各 MCP セッションで最新の1件が有効です。
4. `read_ladder` に出力名を `relative_path` として渡し、`from_output=true` を指定して保存結果を確認します。`inspect_project` と `read_device_comments` でも同じ指定が使えます。

完全に解析できた通常ラダーで、一つの既存命令を一つの命令に置換できます。プレビュー時に読み戻しを行い、対象以外のラダーレコードと公開プロジェクトオブジェクトに差分がないことを検証します。出力ファイルのコンパイル状態は更新前の状態から失効しているため、GX Works2 で再コンパイルして確認してください。

## 読み取り範囲

- GXWorks Agent が解釈できる GX Works2 の通常ラダーが対象です。FBD/LD、ST、SFC の本体出力には対応していません。未解釈レコードは `opaque`、部分解析は `partial` として返します。解釈結果は GX Works によるコンパイルや実機動作の確認を兼ねません。
- 指定範囲内の通常ファイルを最大 32 MiB まで読みます。リンク、ジャンクション、再解析ポイント付きファイルは拒否します。OneDrive 上で拒否されるファイルは、許可ルートを同期対象外のローカルフォルダに変更し、承認されたコピーを配置して利用してください。
- MCP の通信は同一 PC 内の標準入出力です。サーバーにネットワーク待受、モデル API 呼び出し、PLC 接続の機能はありません。
- Codex がツールの応答をモデルの文脈に入れると、使用中のモデルサービスへ応答内容が送られ得ます。完全オフラインが要件の場合は、推論までローカルで行うクライアントが必要です。作業先の OneDrive 同期は MCP 通信とは独立しています。
