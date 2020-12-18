# VB.netについて

## VB.netの基礎的な知識
【変数宣言】
<br>
・ローカル変数

```VB

Dim a As Integer

```

【繰り返し文】
<br>
・for文

```VB

Dim count As Integer
For count = 0 To 5
 '繰り返し処理
Next count

```

・while

```VB

Module Module1
    Sub Main()
        Dim i As Integer = 0 '変数

        While i < 3
            Console.WriteLine(i) '0 1 2が出力される
            i = i + 1
        End While

    End Sub
End Module

```

## リファレンス
[総武ソフトウェア推進所](https://smdn.jp/programming/netfx/)
<br>
・各単元について深く掘り下げて解説してくれます。
<br>
[dobon.net](https://dobon.net/vb/dotnet/index.html)
<br> 
・具体的に豊富な単元について解説されています。