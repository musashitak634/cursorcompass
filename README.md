# CursorCompass

A free **macOS menu-bar app** that helps you instantly see **where your cursor is** and **which display is which** on a multi-monitor setup.

*(日本語の説明は下にあります / Japanese below.)*

## Features
- **Compass badge** — a small arrow near the cursor pointing toward the target display.
- **Warp** — jump the cursor to another display with a shortcut. Defaults: `⌃⌥⌘M` = main display, `⌃⌥⌘J` = next display (customizable — menu → *Shortcut Settings*).
- **Per-display cursor color** — give each display its own cursor color (8 presets) so you always know which screen you're on.

## Requirements
macOS 13 (Ventura) or later. Apple Silicon / Intel.

## Install
1. Open `CursorCompass-x.y.z.dmg` and drag **CursorCompass** into **Applications**.
2. On first launch, **right-click** CursorCompass → **Open** → **Open**.
   - The *"unidentified developer"* warning appears only because the app isn't notarized (it's a free, unsigned build). It's safe.
   - If right-click → Open doesn't work, run once in Terminal:
     ```
     xattr -dr com.apple.quarantine /Applications/CursorCompass.app
     ```

## Permissions (first run only)
- **Accessibility** — required (used for warping / cursor tracking). Grant it in System Settings → Privacy & Security → Accessibility, then **restart the app**.
- **Full Disk Access** — only needed for *per-display cursor color*. If the menu shows a color-write failure, open Settings from there and grant it. (Not needed if you don't use the color feature.)

## Usage
- Click the compass icon in the menu bar for all controls.
- **Change shortcuts**: menu → *Shortcut Settings* → click a field, then press the key combo (must include ⌘ / ⌥ / ⌃).
- **Per-display colors**: menu → *Per-display cursor color*.

> Note: the in-app menu is currently in Japanese. English labels here map to the Japanese ones: *Shortcut Settings* = 「ショートカット設定…」, *Per-display cursor color* = 「ディスプレイ別カーソル色」.

## Uninstall
Quit CursorCompass and delete it from `/Applications`. The cursor color is restored to default on quit.

## Notes
- Uses some private macOS APIs, so a future macOS update may break some features (acceptable for a free app).
- Experimental, personal-use app. No warranty.

---

# CursorCompass(日本語)

マルチモニター環境で「カーソルが今どこにいるか / メイン画面はどっちか」を一目で分かるようにする、Mac 用のメニューバー常駐アプリ。**無料**。

## できること
- **コンパスバッジ**: カーソルの右下に、目的の画面方向を指す矢印を表示。
- **ワープ**: ショートカットでカーソルを別画面へ即移動。既定 `⌃⌥⌘M`=メインへ / `⌃⌥⌘J`=次画面へ(**メニュー「ショートカット設定…」で変更可**)。
- **ディスプレイ別カーソル色**: 画面ごとにカーソル色を変えて、今どの画面にいるか即分かる(8色)。

## 動作環境
macOS 13(Ventura)以降 / Apple Silicon・Intel。

## インストール
1. `CursorCompass-x.y.z.dmg` を開き、**CursorCompass** を **Applications** にドラッグ。
2. **初回だけ**、Finder で CursorCompass を **右クリック →「開く」→「開く」**。
   - 「開発元を確認できないため開けません」と出るのは、Apple の公証(有料)を付けていない無料配布のためで、中身に問題はありません。
   - 右クリックでも開けない場合は、ターミナルで一度だけ:
     ```
     xattr -dr com.apple.quarantine /Applications/CursorCompass.app
     ```

## 権限(初回のみ)
- **アクセシビリティ**: 必須(ワープ / カーソル追従に使用)。システム設定 →「プライバシーとセキュリティ」→「アクセシビリティ」で許可 → **アプリを再起動**。
- **フルディスクアクセス**: 「ディスプレイ別カーソル色」を使う場合のみ必要。メニューに「⚠️ 色書き込み: 失敗」と出たら、そこから設定を開いて許可。(色機能を使わないなら不要。)

## 使い方
- メニューバーの羅針盤アイコンから各機能を操作。
- **ショートカット変更**: メニュー →「ショートカット設定…」→ ボタンを押して割り当てたいキー組合せを押す(⌘/⌥/⌃ のいずれかを含める)。
- **画面ごとの色**: メニュー →「ディスプレイ別カーソル色」。

## アンインストール
CursorCompass を終了し、`/Applications` から削除するだけ。カーソル色は終了時に標準へ戻ります。

## 注意
- macOS の内部挙動(一部 private API)を利用しているため、将来の OS 更新で一部機能が動かなくなる可能性があります(無料配布のため許容)。
- 個人利用向けの実験的アプリです。無保証。
