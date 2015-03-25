### ??演算子

null合体演算子と呼ばれます。左側のオペランドが null値でない場合には左側のオペランドを返し、null 値である場合には右側のオペランドを返します。  

### 連想配列HashtableクラスとDictionaryクラスの違い

.NET Framework 1.xのクラス・ライブラリでは、ハッシュテーブルはHashtableクラス（System.Collections名前空間）で実装されていた が、
.NET Framework 2.0ではDictionaryジェネリック・クラス（System.Collections.Generic名前空間）が追加され、
より効率的かつ安全 にハッシュテーブルを扱えるようになっている。

第2回　ジェネリック － ＠IT
http://www.atmarkit.co.jp/fdotnet/csharp20/csharp20_02/csharp20_02_03.html

存在しないキーに対するアクセスは、従来のHashtableクラスではnullを返すが、新しいDictionaryクラスではSystem.Collections.Generic.KeyNotFoundException例外を投げる。
Dictionaryクラスでは、あるキーがコレクションに含まれているかは、ContainsKeyメソッドで判定できる。
また、キーの存在チェックと値の取得を1回で行う場合は、TryGetValueメソッドという便利なメソッドもある。

    if (Dictionaryオブジェクト.TryGetValue(キー, out value)) { xxxx }

といった文を実行すると、キーが存在する場合にのみ変数valueに値が入り、if文の条件が成立するので、xxxxの部分にvalueの値を使うコードを安全に書くことができる。

C# 2.0の新機能、「null許容型」を使うと、値としてnullも代入できるint型などを容易に使うことができる。
もし、キーが存在しないときに得られる値もnullであれば、nullという値が格納されたのか、キーが存在しないのか、区別ができないことになる。キーがないときは例外を投げるという仕様は、この区別を明確につけるために必要とされる対処というわけである。

### オブジェクトのインスタンスを作らずに関数呼び出しする

静的メソッドを使う

オブジェクトにはインスタンスメソッドと静的メソッドがある。静的メソッドはインスタンスが無くても呼び出し可能。  
静的メソッドをつくるには、メソッドの前にstaticをつける。  

連載 オブジェクト指向プログラミング超入門：第3回 Windowsアプリケーションの正体 (4/4) - ＠IT
http://www.atmarkit.co.jp/ait/articles/0408/14/news015_4.html

### 数値リテラルの接尾辞

U uintまたはulong

L longまたはulong

UL ulong

F float

D double

M decimal

### バイト列を16進数文字列にする

 BitConverter.ToString(byte[])
→00-00-00-00といった書式に変換される