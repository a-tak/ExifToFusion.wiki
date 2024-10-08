(作成中!)

## はじめに

本スクリプトはタイトル毎のプラグイン作ることで、いろんなFusionタイトルに対応できるようにしてあります。
ここではその作成方法について記載します。

## サンプル Text+用プラグイン

[title/text_plus.py](https://github.com/a-tak/ExifToFusion/blob/768883a1e68c2aa7fe767b45fec653b9cb4bc092/title/text_plus.py)

```python
from lib.base import ExifInfo, TitleSetterAbs

class Text_Plus(TitleSetterAbs):
    def __init__(self):
        self.lines = []

    def GetNames(self) -> list[str]:
        return ["Text+"]
    
    def GetFirstToolNames(self) -> list[str]:
        return ["Template"]
    
    def GenerateFusionParameter(self, exifinfo: ExifInfo) -> dict:
        self.SetValue("Camera", exifinfo.Camera)
        self.SetValue("Lens", exifinfo.Lens)
        self.SetValue("F.Number", super().GetFNumber(exifinfo))
        self.SetValue("SS", exifinfo.SS)
        self.SetValue("ISO", exifinfo.ISO)
        self.SetValue("WB", exifinfo.WB)
        self.SetValue("Format", exifinfo.Format)
        self.SetValue("Size", exifinfo.Size)
        self.SetValue("LUT", exifinfo.LUT)
        
        result = "\n".join(self.lines)
        return {
            "StyledText": result,
        }
    
    def SetValue(self, name: str, value: str):
        if value is None or value == "":
            return
        self.lines.append(f"{name} : {value}")
```

## 各部の説明

* Fusionタイトル毎に一つのクラスを作成する必要があります
* クラスは必ず`TitleSetterAbs`を継承する必要があります
* GetNamesメソッドではメディアプールに表示されるFusionタイトルの名前を返すように実装してください。Fusionタイトルのバージョンアップなどで表記に揺らぎがある場合も考慮して複数の名称を指定出来ます。
* GetFirstToolNamesメソッドでは対象のFusionタイトルをFusion画面で開いたときの一番最初のノードの名前を返すように実装してください。こちらもGetNamesと同様複数の名称を指定出来ます。
* GenerateFusionParameterではFusionタイトルのどのパラメーターにどの値を設定するかを投入した辞書型ノ変数を返すように実装する必要があります。後述します。

## GenerateFusionParameterの実装

(作成中!)

* Fusionマクロの項目名(?)とそこに渡す値がセットになっている辞書型の情報を返す必要があります。
* Fusionマクロの項目名は該当のFusionタイトルをFusionページで開き、すべてのツールを選択してctrl + Cでコピー、テキストエディタにctrl + vで貼り付けして確認します。
* 自作のFusionマクロだとだいたいInputXXXのような項目になっていると思いますので探してください(探し方はまたあとで追記します)
  * 上のサンプルだと`StyledText`になっています
* 特定した項目名を辞書型のキーにして実際にセットする値を入れてreturnしてください
* title配下の他のpyファイルを開いてみて参考に真似してみてください。

