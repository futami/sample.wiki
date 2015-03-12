### MSDN マガジン: ASP.NET WebGrid - ASP.NET MVC で WebGrid を最大限に活用する
https://msdn.microsoft.com/ja-jp/magazine/hh288075.aspx


```csharp
public ActionResult List()
{
	IEnumerable<Product> model = _productService.GetProducts();
	return View(model);
}
```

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
	@grid.GetHtml()
</div>
var grid = new WebGrid(Model, columnNames: new[] {"Name", "ListPrice"});
@grid.GetHtml(columns: grid.Columns(
	grid.Column("Name"),
	grid.Column("ListPrice", header:"List Price")
	)
)
@grid.GetHtml(columns: grid.Columns(
	grid.Column("Name", format: @<text>@Html.ActionLink((string)item.Name,
	        "Details", "Product", new {id=item.ProductId}, null)</text>),
	grid.Column("ListPrice", header:"List Price", 
	         format: @<text>@item.ListPrice.ToString("0.00")</text>)
)
```

```csharp
public ActionResult List(int page = 1)
{
	const int pageSize = 5;
	int totalRecords;
	IEnumerable<Product> products = productService.GetProducts(
		out totalRecords, pageSize:pageSize, pageIndex:page-1
	);
	PagedProductsModel model = new PagedProductsModel
		{ PageSize= pageSize, PageNumber = page, Products = products, TotalRows = totalRecords };
	return View(model);
}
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

```csharp
public ActionResult List(int page = 1, string sort = "Name", string sortDir = "Ascending" )
{
	const int pageSize = 5;
	int totalRecords;
	IEnumerable<Product> products = _productService.GetProducts(
		out totalRecords, pageSize: pageSize, pageIndex: page - 1, sort: sort, sortOrder: GetSortDirection(sortDir)
	);
	PagedProductsModel model = new PagedProductsModel
		{ PageSize= pageSize, PageNumber = page, Products = products, TotalRows = totalRecords };
	return View(model);
}
```

```html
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

```csharp
public class PagedList<T>
{
	public bool HasNext { get; set; }
	public bool HasPrevious { get; set; }
	public List<T> Entities { get; set; }
}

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
@{
	var grid = new WebGrid(Model); 
}
<div id="customergrid">
	@grid.GetHtml(columns: grid.Columns(
		grid.Column(format: (item) => Html.ActionLink("Edit", "Edit", new { customerId = item.CustomerID })),
		grid.Column("CompanyName", "Company"), 
		grid.Column("FirstName", "First Name"),
		grid.Column("LastName", "Last Name")
	))
</div>
@{ if (ViewBag.HasPrevious)
	{ @Html.ActionLink("<<", "Index", new { page = (ViewBag.CurrentPage - 1) })	}
}
@{ if (ViewBag.HasMore)
	{ @Html.ActionLink(">>", "Index", new { page = (ViewBag.CurrentPage + 1) }) }
}
```
