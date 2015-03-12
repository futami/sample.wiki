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

