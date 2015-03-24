#### DisplayForは、なぜラムダ式で書く

引数がExpression型に指定されているため、ラムダ式しか入れられない。  

    @Html.DisplayFor(Expression<...>)

そのため下記のような、意味がわかりづらいコードができる。  

    @Html.DisplayFor(model => item.FirstName)

> I want to understand the lambda expression in @Html.DisplayFor(modelItem => myModel.FirstName)  
> http://115.28.181.12/en/questions/2d4e0eb941fac8983a2bc05039ee2528b1ed7a7d129a40f9375cff351df55f4f/  

このラムダ式を展開すると

    delegate(model) { return item.FirstName; }
となり、実際にはこの「model」は不要。

C#の文法では、入力パラメータが無い場合は空カッコ「()」を使うらしい。

    @Html.DisplayFor(()=> item.FirstName)

一方、アンダースコア「_」も識別子としては使えるため、下記の表記の方が見やすいかも。

    @Html.DisplayFor(_ => item.FirstName)

> ラムダ式 (C# プログラミング ガイド)  
> https://msdn.microsoft.com/ja-jp/library/bb397687.aspx  

> c# - Is there a better way to express a parameterless lambda than () =>? - Stack Overflow  
> http://stackoverflow.com/questions/424775/is-there-a-better-way-to-express-a-parameterless-lambda-than  
