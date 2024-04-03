# 外部リポジトリでSNRにバイザーを実装したい方向けの情報
## 画像について
- 保存フォルダについて
  - リポジトリの最上位に, ``visors``又は``Visors``フォルダを作成し, その中に実装したいバイザーの画像を入れてください。
- 作成方法について

## 定義ファイルについて
- リポジトリの最上位に, SNR向けの定義ファイルとして, ``CustomVisors.json``を作成して下さい。
- 以下の[テンプレート](#全体_テンプレート)に従って記載して下さい。
  - keyの説明は[Visor実装方法の詳細説明](https://github.com/SuperNewRoles/SuperNewCosmetics/wiki/Visor%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%AA%AC%E6%98%8E#key%E3%81%AE%E8%AA%AC%E6%98%8E)のページを参照してください。

### 全体_テンプレート
```json
{
    "Visors": [
        {
            "name": "",
            "author": "",
            "package": "",
            "resource": "",
            "flipresource": "",
            "adaptive": "",
            "behindHats": ""
        }
    ]
}
```