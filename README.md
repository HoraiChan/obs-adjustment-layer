# Adjustment Layer – Third-party Plugin for OBS Studio

⚠ **This is a third-party, unofficial plugin for OBS Studio.**  
This project is **not affiliated with or endorsed by the OBS Project**.

An **Adjustment Layer** source allows effect filters applied to it to affect **all sources placed behind it**, similar to adjustment layers in video editing software.

<small>
OBS Studioに「このソースより後ろにある全てのソースに、まとめて横断的にフィルターをかける」ができる新たなソース『調整レイヤー』を追加するサードパーティ製プラグインです。  
本プラグインは OBS Studio の公式プロジェクトではありません。
</small>

---

## Linux (Community Build) / Linux版（コミュニティビルド）

Thanks to [@xurei](https://github.com/xurei), a Linux build is available from their fork! I can't test on Linux myself, so this is a huge help — thank you!

<small>xureiさんがLinux版を作ってくれました！Linux環境がなくテストできないので、本当に助かります。ありがとうございます！</small>

👉 [Download the Linux build (v1.1.2-linux)](https://github.com/xurei/obs-adjustment-layer/releases/tag/v1.1.2-linux)

---

## How to Use / 使い方

1. Add **"Adjustment Layer"** from the Sources panel.  
   <small>ソース一覧で **「調整レイヤー」** を追加します。</small>
2. Place it above the sources you want to affect.  
   <small>エフェクトを適用したいソースよりも上に配置します。</small>
3. Right-click the Adjustment Layer → **Filters**.  
   <small>調整レイヤーを右クリックして **「フィルター」** を選択します。</small>
4. Add any Effect Filters (Color Correction, Blur, etc.).  
   <small>好きなエフェクトフィルター（色補正、ブラー等）を追加します。</small>

---

## Compatibility / 対応バージョン

Supports OBS Studio 31, 32, and 33. OBS 33 requires version 1.1.2 or later. On Windows, use the latest installer to install the plugin in the appropriate layouts.

<small>OBS Studio 31・32・33に対応しています。OBS 33ではv1.1.2以降を使用してください。Windowsでは、対応する配置形式へインストールできる最新版のインストーラーをご利用ください。</small>

---

## How to Build / ビルド方法

This plugin supports both **Out-of-tree builds (Recommended)** and **In-tree builds (Optional)**.

<small>
本プラグインは **Out-of-tree ビルド（推奨）** と **In-tree ビルド（任意）** の両方に対応しています。
</small>

---

### Out-of-tree Build (Recommended)

Build the plugin independently while referencing an existing OBS Studio build.  
This is the **recommended and most stable method**, especially on **macOS**.

OBS Studio のビルド成果物を参照して、プラグイン単体をビルドする方法です。  
**最も安定しており、macOS ではこちらを推奨します。**

#### Prepare OBS Studio source code

`obs-studio` is expected to be located in the parent directory of this repository
You can specify a custom location via the `OBS_ROOT` environment variable

<small>
OBS Studio のソースコードが本リポジトリの親ディレクトリにあることを想定しています。  
別の場所にある場合は `OBS_ROOT` 環境変数で指定できます。
</small>

#### Run the build script

**macOS**
```bash
./build.sh
```

**Windows**
```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

The built plugin will be generated in the `dist` directory.  
<small>ビルド成果物は `dist` ディレクトリに生成されます。</small>

---

### In-tree Build (Optional)

Build the plugin as part of the OBS Studio source tree.  
This method is mainly intended for **development and debugging**.

<small>
OBS Studio のソースツリーに組み込んでビルドする方法です。  
主に開発・デバッグ用途を想定しています。
</small>

1. Place this repository into:
   ```
   obs-studio/plugins/adjustment-layer
   ```
2. Add the following line to `obs-studio/plugins/CMakeLists.txt`:
   ```cmake
   add_subdirectory(adjustment-layer)
   ```
3. Build OBS Studio as usual.

> ⚠ **macOS Note**  
> On macOS, in-tree builds may fail due to legacy OpenGL / AGL-related dependencies in some OBS plugins.  
> If you encounter build errors, please use the **Out-of-tree build** instead.
> 
> ⚠ **macOS 注意事項**  
> macOS では、一部の OBS プラグインが依存している旧 OpenGL / AGL の影響により、  
> in-tree ビルドが失敗する場合があります。  
> その場合は **Out-of-tree ビルド** を利用してください。

---

## License / ライセンス

- BSD 2-Clause License

---

## Support / 支援

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/horaiken)

---

Developed by Horaiken ([@HoraiChan](https://x.com/HoraiChan))
