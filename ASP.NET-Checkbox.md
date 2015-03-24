### Checkboxでリストを受け取る

#### Controllerで複数のcheckboxの状態を個々のチェック状態のBooleanではなく、チェックされているものだけの配列を引数で受け取りたい  
http://blog.nal-6295.biz/archives/3313  

フォームの複数回答可などのcheckboxはnameを同じにして、Controller側でstring[] sushiなど配列として名前解決された状態で受け取るのが便利  

**View**
```html
@model Dictionary<string,string>
@using (Html.BeginForm("Result","Home"))
{
    <ul>
        @foreach (var item in Model)
        {
        <li>
            <input type="checkbox" name="sushi" value="@item.Key" /> @item.Value
        </li>
        }
    </ul>
    <input type="submit" value="報告" />
}
```
**Controller**
```csharp
public ActionResult Result(string[] sushi)
{
    sushi = sushi ?? new string[]{};                               
     
    var result = SampleData
        .Where(x => sushi.Contains(x.Key))
        .Select(x => x)
        .ToDictionary(x => x.Key,x => x.Value);
 
    return View(result);
}
```

#### Linq で IN句 を表現する ( ソフトウェア ) - プログラム の個人的なメモ  
http://blogs.yahoo.co.jp/dk521123/30276314.html  

```csharp
var 【結果】 = 【対象のリスト】.Where(x => new[] {【IN句の条件リスト】}.Contains(【対象の項目】));

// 以下のように、分けても書ける（この方が分かりやすいかも）
// var 【IN句の条件リスト（変数）】 = new[] {【IN句の条件リスト】};
// var 【結果】 = 【対象のリスト】.Where(x => 【IN句の条件リスト（変数）】.Contains(【対象の項目】));
```

#### c# - Linq query using list or array of ids - Stack Overflow  
http://stackoverflow.com/questions/15178598/linq-query-using-list-or-array-of-ids  

```csharp
var query = items.Where(item => validIds.Contains(item.Id));
```

```csharp
var query = from id in validIds
            join item in items on id equals item.Id
            select item;
```

#### c# - LINQ query to query a list with array members - Stack Overflow  
http://stackoverflow.com/questions/4260897/linq-query-to-query-a-list-with-array-members?rq=1  

```csharp
private List<string> GetSearchResult(List<string> SourceList,
    string name, string[] items)
{
     return SourceList.Where(entry => entry.name == name 
         && items.Contains(entry.id))
}
```

#### c# 4.0 - LINQ 'join' expects an equals but I would like to use 'contains' - Stack Overflow  
http://stackoverflow.com/questions/7520955/linq-join-expects-an-equals-but-i-would-like-to-use-contains  

```csharp
var results = from w in words
              from l in letterScores
              where l.Any(w => w.Contains(l.Letter))
              select new { w, l.Score };
```

#### .Net Joining collections, For Each VS Contains VS Join VS Intersect | Rene's .Net Blog  
http://blog.reneorban.com/2012/01/joining-collections-in-linq-contains-vs.html  

処理時間比較  
Running tests over 1000000 iterations
- ForEach Loop: 18955230054 ticks ; 5721692 ms
- Contains: 9375407718 ticks ; 2829994 ms
- Join: 2011186 ticks ; 607 ms
- Intersect: 583214 ticks ; 176 ms

**ForEach**
```vb
For Each i In firstList
    For Each i2 In secondList
        If i = i2 Then
            forEach.Add(i)
        End If
    Next
Next
```
**Contains**
```vb
containsResult = firstList.Where(Function(x) secondList.Contains(x)).ToList
```
**Join**
```vb
joinResults = (From f In firstList
                       Join s In secondList On f Equals s
                       Select f).ToList
```
**Intersect**
```vb
inserctResult = firstList.Intersect(secondList).ToList
```

#### Linq入門記-09 (クエリキーワード, クエリ構文, 結合, join, 内部結合, inner join, equals, cross join)  
http://devlights.hatenablog.com/entry/20091218/p1  

#### 【C#/LINQ】Joinメソッドを使って内部結合を行う | ザワプロ！  
http://zawapro.com/?p=1368  


