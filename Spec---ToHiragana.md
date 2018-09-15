仕様の注意点

## VisualBasic.Strings
`Microsoft.VisualBasic.Strings.StrConv(value, VbStrConv.Wide | VbStrConv.Hiragana)` で変換される文字。  
ただし、次の範囲に限定する。
- 0020 - 007F
- 3040 - 30FF
- FF60 - FF9F

### 0020 - 007F
- `005C: \` は変換されない

### 3040 - 30FF
- `3094: ゔ > ヴ`
- `30F4: ヴ` は変換されない
- `30F5: ヵ > ?`
- `30F6: ヶ > ?`

### FF60 - FF9F
- 半角カタカナの濁音・半濁音は 2 文字がひらがな 1 文字に変換される
  - 濁点が付く文字: `ｳｶｷｸｹｺｻｼｽｾｿﾀﾁﾂﾃﾄﾊﾋﾌﾍﾎ`
  - 半濁点が付く文字: `ﾊﾋﾌﾍﾎ`
- `ｳﾞ > ヴ`
