# パス君

## 実行環境
パス君は、.NET Frameworkを使用します。

Windowsに.NET Frameworkがインストールされていれば、C#コンパイラがついているため、各PCでコンパイルできます。

## テスト環境
Windows 7で動作確認しました。

## ドライブレターの展開
ネットワークパスをドライブにマウントしたり、substコマンドでパスをマウントしたものを展開します。

パスの展開は、展開ができなくなるまで、繰り返して行います。

コンパイル時に /target:winexe 部分を削除すると、パスの展開状況がみえます。

```
C:\apps>path-kun I:\dummy.txt
I:\dummy.txt
 -> Y:\dir1\dummy.txt
 -> Z:\sample\dir1\dummy.txt
 -> \\127.0.0.1\share\sample\dir1\dummy.txt
<\\127.0.0.1\share\sample\dir1\dummy.txt>
C:\apps>
```