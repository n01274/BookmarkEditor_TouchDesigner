# Bookmark Editor for TouchDesigner

TouchDesigner のエディタ上部にあるブックマークバーに、自分用のボタンやスライダーを置けるようにするtoxです。
置いたGUIの値は、普通のパラメータと同じようにドラッグ&ドロップで参照できます。


## できること

- ブックマークバーに次のGUIを追加・削除・並べ替え
  - **Momentary**（押している間だけ 1）
  - **Toggle**（押すたびに 0 / 1）
  - **Slider**（最小値・最大値を指定できる）
  - **List**（押すとメニューが出て、選んだ項目の番号 `0 〜 項目数-1` が値になる）
  - **Section**（区切り線）
- ボタンにはテキストの代わりに **アイコン**（Material Design Icons）を使える
- エディタ画面の **Value** をパラメータにドラッグすると、そのGUIの値を参照できる
- GUIごとに **Function** というCOMPがあり、値によって反応する処理を自由に作ることができる

## 動作環境

- TouchDesigner 2025~ 
  - 動作確認: Windows 2025.33070 / macOS 2025.33230

## インストール

1. `BookmarkEditor_ver1.2.tox` をプロジェクトの好きな場所にドラッグ&ドロップします
2. ブックマークバーの先頭に `[区切り][赤いアイコン][区切り]` が追加されます
3. 赤いアイコンをクリックすると **Bookmark Editor** のウィンドウが開きます

`Bookmark_Editor` COMP の **Editer** パルスを押しても同じウィンドウが開きます。

## 使い方

### GUI を追加する

1. **Label** に、エディタの一覧で表示する名前を入力
2. **Type** で種類を選ぶ
3. 種類に応じて入力
   - Momentary / Toggle: ボタンに表示する名前、または **Icon** からアイコンを選択（アイコンを選ぶと名前は使いません）
   - Slider: スライダーに表示する名前と **Range Min / Max**
   - List: リストの名前と、リストに入れる項目（**＋** で行を追加、ゴミ箱で行を削除）
   - Section: 入力なし
4. **Add** を押すと、ブックマークバーの末尾に追加されます

### 一覧の操作

| 記号 | 操作 |
|---|---|
| ⠿ | ドラッグして別の行に落とすと並べ替え |
| ▸ | ネットワークエディタをそのGUIの `Function` の中へ移動 |
| Value | パラメータにドラッグすると、その値を参照 |
| ゴミ箱マーク | ブックマークバーから削除 |

### Function で処理を組む

各GUIの `Function` の中には、最初から次の2つが入っています。

- `select_value` … そのGUIの値（チャンネル名 `v1`）
- `null_value` … `select_value` を受けた Null CHOP

たとえば CHOP Execute DAT を `null_value` に向けて、ボタンが押されたときに何かを実行する、といった使い方ができます。

```python
def onValueChange(channel, sampleIndex, val, prev):
	if val >= 1 and prev < 1:   # 押された瞬間
		print('pressed')
	return
```

## 最初から入っているサンプル

toxには、使い方の参考として次の3つが最初から登録されています。あくまで使い方の例なので、いらなければエディタのゴミ箱で削除したり、`Function` の中身を自由に書き換えたりしてください。

### WorldMute（Toggle・スピーカーのアイコン）

プロジェクト内のすべての **Audio Device Out CHOP** をまとめてミュートします。

- `Function` の中の Op Find DAT で、プロジェクト全体（`/`）から Audio Device Out CHOP を探す
- CHOP Execute DAT で、トグルが On のときは見つかった Audio Device Out CHOP をすべて Bypass、Off のときは Bypass を解除

### WorldVolume（Slider・0〜1）

プロジェクト内のすべての **Audio Device Out CHOP** の Volume を、スライダーの値でまとめて変えます。

- WorldMute と同じく Op Find DAT で Audio Device Out CHOP を探す
- スライダーが動くと `volume` パラメータにスライダーの値を入れる

### 3Drenderer（Momentary・3Dカメラアイコン）

ネットワークエディタで **Geometry COMP を選択した状態でボタンを押す** と、そのジオメトリをレンダリングするための一式を自動で置きます。

- ジオメトリの右に **Render TOP**、その上に **Camera COMP** と **Light COMP** を作成
- Render TOP の Camera / Geometry / Lights に、作ったカメラ・ライトと選択中のジオメトリを設定
- ジオメトリ以外を選択しているときは何もしない

## 自分で作ったUIを別の環境に持っていく

Bookmark Editor で追加したボタンやスライダー、各 `Function` の中身は、すべて `Bookmark_Editor` COMP の中に保存されています。

1. `Bookmark_Editor` COMP を右クリックして **Save Component .tox...** を選ぶ
2. 好きな名前で tox として保存する
3. 別のプロジェクトや別のPCで、その tox をネットワークにドラッグ&ドロップする

置いた時点でブックマークバーに同じ並びで GUI が作り直され、`Function` の中身もそのまま戻ります。Windows と macOS の間でも持ち運べます。

> **Note：**
> ブックマークバーの実体（`/ui/dialogs/bookmark_bar`）は TouchDesigner 本体側にあるので、バーの上の GUI だけでは持ち運べません。持っていくときは必ず `Bookmark_Editor` COMP ごと tox で保存してください。

## 仕組みと注意

- ブックマークバーの本体は TouchDesigner上では隠されてるUI（`/ui/dialogs/bookmark_bar`）です。この tox はそこに GUI を追加します
- `/ui` の中身は起動のたびに TouchDesigner 本体の `ui.tox` から読み込み直されるため、追加したGUIは `Bookmark_Editor` の中の `definitions` に保存しています。プロジェクトを開いたとき（または tox を置いたとき）に、足りないGUIを自動で作り直します
- 削除すると、その GUI を参照していたパラメータは、その時点の値の定数に戻ります（エラーにならないように）
- TouchDesignerの内部UIを実行時に変更する非公式な使い方なので、TouchDesigner のバージョンアップで動かなくなる可能性があります

## 構成

| 名前 | 役割 |
|---|---|
| `core` | 処理の本体（追加・削除・並べ替え・画面作成など） |
| `ui` / `window` | Bookmark Editor の画面 |
| `definitions` | 追加した GUI の定義（並び順どおり） |
| `function_store` | 一覧を作り直す間、各 `Function` を退避しておく場所 |
| `auto_launcher` | 起動時・配置時にブックマークバーを整える |
| `dragdrop` / `ui_panelexec` | ドラッグ&ドロップとクリックの処理 |
| `help` | ホバー時に出る一言ヘルプ |

## AI の利用

- コード、テスト、ドキュメントの作成に Claude Code を使用しています。
- AIが生成した変更は、人間が確認・テストしています。
  
## ライセンス

[MIT License](LICENSE) © 2026 Noi

アイコン選択で使う `materialDesignIcons.tox` は TouchDesigner に同梱されている Derivative のパレット部品で、このリポジトリには含まれていません（使用時に TouchDesigner のインストールフォルダから読み込みます）。
