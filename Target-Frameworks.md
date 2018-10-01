### net47
.NET Framework 4.7 で実行した場合、
```c#
#if NETSTANDARD

#endif
```

の中は実行されない。  
.NET Framework 向けのアセンブリが読み込まれていると考えられる。
