# MIDIデバイス動作確認

Web MIDI API を使って、ブラウザ（Chrome想定）から MIDI デバイスの動作を確認する単一HTMLのWebアプリです。

- 入力/出力デバイス一覧と接続状態の表示
- Note On/Off、Control Change、Pitch Bend、Program Change、Aftertouch のリアルタイム表示
- 鍵盤表示、ベロシティ/ピッチベンド/モジュレーション/サステインのインジケータ
- 受信ログ（コピー/クリア/一時停止）
- WebAudio による簡易発音トグル（初期OFF）
- KORG microKEY 向け確認チェックリスト
- 許可ポップアップが出ない場合の診断パネル（iframe / Permissions-Policy / 権限state）

注意: Web MIDI はセキュアコンテキスト（HTTPS または localhost）でのみ動作します。また、iframe に埋め込む場合は親ページ側で `allow="midi"` が必要です。

公開ページ: https://kobashi.github.io/midi-device-check/
