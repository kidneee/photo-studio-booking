もちろん！とても素敵なページ構成なので、**参考サイトの雰囲気を活かしつつ、シンプルで洗練されたデザイン方針**をご提案します。コードそのものではなく、制作の指針・配色・レイアウト・アニメーション案を丁寧にまとめました 😊

---

# 🎨 デザイン方針（コンセプト）

**クリーン × 上品 × 余白を活かすデザイン**

- 余白をしっかり取り、写真やコンテンツが引き立つミニマルな UI
- カラーを絞ることで視認性・操作性を高める
- タイポグラフィを丁寧に扱い、読みやすさと質感を演出

---

## 🎯 1. カラースキーム（参考サイト風）

配色は **ベーシックかつ上品な組み合わせ** を採用します：

| 用途       | カラー                        | 役割                           |
| ---------- | ----------------------------- | ------------------------------ |
| 主背景     | `#FFFFFF`                     | すっきりとした明るい背景       |
| アクセント | `#0A0A0A`                     | ブラック（濃テキスト・見出し） |
| セカンダリ | `#444444`                     | 濃グレー（本文テキスト）       |
| 補助カラー | `#F8F8F8`                     | セクションの背景分離           |
| アクション | `#D4A373`（ウォームゴールド） | ボタン・リンク・アクセント     |

> 補助カラーにパステル系（淡いベージュ系など）を足しても ◎ ※アクセントカラーは写真のトーンに合わせて調整可能です。

---

## 🧠 2. タイポグラフィ（Google Fonts）

日本語対応で上品なフォントを選定し、**視認性と高級感**を両立します：

- 見出し：**Noto Serif JP**（太字でクラシックな印象）
- 本文：**Noto Sans JP**（可読性が高くモダン）
- 補助テキスト：**Inter**（英数字主体の UI でキレよく）

```css
/* フォント方針 */
font-family: 'Noto Serif JP', serif; /* 大見出し */
font-family: 'Noto Sans JP', sans-serif; /* 本文 */
font-family: 'Inter', sans-serif; /* UI補助 */
```

---

## 📱 3. レスポンシブ対応（ブレークポイント）

| デバイス   | 幅（px） |
| ---------- | -------- |
| モバイル   | 〜600    |
| タブレット | 601〜960 |
| PC         | 961〜    |

### レスポンシブ設計のポイント

- **モバイル**：縦積み中心、タップしやすいボタンサイズ
- **タブレット**：Gallery を 2 列、Hero のテキストを中央配置
- **PC**：Gallery を 3〜4 列、Hero 大きめビジュアル

---

## 📐 4. レイアウト構成（Flexbox / CSS Grid）

### Header（ナビゲーション）

- **Flexbox** でロゴとメニューを横並び
- モバイルは **ハンバーガーメニュー**
- 背景は白（透明 → スクロールでホワイト固定）

```css
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

---

### Hero（メインビジュアル）

- **Grid + Flexbox** でテキスト左右中央配置
- 背景画像に **オーバーレイ**（透明ブラック）

```css
.hero {
  display: grid;
  place-items: center;
}
```

---

### Gallery（マスグリッド）

- **CSS Grid**
- モバイルは 2 列、タブレット 3 列、PC 4 列
- 余白を丁寧に設定（ギャップを広め）

```css
.gallery {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
}
```

---

### Menus（撮影メニュー）

- **Flexbox** の横並び（PC）
- モバイルは縦並び
- カード要素にボックスシャドウ・ホバーで浮き上がる

---

### Testimonials（お客様の声）

- **Swiper / Flickity** などでスライダー
- カード内はセンター揃え
- 背景を淡グレーでセパレート

---

### Footer

- 上部にリンクグループ、下部に著作権・SNS
- 背景は濃めのグレー（`#444444`）、文字は白

---

## ✨ 5. アニメーション & 効果

### ホバー効果

- **ボタン**：色変化 + 軽い拡大（scale）
- **Gallery 画像**：微かにズームアップ

```css
button:hover {
  transform: scale(1.05);
  background-color: #d4a373;
}
```

---

### スクロール連動

- **Intersection Observer** でフェードイン
- セクションごとにスムーズに表示

```css
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.6s ease-out;
}
.fade-in.active {
  opacity: 1;
  transform: translateY(0);
}
```

---

## 📦 6. UI パターン（まとめ）

| パターン     | 使用技術           |
| ------------ | ------------------ |
| Header       | Flexbox            |
| Hero         | CSS Grid + Flexbox |
| Gallery      | CSS Grid           |
| Menus        | Flexbox / Card     |
| Testimonials | Slider             |
| Footer       | Flexbox            |

---

