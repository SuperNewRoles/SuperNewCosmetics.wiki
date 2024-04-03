# 定義ファイルについて
## データ記述_テンプレート
- 最後尾の場合は``}``の後の``,``を消して下さい。
```json
        {
            "name": "",
            "author": "",
            "package": "",
            "resource": "",
            "flipresource": "",
            "adaptive": "",
            "behindHats": "",
            "IsSNR" : ""
        },
```

### Keyの説明
| key | value | 説明 |
| :-- | :-- | :-- |
| name | 文字列型<br>全角文字使用可能 | バイザー名 |
| author | 文字列型<br>全角文字使用可能 | 制作者名 |
| package | 文字列型<br>全角文字使用可能 | 同じ名前が設定された物の一つのグループとし、表示位置を纏める。 |
| resource | [ファイル名(*1)](ファイル名について) | プレイヤー右向き時に表示する画像の, ファイル名 |
| flipresource | [ファイル名(*2)](ファイル名について) | プレイヤー左向き時に表示する画像の, ファイル名 |
| adaptive | bool型<br>未定義時 : false | クルーのボディカラーをバイザー画像に反映させるか |
| behindHats | bool型<br>未定義時 : false | ハットの裏にバイザーを重ねて表示するか |
| IsSNR | bool型<br>未定義時 : false | SNR独自の規格でバイザー画像を読み込むか<br>(SNCリポジトリのみ, 使用可能) |


# バイザーの作成方法について
## 画像について
- [SNR Wiki 該当ページ](https://github.com/SuperNewRoles/SuperNewRoles/wiki/CustomCosmetic%E3%81%AE%E6%8F%90%E5%87%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%83%90%E3%82%A4%E3%82%B6%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%AE%E4%BB%95%E6%96%B9)<br><br>
- テンプレ画像を元にハットを作成してください。
- 画像サイズは変えないようにしてください。<br><br>
- 作成可能な箇所は, 以下の2箇所です。最低frontの1枚から実装出来ます。
  - front(バイザー基本画像、必須、プレイヤー前面に描画)
  - flip(向かって左側を向いたときに表示、プレイヤー前面に描画)<br><br>
- バイザーには2つのオプションを設定出来ます。
  - adaptive(指定色で描画した部分をプレイヤーの色に合わせて変更。具体的な色は別画像参照)
  - behindHats(バイザーをハットの裏に重ねて表示する。)

### テンプレート
| オプション | Front |
|:--|:--|
| **画像** | <img src="https://github.com/SuperNewRoles/SuperNewRoles/assets/104145991/6c4424a6-7208-474a-ae92-3a4745ceb8c6" alt="SNCTemplate_VisorMain" title="SNCTemplate_VisorMain"> |

- [Seono968](https://github.com/seono968)作成

### adaptive属性
| 画像 |
|:--|
| <img src="https://github.com/SuperNewRoles/SuperNewRoles/assets/104145991/b029237b-a4c9-4568-bfb9-b4ad368014d0" alt="SNCTemplate_ColorGuide" title="SNCTemplate_ColorGuide"> |

- [Seono968](https://github.com/seono968)作成


## ファイル名 規則
### バイザー固有のデータ名について
- バイザー名は半角英数字で記載して下さい。<br><br>
- SNRで実装しているバイザー同士でファイル名が重複した場合, 正常に反映されません。
  - 作者名や村名等を含める事で, 重複を避ける事ができます。
  - 例 : 
    > - 【作者名の場合】
    >   - ``foxSON_adaptivue.png``
    >   - ``SON`` が作者名 ("Seono" の頭文字)
    > - 【村名の場合】
    >   - ``TONseono.png``
    >   - ``TON`` が村名 ("Tondemo" の頭3文字)<br><br>
- 以降の説明では, ``{VisorName}``と記載します。

### 基本のファイル名
- front画像(*1)
  - {VisorName}.png
- flip画像(*2)
  - {VisorName}_flip.png

### adaptiveオプションを使用する場合
- front画像のファイル名に``_adaptive``を記載して下さい。
  - 例
    - {VisorName}_adaptive.png
- flip画像への記載は任意です