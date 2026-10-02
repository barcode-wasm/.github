# Barcode.wasm - WebAssembly バーコードライブラリ 🔲

[![npm version](https://img.shields.io/npm/v/@pao-at-office/barcode-wasm.svg)](https://www.npmjs.com/package/@pao-at-office/barcode-wasm)
[![npm downloads](https://img.shields.io/npm/dt/@pao-at-office/barcode-wasm.svg)](https://www.npmjs.com/package/@pao-at-office/barcode-wasm)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**ブラウザだけで18種類のバーコードを生成できる WebAssembly ライブラリ**

[🏠 公式サイト](https://www.pao.ac/barcode.wasm/) | [📦 npm](https://www.npmjs.com/package/@pao-at-office/barcode-wasm)

---

## 🚀 クイックスタート

| プラットフォーム | リポジトリ | ZIP ダウンロード | 説明 |
|-----------------|-----------|-----------------|------|
| **HTML + JavaScript** | [📂 html](https://github.com/barcode-wasm/html) | [⬇ ZIP](https://codeload.github.com/barcode-wasm/html/zip/refs/heads/main) | HTMLファイル1つで動作 |
| **TypeScript + Vite** | [📂 typescript](https://github.com/barcode-wasm/typescript) | [⬇ ZIP](https://codeload.github.com/barcode-wasm/typescript/zip/refs/heads/main) | モダンな開発環境向け |
| **Go** | [📂 go](https://github.com/barcode-wasm/go) | `go get github.com/barcode-wasm/go@v1.2.0` | Go から使うライブラリ（Node.js が必要） |
| **Swift** | [📂 swift](https://github.com/barcode-wasm/swift) | Swift Package Manager（1.2.0） | macOS・Linux の Swift から使うライブラリ（Node.js が必要） |

---

## 📦 npm パッケージ

```bash
npm install @pao-at-office/barcode-wasm
```

---

## 🎯 使い方（3ステップ）

### HTML版

1️⃣ **ダウンロード**: 上記表から ZIP をダウンロード  
2️⃣ **ローカルサーバー起動**: `python -m http.server 8080` または VS Code Live Server  
3️⃣ **ブラウザで開く**: `http://localhost:8080/Easy-8-Steps.html`

### TypeScript版

```bash
cd Easy-8-Steps
npm install
npm run dev
```

---

## 📂 サンプル構成

各リポジトリには以下のサンプルが含まれています：

| フォルダ | 内容 | 難易度 |
|---------|------|--------|
| **Easy-8-Steps** | 使い方を理解する（動くドキュメント） | ⭐ |
| **All-in-One** | 全18種類のバーコードを体験 | ⭐⭐ |

---

## 🔲 対応バーコード（18種類）

### 1次元バーコード（15種類）

Code39, Code93, Code128, GS1-128, NW-7,  
Matrix 2of5, NEC 2of5, JAN-8, JAN-13, UPC-A, UPC-E,  
GS1 DataBar (標準/限定/拡張), 郵便カスタマバーコード

### 2次元バーコード（3種類）

QRコード, DataMatrix, PDF417

---

## 🔧 主な機能

✅ **ブラウザ完結**: サーバー通信不要、ブラウザだけで動作  
✅ **2種類の出力形式**: PNG（Base64）/ SVG  
✅ **高速描画**: C++からコンパイルされたWASMでネイティブ級の速度  
✅ **カスタマイズ**: 色・サイズ・回転・テキスト表示  
✅ **PDF出力**: jsPDF連携でPDF生成も可能

---

## 📚 ドキュメント

- [公式マニュアル](https://www.pao.ac/barcode.wasm/)
- [APIリファレンス](https://github.com/barcode-wasm/html/blob/main/barcode.wasm.md)

---

**© 2025 有限会社パオ・アット・オフィス**  
https://www.pao.ac/barcode.wasm/
