# Stenographer 🎤
> オンライン会議用AI速記者 - リアルタイム文字起こし & 議事録自動生成ツール

## 概要
Teams、Meet、Zoomでの会議音声をリアルタイムで高精度テキスト化。OpenAI Whisper + ChatGPTによる自動整形で、読みやすい議事録を即座に生成します。

## 主要機能
- **リアルタイム文字起こし**: 5-10秒遅延での高精度変換
- **AI整形**: 句読点・敬体・段落化で読みやすく
- **3つの出力**: Teams Webhook / CLI / Notion保存
- **60分連続稼働**: 安定した長時間会議対応

## 対応会議ツール
- Microsoft Teams
- Google Meet
- Zoom（将来対応予定）

## 技術仕様
- OpenAI Whisper Realtime API
- ChatGPT整形
- Node.js + TypeScript
- WER（Word Error Rate）10-15%目標

## 開発状況
🚧 開発中 - PoC完成予定: 2025年8月下旬

---

**開発者**: 森谷亮太 (RYOTA MORIYA)  
**技術サポート**: Claude (Anthropic)