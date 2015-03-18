
#### とあるSEの奮闘記 [ASP.NET MVC3] AJAXを使用した部分更新
http://happyskiing.blog89.fc2.com/blog-entry-9.html

***

#### MVC5でAjax.BeginFormが使えなくてハマった件（恥ずかしい話） - なか日記
http://nakaji.hatenablog.com/entry/2014/04/06/014151

- 新規ASP.NETプロジェクトの、デフォルトのjQueryのバージョンは1.10

***

#### ASP.NET MVCで認証、テスト、フィルタ機能、AJAXを活用しよう （1/6）：CodeZine
http://codezine.jp/article/detail/4256


***


Controller
```csharp
DateTime start = DateTime.Now;
...
TimeSpan ts = DateTime.Now - start;
return PartialView("_Upload", ts);
```

- 全体ビュー
```html
@{
    ViewBag.Title = "Upload";
}
<h2>Upload</h2>
@using (Html.BeginForm("Upload", "Measurements", FormMethod.Post, new { enctype = "multipart/form-data", autocomplete = "off" }))
{
    @Html.AntiForgeryToken()
    <input type="file" id="file_input" name="postedFile" style="display: none;">
    <div style="width:40%;float:left;margin-right:10px;" class="input-group">
        <span class="input-group-btn">
            <button class="btn btn-default" type="button" onclick="$('#file_input').click();">
                <i class="glyphicon glyphicon-folder-open"></i>
            </button>
        </span>
        <input id="dummy_file" type="text" class="form-control" placeholder="select file..." disabled>
    </div>
    <input type="submit" name="csv_up" class="btn btn-primary" value="upload">
}
@Html.Partial("_Upload", new TimeSpan(0))
@section Scripts {
    <script type="text/javascript">
    $(function(){
        $('#file_input').change(function() {
            $('#dummy_file').val($(this).val());
        });
    });
    </script>
}
```

- 部分ビュー
_Upload.cshtml
```html
@model TimeSpan
@if (Model.TotalSeconds > 0)
{
    <hr />
    <div>
        Processing time: @Model.ToString(@"mm\:ss")
    </div>
}
```


### asp.net mvc - Ajax.BeginForm OnFailure invoked when ModelState is InValid - Stack Overflow
http://stackoverflow.com/questions/12599090/ajax-beginform-onfailure-invoked-when-modelstate-is-invalid

Controller
```csharp
[HttpPost]
public ActionResult Login(LoginModel model)
{
    if (ModelState.IsValid)
    {
        // everything went fine and we want to redirect in this case =>
        // we pass the url we want to redirect to as a JSON object:
        return Json(new { redirectTo = Url.Action("SomeController", "SomeAction") });
    }
    else
    { 
        // there was an error => add an error message
        ModelState.AddModelError("login is fail")
    }

    // return a partial view instead of a full vire
    return PartialView("Login",model)
}
```

View
```html
@using (Ajax.BeginForm("Login", new AjaxOptions { HttpMethod = "POST", OnSuccess = "loginAjaxSuccess" }))
{

} 
```

