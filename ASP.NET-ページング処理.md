### まとめ
#### Controller
- pagesizeとtotalsizeはViewBagで渡す
- 渡すデータはソートする必要あり（OrderBy）
- ページ処理のため部分的に取り出すためSkip()とTake()を使う

```csharp
public ActionResult PagedIndex(int page = 1)
{
	const int pageSize = 20;
	var records = db.Records.Include(r => r.Measurement);
	ViewBag.totalSize = records.Count();
	ViewBag.pageSize = pageSize;
	records = records.OrderBy(r => r.LaneNumber).Skip((page - 1) * pageSize).Take(pageSize);
	return View(records.ToList());
}
```

#### Model
- 表示はWebGridを使う  
コンストラクタで指定する項目  
sourceはnull指定しておく
rowsPerPage： ページあたりの行数を指定する  
ajaxUpdateContainerId: Ajaxで更新する対象のidを指定する  
- その後、WebGridにModelをBindする  
Bind時に指定する項目
sourceにModelを指定する  
autoSortAndPage: Controller側で処理するのでfalse  
rowCount: レコード総数を指定する。この数に応じてWebGridが自動的にページリンクを生成する  
columnNames: Modelのフィールド名を列挙する  
- GetHtmlでTableフォーマットを生成する  
tableStyle: CSSのclass指定  
columns: 列ごとの書式指定  
grid.Column()  
1st: 列に表示するフィールド名  
2nd: 列のタイトル名  
canSort: Controller側で処理するのでfalseにしておくとリンクを生成しない  


### MSDN マガジン: ASP.NET WebGrid - ASP.NET MVC で WebGrid を最大限に活用する
https://msdn.microsoft.com/ja-jp/magazine/hh288075.aspx

#### WebGridの使用例
- WebGrid作成時に、columnNamesを指定するとその順番で列が並ぶ（無指定だとアルファベット順）

```html
@model IEnumerable<MsdnMvcWebGrid.Domain.Product>
@{
	ViewBag.Title = "Basic Web Grid";
}
<h2>Basic Web Grid</h2>
<div>
@{
	var grid = new WebGrid(Model, defaultSort:"Name");
}
	@grid.GetHtml();
</div>
<div>
@{
	var grid = new WebGrid(Model, columnNames: new[] {"Name", "ListPrice"});
}
	@grid.GetHtml(columns: grid.Columns(
		grid.Column("Name"),
		grid.Column("ListPrice", header:"List Price")
		)
	)
</div>
<div>
	@grid.GetHtml(columns: grid.Columns(
		grid.Column("Name", format: @<text>@Html.ActionLink((string)item.Name,
		        "Details", "Product", new {id=item.ProductId}, null)</text>),
		grid.Column("ListPrice", header:"List Price", 
		         format: @<text>@item.ListPrice.ToString("0.00")</text>)
)
</div>
```

```html
<div>
@{
	var grid = new WebGrid<Product>(null, rowsPerPage: Model.PageSize, defaultSort:"Name");
	grid.Bind(Model.Products, rowCount: Model.TotalRows, autoSortAndPage: false);
}
@grid.GetHtml(columns: grid.Columns(
	grid.Column("Name", format: @<text>@Html.ActionLink(item.Name, 
	"Details", "Product", new { id = item.ProductId }, null)</text>),
	grid.Column("ListPrice", header: "List Price", 
	format: @<text>@item.ListPrice.ToString("0.00")</text>)
	)
)
</div>
```

#### HTMLページ内の一部をAjaxで更新する

- ViewのHTML内で部分更新する箇所にdiv idを指定する
- WebGrid作成時に、ajaxUpdateContainerIdにIDを指定する
- jqueryをincludeする 

```html
<script type="text/javascript" src="http://code.jquery.com/jquery-latest.js"></script>

<div id="grid">
@{
	var grid = new WebGrid<Product>(null, rowsPerPage: Model.PageSize, 
		defaultSort: "Name", ajaxUpdateContainerId: "grid");
	grid.Bind(Model.Products, autoSortAndPage: false, rowCount: Model.TotalRows);
}
@grid.GetHtml(columns: grid.Columns(
	grid.Column("Name", format: @<text>@Html.ActionLink(item.Name, 
	"Details", "Product", new { id = item.ProductId }, null)</text>),
	grid.Column("ListPrice", header: "List Price", 
	format: @<text>@item.ListPrice.ToString("0.00")</text>)
	)
)
</div>
```

### MSDN マガジン: データ ポイント - Entity Framework と ASP.NET MVC 3 によるサーバー側でのページ切り替え
https://msdn.microsoft.com/ja-jp/magazine/gg650669.aspx

#### サーバ側でページ処理する
- LINQのSkip()やTake()を使ってページを取り出す
- 事前にOrderBy()でソートしておく必要がある
- ViewBagで任意のパラメータをControllerからViewに渡せる。（全レコード数を渡しておくとページ処理に便利）

```csharp
public static PagedList<Customer> GetPagedCustomers(int skip, int take)
{
	using (var context = new AdventureWorksLTEntities())
	{
		var query = context.Customers.Include("SalesOrderHeaders")
		  .Where(c => c.SalesOrderHeaders.Any())
		  .OrderBy(c => c.CompanyName + c.LastName + c.FirstName);
		var customerCount = query.Count();
		var customers = query.Skip(skip).Take(take).ToList();
		return new PagedList<Customer>
		{
			Entities = customers, HasNext = (skip + 10 < customerCount), HasPrevious = (skip > 0)
		};
	}
}

public ActionResult Index(int? page)
{
	const int pageSize = 10;
	var customers=DataAccess.GetPagedCustomers((page ?? 0)*pageSize, pageSize);
	ViewBag.HasPrevious = DataAccess.HasPreviousCustomers;
	ViewBag.HasMore = DataAccess.HasMoreCustomers;
	ViewBag.CurrentPage = (page ?? 0);
	return View(customers);
}
```

```html
@{ if (ViewBag.HasPrevious)
	{ @Html.ActionLink("<<", "Index", new { page = (ViewBag.CurrentPage - 1) })	}
}
@{ if (ViewBag.HasMore)
	{ @Html.ActionLink(">>", "Index", new { page = (ViewBag.CurrentPage + 1) }) }
}
```

#### ASP.NET MVC WebGrid のページング(2)
http://itkaeru.blogspot.jp/2012/10/aspnet-mvc-razor-webgrid-2.html

- WebGridのコンストラクタで、sourceにnullを指定する。rowsPerPageに1ページあたりの行数を指定する。
- Bindメソッドでページの表示に必要な「データと全体の件数」をrowCountに渡し、autoSortAndPage を false にする
- Controllerの引数名は「page」にする。（ページ処理のGETパラメータとして使われる）

```csharp
public ActionResult Paging(int? page)
{
	return View( new PaginatedList<SchoolViewModel>( 
		getData() , (page != null ? (int)page - 1: 0) , 3 )
	);
}
```

```html
@{
    ViewBag.Title = "Paging";
    Layout = "~/Views/Shared/_Layout.cshtml";

    // WebGridオブジェクト生成
    var grid = new WebGrid(null, rowsPerPage: Model.PageSize);
    grid.Bind(Model, rowCount: Model.TotalCount, autoSortAndPage: false);
}
```
