仕様

### ASCII 文字
ASCII 文字の半角・全角を相互に変換します。
- AsciiToWide
- AsciiToNarrow

ASCII 文字
```
a
```

全角 ASCII 文字
```
a
```

例
```c#
// Ｂ’ｚ
var result = "B'z".AsciiToWide();
```

### かな (全角)
ひらがな・カタカナを相互に変換します。
- HiraganaToKatakana
- KatakanaToHiragana

ひらがな
```
a
```

カタカナ
```
a
```

例
```c#
// ももいろくろーばーZ
var result = "ももいろクローバーZ".KatakanaToHiragana();
```

### 半角カタカナ
半角カタカナをひらがな・カタカナに変換します。
- HalfKatakanaToHiragana
- HalfKatakanaToKatakana

半角カタカナ
```
a
```

また、半角カタカナの濁音・半濁音 2 文字が、ひらがな・カタカナ 1 文字に変換されます。
- 濁点が付く文字: `ｳｶｷｸｹｺｻｼｽｾｿﾀﾁﾂﾃﾄﾊﾋﾌﾍﾎ`
- 半濁点が付く文字: `ﾊﾋﾌﾍﾎ`

例
```c#
// ももいろクローバーZ
var result = "ももいろｸﾛｰﾊﾞｰZ".HalfKatakanaToKatakana();
```
