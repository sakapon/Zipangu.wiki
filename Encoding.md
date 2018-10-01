### 文字エンコーディング
プロパティを提供します。
- Shift_JIS

### 文字エンコーディング
`GetBytes` メソッドで文字列をエンコードできます。
```c#
// { 188, 172, 151, 144, 81 }
var result = EncodingHelper.ShiftJIS.GetBytes("ｼｬ乱Q");
```

追加
```c#
        public static readonly Encoding EUCJP = Encoding.GetEncoding("euc-jp");
        public static readonly Encoding ISO2022JP = Encoding.GetEncoding("iso-2022-jp");
```
