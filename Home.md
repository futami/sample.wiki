Welcome to the sample wiki!
Controller

	using System.Collections.Generic;
	using System.Linq;
	using System.Web;
	using System.Web.Mvc;

	namespace WebApplication1.Controllers
	{
	    public class HomeController : Controller
	    {
	        private static readonly int MaxCount = 100;
	        private static readonly int PageSize = 10;

	        // 引数にpageという名前のパラメータを受け取るようにする。
	        // WebGridのページ切り替えのリンクで押されたページ番号がくるっぽい
	        public ActionResult Index(int page = 1)
	        {
	            var current = page * PageSize;
	            if (current > MaxCount)
	            {
	                // ふつうはそれなりなページ返すほうがいいかな
	                throw new HttpException(400, "ページ範囲外です");
	            }

	            // 必要なデータだけつめてページに引き渡す
	            return View(new PagerViewModel
	            {
	                People = Enumerable
	                    .Range(current, PageSize)
	                    .Select(i => new Person { Name = "tanaka" + i, Age = i % 30 }),
	                MaxCount = MaxCount,
	                PageSize = PageSize,
	                CurrentPage = page
	            });
	        }

	    }

	    public class PagerViewModel
	    {
	        public IEnumerable<Person> People { get; set; }
	        public int MaxCount { get; set; }
	        public int CurrentPage { get; set; }
	        public int PageSize { get; set; }
	    }

	    public class Person
	    {
	        public string Name { get; set; }

	        public int Age { get; set; }
	    }
	}
