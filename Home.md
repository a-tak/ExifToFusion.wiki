# ExifToFusion

## はじめに

動画や写真のEXIF情報を取得し各種Fusionタイトルにセットしてタイムラインに追加するスクリプトです

DaVinci Resolve 19 Studioで動作確認しています。

## 注意事項

スクリプトの中にはデータの書き換えを行うものもあります。利用によってデータの消失がないとも言えません。利用する際にはプロジェクトや素材のバックアップをした上で行ってください。

## 必要環境

* DaVinci Resolve Studio 19(無償版DaVinci Resolveではスクリプトが動作しないため利用できません)
* Python 3.7
* Exiftool 12.87

## ダウンロード

https://github.com/a-tak/ExifToFusion/releases

`Assets`からzipファイルをダウンロードしてください。

![image](https://github.com/a-tak/ExifToFusion/assets/4591907/b8cec85b-c507-4840-80bf-4e0dedbed7e2)

## ダウンロードしたファイルの置き場所

プラットフォーム毎に下記のフォルダに解凍して出来たフォルダ(ExifToFusion-x.x.xなど)をまるごとコピーしてください。

### Windows

      - All users: %PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Fusion\Scripts
      - Specific user: %APPDATA%\Roaming\Blackmagic Design\DaVinci Resolve\Support\Fusion\Scripts
    Mac OS X:
      - All users: /Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts
      - Specific user:  /Users/<UserName>/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts
    Windows:
    Linux:
      - All users: /opt/resolve/Fusion/Scripts  (or /home/resolve/Fusion/Scripts/ depending on installation)
      - Specific user: $HOME/.local/share/DaVinciResolve/Fusion/Scripts


`C:\ProgramData\Blackmagic Design\DaVinci Resolve\Fusion\Scripts\Comp`
または
`%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Scripts\Comp`

## Pythonインストール

Windows環境での例を記載。

なぜかGUIのインストーラーではDaVinci Resolveから認識されなくて、Chocolateyだとうまくいった(パス指定の問題だと思いますので後日追記します)。

Chocolateyのインストールはこちら。
https://chocolatey.org/install#individual

PowerShellを管理者権限で起動して以下実行。

```
choco install -y python3
```

## 環境変数設定

以下のドキュメントに沿って環境変数を指定。

`C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\README.txt`

ただし、PYTHONPATHについては絶対パスじゃない動作しなかったので以下のように設定した。

`%PYTHONPATH%;C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\Modules`

つまりこれをWindowsの環境変数に入れる

```
RESOLVE_SCRIPT_API="%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting"
RESOLVE_SCRIPT_LIB="C:\Program Files\Blackmagic Design\DaVinci Resolve\fusionscript.dll"
PYTHONPATH="%PYTHONPATH%;C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\Modules"
```

PowerShellで以下のコマンドを入れてもよい

```powershell
[Environment]::SetEnvironmentVariable('RESOLVE_SCRIPT_API','%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting', 'User')
[Environment]::SetEnvironmentVariable('RESOLVE_SCRIPT_LIB','C:\Program Files\Blackmagic Design\DaVinci Resolve\fusionscript.dll', 'User')
[Environment]::SetEnvironmentVariable('PYTHONPATH','%PYTHONPATH%;C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\Modules', 'User')
```

## Exiftoolインストール

Exiftoolのインストールが必要になります。

```powershell
choco install -y exiftool
```

## 環境設定の変更

`環境設定` > `システム` > `一般` > `一般環境設定` > `外部スクリプトに使用` を `ローカル` に変更

## 使い方

### メディアプールにタイトルを登録

このスクリプトはメディアプールに登録してあるタイトルを使用します。
現在、対応しているタイトルは以下です。

* Text+
* [G-ExifText](https://note.com/gaipromotion/n/n6e55aa1a0d5f)

スクリプトで処理したいタイトルを`一度タイムラインにドロップして`、サイズや位置などを調整した後、タイムラインに入れたタイトルを`メディアプールにドロップして登録してください。`

### スクリプトの実行

`ワークスペース` の `スクリプト` から実行可能

![image](https://github.com/a-tak/ExifToFusion/assets/4591907/1c6cfc65-0158-4095-b803-a1e7737964e8)

* 追加するFusionタイトル
  * メディアプール内のFusionタイトルがリストに表示されます
* Exif取得するトラック番号
  * EXIF情報を取得したいクリップが配置されているトラック番号を入力します。例えばビデオ1であれば1と入力します。
* タイトル追加先トラック番号
  * EXIF情報をセットしたFusionタイトルを追加するトラックを指定します。既に他のFusionタイトルやクリップがあるトラックには追加出来ません。

#### 注意事項

* 既に追加先のトラックに他のFusionタイトルが追加されている状態だとエラーになります。一度Fusionタイトルを消すか別のトラックに作成してください。
* スクリプトが動作しないときは一度Fusionページを表示してから実行してください
* スクリプトにショートカットを割り当てて実行する場合、DaVinci Resolve起動後一回目は`ワークスペース` > `スクリプト` から実行してください。理由は分かりませんが初回はショートカットではスクリプトが実行されません。

## 実行結果の例

![image](https://github.com/a-tak/ExifToFusion/assets/4591907/7827a22e-fb93-4151-bcbc-330b2e70f142)


