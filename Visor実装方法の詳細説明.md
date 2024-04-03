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
| resource | ファイル名 | プレイヤー右向き時に表示する画像の, ファイル名 |
| flipresource | ファイル名 | プレイヤー左向き時に表示する画像の, ファイル名 |
| adaptive | bool型<br>未定義時 : false | クルーのボディカラーをバイザー画像に反映させるか |
| behindHats | bool型<br>未定義時 : false | ハットの裏にバイザーを重ねて表示するか |
| IsSNR | bool型<br>未定義時 : false | SNR独自の規格でバイザー画像を読み込むか<br>(SNCリポジトリのみ, 使用可能) |