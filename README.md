# Memory-Knot Note Editor

Memory Knot（Unity/C# 音ゲー）用の譜面エディタ。単一HTMLファイルで動作します。

## 開く

GitHub Pages: https://mkto1001.github.io/Memory-Knot_NoteEditor/

`index.html`（＝ `notes_editor.html` と同一内容）をダウンロードしてローカルで開いても使えます。

## 機能

- 譜面JSONの読み込み／保存（Memory Knot の ChartData 形式）
- wav / mp3 を読み込んで再生しながら譜面付け、クラップ音（内蔵サンプル）対応
- ロングノーツ、block4 ワイドノーツ、可変レーン数・可変ノーツ種
- 途中BPM変更（`bpm_change`）、ノーツ固有速度（`speed`）、ソフラン（`speed_change`）
- 拍子設定（7/8 など可変小節線、`time_signature` として保存）
- ダークモード、Undo/Redo、ショートカット一式
