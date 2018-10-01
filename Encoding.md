### 文字エンコーディング
プロパティを提供します。
- Shift_JIS

### 文字エンコーディング
`GetBytes` メソッドで文字列をエンコードできます。
```c#
// { 188, 172, 151, 144, 81 }
var result = EncodingHelper.ShiftJIS.GetBytes("ｼｬ乱Q");
```
