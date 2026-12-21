# TypedWebView

[![opam](https://img.shields.io/badge/opam-typed--webview-blue.svg)](https://opam.ocaml.org/packages/typed-webview/)

TypedWebView は、各 OS のネイティブ WebView を使って、OCaml で
クロスプラットフォームのデスクトップアプリを作るためのライブラリです。

Windows と Linux（Ubuntu）に対応し、macOS（arm64）も実験的にサポートしています。
画面は HTML・CSS・JavaScript または TypeScript で作り、アプリの処理は OCaml で書けます。

## 型付き Command で画面と OCaml をつなぐ

たとえば、画面のボタンを押して OCaml の処理を呼び出し、その結果を画面に表示できます。
呼び出す処理の名前と入力・出力・エラーの型を `commands.ml` に一度定義すると、
`typed-webview.command-gen` が両側の通信コードを生成します。

- OCaml 側では、ハンドラーの型、データの変換処理、登録リストを生成します。
  ハンドラーの登録漏れはコンパイル時に検出できます。
- TypeScript 側では、型付きのコマンド定義と、呼び出しやキャンセルに使うクライアントを生成します。

共通のトレース ID を使って、画面からの呼び出しを OCaml のハンドラーや外部 Worker まで追跡できます。

## インストール

OCaml 5.4 以降の switch で、[公式opamパッケージ](https://opam.ocaml.org/packages/typed-webview/)をインストールします。

```bash
opam update
opam install typed-webview
```

ライブラリの導入に Git や Node.js は不要です。[OS 別の前提環境](#前提環境)を確認してください。
自分のアプリで使うには、[型付き Command の導入ガイド](docs/getting-started.ja.md)へ進んでください。

旧名 `ocaml-webui` を使っていた方は[移行手順](#ocaml-webui-からの移行)をご覧ください。

## サンプルを試す

`typed-hello` はリポジトリに含まれています。Git、Node.js、npm を用意し、
サンプル用の switch でソースからビルドします。

```bash
git clone --recurse-submodules https://github.com/iwabuchi404/typed-webview.git
cd typed-webview
opam switch create . 5.4.1
opam install . --deps-only
npm ci --prefix examples/typed-hello/web
opam exec -- dune exec examples/typed-hello/bin/main.exe
```

ソースからのビルドには `vendor/webview` が必要なので、clone 時に `--recurse-submodules` を指定します。

`examples/typed-hello` は想定する経路全体を実演します：

| Command        | 実演内容                                               |
|----------------|--------------------------------------------------------|
| `hello.ping`   | sync ATD Command、型付き validation error              |
| `work.count`   | worker domain上のasync Command、JS cancel、timeout watchdog |
| `trace.recent` | 統一trace ring bufferを読む raw_json Command            |

`examples/minimal` は同じ境界をnpm・コード生成無しで示すサンプル —
手組みの protocol v1 envelope が passthrough codec を呼びます。wireの
素形を見るためのもので、実アプリのコピー元にはしません。

[ドキュメント一覧](docs/README.ja.md) · [English README](README.md)

## 他のプロジェクトとの違い

- **[owebview](https://ocaml.org/p/owebview)** は、webview ライブラリの OCaml
  バインディングを提供します。TypedWebView は独自の低レベルバインディング
  （`typed-webview.raw`）の上に、型付き Command、ライフサイクル管理、
  非同期実行、キャンセル、タイムアウト、トレースを提供します。

- **[Transom](https://github.com/funwithcthulhu/transom)** も OCaml と TypeScript の
  コードを生成します。現在の Tauri ベースのテンプレートでは、OCaml を独立した
  サイドカープロセスとして実行し、標準入出力で通信します。TypedWebView では、
  WebView ホストと OCaml のアプリケーションロジックが標準で同じプロセスで動きます。
  分離が必要な処理には外部 Worker を使えます。

- **Electron と Tauri** は、より幅広いエコシステムを持つ成熟したデスクトップ
  アプリケーションフレームワークです。TypedWebView は OCaml によるデスクトップ
  アプリ開発に重点を置いています。フロントエンドとバックエンド間の通信を
  一か所で定義し、両者をまたぐリクエストを追跡できます。

TypedWebView のビルドに Rust や Tauri のツールチェーンは不要です。
配布したアプリは Node.js がなくても実行できます。

## プラットフォーム

| プラットフォーム | バックエンド | 状態 |
|---|---|---|
| Windows 10/11 | WebView2 | 検証済み。複数Window同時実行可 |
| Linux (Ubuntu 24.04 / WSL2) | WebKitGTK 4.1 | 検証済み。**同時Windowは1つ**、`Window.create`はプロセス初期スレッド上必須 |
| Linux (非WSL) | WebKitGTK 4.1 | Ubuntu 22.04 VM/X11で検証済み。ubuntu-24.04 CIでもXvfb gateを実行 |
| macOS (arm64) | Cocoa/WebKit | **Experimental**。リポジトリ内で起動・応答・終了は確認済みだが、アーカイブ導入・外部アプリ検証は未実施。**同時Windowは1つ**、`Window.create`はプロセス初期スレッド上必須 |

LinuxとmacOSの「同時Windowは1つ、プロセス初期スレッド上でcreate」は初期公開契約として
freeze済みです。明示destroy後の順次create/destroyは利用できます。

macOS は **Experimental** です。リポジトリ内検証では起動・応答・
終了を確認済みですが、配布アーカイブからの導入、外部アプリでの実行、
native close後のWebView参照残留・遅延callbackの調査は未実施です。
検証済みの公開区分はWindows x86_64とUbuntuです。

## ライセンス

TypedWebView 本体は [MIT](LICENSE) です。同梱する webview は MIT、
WebView2 SDK ヘッダーは BSD 3-Clause です。
[第三者ライセンスと再配布時の注意](docs/dependencies.md)も参照してください。

## 公開ライブラリ

| ライブラリ | 用途 |
|---|---|
| `typed-webview.raw` | 自前のネイティブWebViewバインディング: Windowライフサイクル、binding、Call |
| `typed-webview.bridge-atd` | 型付きCommand bridge — 主経路 |
| `typed-webview.async` | Domainベースの非同期処理、cancel token、並列結果収集 |
| `typed-webview.trace` | 統一トレースイベント + ring buffer |
| `typed-webview.exec` | one-shot外部プロセス実行（timeout/cancel/上限） |
| `typed-webview.worker` | 永続NDJSON supervised worker |
| `typed-webview.resource` | ライフサイクル連動のリソース管理 |
| `typed-webview.command-schema` | spike共用のATDスキーマ。参考用 |
| `typed-webview.bridge-baseline` | 手書きbridge — **参考・比較用のみ**。推奨経路ではない |
| `typed-webview.command-gen` | 実行ファイル: manifest → OCaml + TS コード生成 |

### API の安定性と公開範囲

| 区分 | モジュール | 位置づけ |
|---|---|---|
| 推奨経路 | `bridge-atd`、`command-gen`、emitされる`client.ts` | アプリを作る文書化された経路 |
| 低レベル部品 | `raw`、`async`、`trace` | 公開だが推奨経路より下位 |
| 実験的 | `worker`、`exec`、`resource` | 動作するが最も変更の可能性が高い |
| 参考のみ | `bridge-baseline`、`command-schema` | 比較・テスト用 — 新規アプリ向けではない |

- `commands.ml` は `command-gen` が読む**制限宣言構文** — parseは
  されるがcompileはされない（[getting-started.ja.md](docs/getting-started.ja.md)
  参照）。JSON manifestは中間表現として残る（`--manifest`）。
- **protocol v1 envelope** が emit `client.ts` と `bridge-atd` の間の
  wire上の契約。wireを壊す変更はprotocol番号を上げてchangelogで告知する。
  OCaml/TSのAPIは0.xの間は変更の可能性がある。


各レイヤーの使い方（trace/async/exec/worker/resourceの組み合わせ）:
[docs/runtime-layers.ja.md](docs/runtime-layers.ja.md)。

## リポジトリ構成

```
lib/            公開ライブラリ
js/webui_client.ts   canonical TS client（--emit-client の出力元）
tool/command_gen/    manifestコード生成器
test/         headless単体・結合テスト（dune runtest）
spikes/       対話型WebView probe（dune exec）
examples/     利用者向けサンプル（minimal, typed-hello）
docs/         設計資料・リファレンス
```

## 開発版を使う場合のみ

上の手順で clone したリポジトリのルートから、開発版を使いたい switch に pin します。

```bash
opam pin add typed-webview .
```

## 前提環境

### Windows

- WebView2 runtime 入りの Windows 10 / 11
- opam 2.5 以降、OCaml 5.4 以降の switch
- dune と対応する MinGW-w64 C++ toolchain
  （`opam install dune yojson conf-c++ conf-mingw-w64-g++-x86_64`）

### macOS

- Cocoa/WebKit system framework（macOS付属）
- C++14対応 `clang++` を含む Xcode Command Line Tools
- optionalなraw runtime gateのtimeout wrapper用 Python 3
- 実Windowを開くprobe用の対話GUI login session

### Linux 移植性検証

- OCaml 5.4以降、Dune 3.18以降
- Yojson 3.0以降
- C++14コンパイラと `pkg-config`
- GTK 3 / WebKitGTK 4.1 開発パッケージ

Ubuntu 24.04 / WSL2:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config opam \
  libgtk-3-dev libwebkit2gtk-4.1-dev
```

## 開発・probe

`dune runtest` の headlessテストはディスプレイ不要。Linuxのraw runtime gateは
次の1コマンドで実行でき、GTK critical・timeout・完了marker欠落を失敗扱いにし、
WSLgのEGL/Zink fallback warningは失敗扱いにしません:

```bash
tool/run-linux-raw-gate.sh          # 既存のX display
xvfb-run -a tool/run-linux-raw-gate.sh  # headless CI相当
```

macOSでも同等のgateを実行できます。対話GUI login session内で実行してください:

```bash
tool/run-macos-raw-gate.sh
```

実WebViewを開く個別probeは手動実行:

```powershell
opam exec -- dune build @all
opam exec -- dune exec test/raw/lifecycle_probe.exe
opam exec -- dune exec test/raw/dispatch_probe.exe
opam exec -- dune exec test/raw/binding_probe.exe
opam exec -- dune exec test/raw/window_close_stress.exe -- --iterations 20
opam exec -- dune exec test/raw/multi_window_stress.exe -- --cycles 10 --dispatches 40
opam exec -- dune exec test/raw/pending_call_stress.exe -- --cycles 10 --calls 48
opam exec -- dune exec test/raw/abnormal_cleanup_probe.exe
opam exec -- dune exec test/raw/native_close_probe.exe
opam exec -- dune exec test/raw/resource_safety_probe.exe
opam exec -- dune exec test/bridge_atd/install_probe.exe
opam exec -- dune runtest test/bridge_baseline
```

async Command probeは `define_async` をend-to-endで検証 — worker
domain実行、JS cancel、OCaml/JS timeout、close-while-pending:

```powershell
opam exec -- dune exec spikes/async-command/main.exe
```

Phase spike（証拠として保持）:

```powershell
opam exec -- dune exec spikes/phase1-threading/main.exe -- --auto
opam exec -- dune exec spikes/phase1-domain-dispatch/main.exe -- --auto
opam exec -- dune exec spikes/phase1-window-close/main.exe
opam exec -- dune exec spikes/phase2-handwritten-bridge/main.exe
opam exec -- dune exec spikes/phase3-atd-command/main.exe   # web/phase3-atd-command/ で npm ci が必要
```

resource-safety probeは意図的に生きたWindowをfinalizeしてleak検出を
確認するため、成功終了でもbackend cleanup warningが出る場合があります。
WSLgではEGL/Zink fallback warningも出ますが結果には影響しません。

## ocaml-webui からの移行

`v0.1.1` で改名しました。変わるのはパッケージ面の名前だけです:

| 旧（`≤ v0.1.0`） | 新（`≥ v0.1.1`） |
|---|---|
| `iwabuchi404/ocaml-webui` | `iwabuchi404/typed-webview` |
| opam `ocaml-webui` | `typed-webview` |
| `ocaml-webui.*` Duneライブラリ | `typed-webview.*` |
| `ocaml-webui.command-gen` | `typed-webview.command-gen` |
| `ocaml-webui-*.tar.gz` | `typed-webview-*.tar.gz` |

不変: OCamlモジュール名（`Webui_raw`、`Webui_bridge_atd` など）、
`__ocaml_webui_invoke` JS global、FFIシンボル名、protocol v1、
Command名/payload、traceイベント形式 — handlerとUIの**ソースは
編集不要**です。変わるのはビルド配線だけです:

```diff
 (libraries
-  ocaml-webui.raw ocaml-webui.bridge-atd ocaml-webui.async ocaml-webui.trace)
+  typed-webview.raw typed-webview.bridge-atd typed-webview.async typed-webview.trace)
```

```diff
- (run ocaml-webui.command-gen --decl commands.ml --atd app.atd ...)
+ (run typed-webview.command-gen --decl commands.ml --atd app.atd ...)
```

旧版と新版は同名の OCaml モジュールを提供します。旧版を残す場合は別の switch で
[公式版をインストール](#インストール)してください。同じ switch で旧版の pin から移行する場合は次を実行します。

```bash
opam remove ocaml-webui
opam pin remove ocaml-webui --no-action
opam update
opam install typed-webview
```

## 設計資料

- [`Webui_raw`: OCaml WebView raw binding design](docs/webui-raw-binding-design.md)
- [`Webui_raw`: OCaml WebView raw binding設計（日本語）](docs/webui-raw-binding-design.ja.md)
- [`Webui_raw` implementation status（日本語）](docs/webui-raw-implementation-status.ja.md)
- [Handwritten bridge baseline design（日本語）](docs/handwritten-bridge-baseline.ja.md)
- [Command SSOT Phase 0 inventory（日本語）](docs/command-ssot-phase0-inventory.ja.md)
- [Dependency provenance](docs/dependencies.md)
