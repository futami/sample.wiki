### まとめ

ASP.NETのビューヘルパーを使うと、Controller側での処理が煩雑  
checkされた項目のリストが欲しいだけなら通常のhtmlで書いた方が楽  
valueは数値なら、Contoroller側でintで受け取ることも可能  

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