了解です。
では **そのままFigma → CSS実装に直結する形** で、
① **FigmaのText Style設計**
② **CSS変数（design token）化**
をセットでまとめますね。
このままコピペ＆共有しても違和感ない粒度にします。

---

# ① Figma Text Style 命名（実務向け・迷わない構成）

Figmaでは **役割ベース + レベル** で切るのが一番事故りません。

---

## 🅰 Heading（見出し系｜Noto Serif JP）

```
Heading / H1 / Hero
Heading / H2 / Section
Heading / H3 / Card
```

### 各スタイル設定

#### Heading / H1 / Hero

* Font: Noto Serif JP
* Weight: Medium (500)
* Line height: 140%
* Letter spacing: 4%

#### Heading / H2 / Section

* Font: Noto Serif JP
* Weight: Medium (500)
* Line height: 150%
* Letter spacing: 2%

#### Heading / H3 / Card

* Font: Noto Serif JP
* Weight: Medium (500)
* Line height: 160%
* Letter spacing: 1%

---

## 🅱 Body（本文｜Noto Sans JP）

```
Body / Regular
Body / Small
```

#### Body / Regular

* Font: Noto Sans JP
* Weight: Regular (400)
* Line height: 180%
* Letter spacing: 0%

#### Body / Small（フッター・補足文）

* Font: Noto Sans JP
* Weight: Regular (400)
* Line height: 170%
* Letter spacing: 0%

---

## 🅲 UI（操作系｜Inter）

```
UI / Button
UI / Label
UI / Nav
```

#### UI / Button

* Font: Noto Sans JP
* Weight: Medium (500)
* Line height: 100%
* Letter spacing: 8%

#### UI / Label（GALLERY など）

* Font: Inter
* Weight: Medium (500)
* Line height: 100%
* Letter spacing: 20%
* Uppercase

#### UI / Nav

* Font: Inter
* Weight: Regular (400)
* Line height: 120%
* Letter spacing: 6%

---

# ② デバイス別フォントサイズ（Figma Variant or CSS想定）

## 見出しサイズ

### H1（Hero）

| Device | Size |
| ------ | ---- |
| PC     | 48px |
| Tablet | 40px |
| Mobile | 32px |

### H2（Section）

| Device | Size |
| ------ | ---- |
| PC     | 32px |
| Tablet | 28px |
| Mobile | 24px |

### H3（Card）

| Device | Size |
| ------ | ---- |
| PC     | 20px |
| Tablet | 18px |
| Mobile | 16px |

---

## 本文・UI

### Body / Regular

| Device | Size |
| ------ | ---- |
| PC     | 16px |
| Tablet | 15px |
| Mobile | 14px |

### UI / Button

| Device | Size |
| ------ | ---- |
| PC     | 14px |
| Tablet | 14px |
| Mobile | 13px |

### UI / Label（英字）

| Device | Size |
| ------ | ---- |
| All    | 12px |

---

# ③ CSS変数（Design Tokens）

```css
:root {
  /* Font Family */
  --font-serif: "Noto Serif JP", serif;
  --font-sans: "Noto Sans JP", sans-serif;
  --font-ui: "Inter", sans-serif;

  /* Heading */
  --fs-h1-pc: 48px;
  --fs-h1-tab: 40px;
  --fs-h1-sp: 32px;

  --fs-h2-pc: 32px;
  --fs-h2-tab: 28px;
  --fs-h2-sp: 24px;

  --fs-h3-pc: 20px;
  --fs-h3-tab: 18px;
  --fs-h3-sp: 16px;

  /* Body */
  --fs-body-pc: 16px;
  --fs-body-tab: 15px;
  --fs-body-sp: 14px;

  /* UI */
  --fs-button-pc: 14px;
  --fs-button-sp: 13px;
  --fs-label: 12px;

  /* Line height */
  --lh-h1: 1.4;
  --lh-h2: 1.5;
  --lh-h3: 1.6;
  --lh-body: 1.8;
}
```

---

# ④ CSSクラス設計（FROCS/BEMどちらでも使える）

```css
.c-heading--h1 {
  font-family: var(--font-serif);
  line-height: var(--lh-h1);
}

.c-heading--h2 {
  font-family: var(--font-serif);
  line-height: var(--lh-h2);
}

.c-heading--h3 {
  font-family: var(--font-serif);
  line-height: var(--lh-h3);
}

.c-text {
  font-family: var(--font-sans);
  line-height: var(--lh-body);
}

.c-button {
  font-family: var(--font-sans);
  letter-spacing: 0.08em;
}

.c-section-label {
  font-family: var(--font-ui);
  font-size: var(--fs-label);
  letter-spacing: 0.2em;
  text-transform: uppercase;
}
```
