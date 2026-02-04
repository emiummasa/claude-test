# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

「AIサポート Pro」のランディングページ。ビルドツールやフレームワークを使わない静的サイト（HTML/CSS/JS）。

## 開発方法

ブラウザで `index.html` を直接開くだけで動作する。ビルドステップ、パッケージマネージャー、テストフレームワークは不使用。

## アーキテクチャ

- `index.html` — ページ構造（ヘッダー、ヒーロー、課題提起、機能紹介、実績、料金、FAQ、お問い合わせフォーム、フッター）
- `style.css` — CSS変数（`--primary`, `--bg`等）によるテーマ管理、レスポンシブ対応（1024px/768pxブレークポイント）
- `script.js` — スクロール連動ヘッダー、ハンバーガーメニュー、スムーススクロール、IntersectionObserverによるフェードインアニメーション・カウンターアニメーション、FAQアコーディオン、フォームバリデーション
- フォント: Google Fonts「Noto Sans JP」を外部読み込み
