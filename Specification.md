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
// 
var result = "B'z".AsciiToWide();
```

### かな (全角)
- HiraganaToKatakana
- KatakanaToHiragana

ひらがな・カタカナを相互に変換します。

ひらがな
```
a
```

カタカナ
```
a
```

### 半角カタカナ
- HalfKatakanaToHiragana
- HalfKatakanaToKatakana

半角カタカナをひらがな・カタカナに変換します。

半角カタカナ
```
a
```

また、半角カタカナの濁音・半濁音 2 文字が、ひらがな・カタカナ 1 文字に変換されます。
- 濁点が付く文字: `ｳｶｷｸｹｺｻｼｽｾｿﾀﾁﾂﾃﾄﾊﾋﾌﾍﾎ`
- 半濁点が付く文字: `ﾊﾋﾌﾍﾎ`
