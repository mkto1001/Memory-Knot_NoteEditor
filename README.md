# Memory-Knot Note Editor

Memory Knot（Unity/C# 音ゲー）用の譜面エディタ。単一HTMLファイルで動作します。

## 開く

GitHub Pages: https://mkto1001.github.io/Memory-Knot_NoteEditor/

`index.html`（＝ `notes_editor.html` と同一内容）をダウンロードしてローカルで開いても使えます。

## プレイヤー

同じサイト内の `player.html` が譜面プレイヤー（簡易音ゲー）です。
エディタの「🎮 プレイヤーで確認」ボタンを押すと、編集中の譜面がそのままプレイヤーに渡ります（同一オリジンの localStorage 経由）。音源はプレイヤー側で選んでください。プレイヤーからも「✎ エディタで開く」で戻れます。

## 機能

- 譜面JSONの読み込み／保存（Memory Knot の ChartData 形式）
- wav / mp3 を読み込んで再生しながら譜面付け、クラップ音（内蔵サンプル）対応
- ロングノーツ、block4 ワイドノーツ、可変レーン数・可変ノーツ種
- 途中BPM変更（`bpm_change`）、ノーツ固有速度（`speed`）、ソフラン（`speed_change`）
- 拍子設定（7/8 など可変小節線、`time_signature` として保存）
- ダークモード、Undo/Redo、ショートカット一式
