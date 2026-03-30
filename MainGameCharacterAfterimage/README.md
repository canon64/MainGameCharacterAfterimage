# MainGameCharacterAfterimage

KoikatsuSunshine 本編で、キャラクターの残像エフェクトを表示する BepInEx プラグイン。
VR にも対応。

## インストール

ZIPを解凍し、`BepInEx/` フォルダをゲームフォルダに上書きコピーしてください。

```
ゲームフォルダ/
  BepInEx/
    plugins/
      canon_plugins/
        MainGameCharacterAfterimage/
          MainGameCharacterAfterimage.dll
          MainGameCharacterAfterimageSettings.json
          README.md
```

## 操作

| キー | 動作 |
|------|------|
| Ctrl+R | 設定ファイルをリロード（ゲーム中に即反映） |

BepInEx の ConfigurationManager (F1キー) からもリアルタイムで変更可能です。

## 設定ファイル

プラグインフォルダ内の `MainGameCharacterAfterimageSettings.json` をテキストエディタで編集できます。
ゲーム中に Ctrl+R で再読み込みされます。変更前に自動バックアップが作成されます。

### 01. 一般

| パラメータ | デフォルト | 説明 |
|-----------|-----------|------|
| Enabled | true | 機能の有効/無効 |
| VerboseLog | false | 詳細ログを出力する |

### 02. キャプチャ

| パラメータ | デフォルト | 範囲 | 説明 |
|-----------|-----------|------|------|
| FadeFrames | 10 | 1〜300 | 残像が消えるまでのフレーム数。大きいほど長く残る |
| MaxAfterimageSlots | 10 | 1〜300 | 同時に表示する残像の最大数 |
| CaptureIntervalFrames | 1 | 1〜60 | キャプチャ間隔。1=毎フレーム、2=2フレームに1回 |
| UseScreenSize | true | - | キャプチャ解像度に画面サイズを使う |
| CaptureWidth | 0 | 0〜8192 | UseScreenSize=false時のキャプチャ幅 |
| CaptureHeight | 0 | 0〜8192 | UseScreenSize=false時のキャプチャ高さ |

### 03. レイヤー

| パラメータ | デフォルト | 説明 |
|-----------|-----------|------|
| CharacterLayerNames | ["Chara"] | キャラクターとして扱うUnityレイヤー名（配列） |
| MiddleCameraDepthOffsetMilli | 50 | 残像描画用の中間カメラのdepthオフセット（1/1000単位） |
| TopCharacterCameraDepthOffsetMilli | 100 | キャラを最前面に描画するカメラのdepthオフセット（1/1000単位）。MiddleCameraより大きい値にする |

### 04. オーバーレイ（残像の見た目）

| パラメータ | デフォルト | 範囲 | 説明 |
|-----------|-----------|------|------|
| OverlayShaderName | "Unlit/Transparent" | - | 残像描画に使うシェーダー名 |
| OverlayTintR | 1.0 | 0〜1 | 残像の色味 R |
| OverlayTintG | 1.0 | 0〜1 | 残像の色味 G |
| OverlayTintB | 1.0 | 0〜1 | 残像の色味 B |
| OverlayTintA | 1.0 | 0〜1 | 残像の色味 A |
| AfterimageAlphaScale | 0.07 | 0〜1 | 残像全体の透明度スケール。小さいほど薄い |
| OverlayInFrontOfCharacter | false | - | true: 残像をキャラの前面に表示 / false: 背面に表示 |
| FrontOverlayTargetTotalAlpha | 0.22 | 0.01〜1 | 前面表示時の目標合計アルファ（自動補正の強さ） |
| DrawNewestLast | true | - | 互換項目（通常は変更不要） |

### 05. 元カメラ

| パラメータ | デフォルト | 説明 |
|-----------|-----------|------|
| PreferCameraMain | true | Camera.main を優先的にソースカメラとして使う |
| SourceCameraNameContains | "" | カメラ名の部分一致フィルタ。空なら無効 |
| SourceCameraFallbackIndex | 0 | フィルタに一致しない場合のフォールバックカメラのインデックス |

### 06. 診断

| パラメータ | デフォルト | 説明 |
|-----------|-----------|------|
| StatusLogIntervalSec | 5.0 | 状態ログの出力間隔（秒）。0で無効 |

## 動作の仕組み

1. メインカメラをソースとして検出
2. キャラクターレイヤーのみを透過テクスチャに毎フレームキャプチャ
3. 中間カメラで過去フレームの残像テクスチャをフェードしながら描画
4. 最前面カメラでキャラを再描画し、残像の上にキャラが表示される

残像は `FadeFrames` で設定したフレーム数で自動的にフェードアウトします。

## ログ

プラグインフォルダ内に `MainGameCharacterAfterimage.log` が出力されます。
問題が起きた場合はこのログと BepInEx コンソールログを確認してください。

## 依存

- BepInEx 5.x
- KoikatsuSunshine または KoikatsuSunshine_VR
