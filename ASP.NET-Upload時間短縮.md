#### まとめ
- 一旦、DataTableに格納する
- 最後にSqlBulkCopyでDBへ書き出す
- DataColumnと、SqlBulkCopyの、列の割り当てはColumnMappingsで、列ごとに割り当てる
- DataTable内にnullがあるとエラーが出ることがある

#### 処理時間計測
- Upload  
毎回DB操作  
303kB 02:24

- Upload2  
DataTableを使った更新  
303kB 00:08  
4969kB 00:20  


#### SqlBulkCopy のスピードは 20 倍ぐらい早い | Moonmile Solutions Blog  
http://www.moonmile.net/blog/archives/2234

- DataTableにデータを格納する
- SqlConnectionでコネクションを作成、SqlBulkCopyを作って、DataTableを一気に書き込む

```csharp
public DataTable MakeDataTable()
{
    DataTable dt = new DataTable();
    dt.Columns.Add(new DataColumn("id", typeof(int)));
    dt.Columns.Add(new DataColumn("val", typeof(string)));
    string s = toMD5(DateTime.Now.ToString());
    for (int i = 0; i < _max; i++)
    {
        DataRow row = dt.NewRow();
        dt.Rows.Add(row);
        row["id"] = i;
        row["val"] = s;
        s = toMD5(s);
    }
    return dt;
}
public void setup()
{
    SqlConnection cn = new SqlConnection(CNSTR);
    SqlCommand cmd = new  SqlCommand("truncate table bulk0", cn);
    cn.Open();
    cmd.ExecuteNonQuery();
    cn.Close();
}
public void TestNormal()
{
    DataTable dt = _dt;

    SqlConnection cn = new SqlConnection(CNSTR);
    SqlBulkCopy bc = new SqlBulkCopy(cn);
    bc.DestinationTableName = "bulk0";
    cn.Open();
    bc.WriteToServer(dt);
    cn.Close();
}
```

Måns Tånneryd: Speeding up inserts using Linq-To-Sql - Part 1  
http://blog.tanneryd.com/2011/11/speeding-up-inserts-using-linq-to-sql.html

- DataTableとSQLデータベースのマッピングには、SqlBulkCopy.ColumnMappingsが使える

```csharp
public void BulkInsertAll(IEnumerable entities, String destinationTbl)
{
	entities = entities.ToArray();
	Type t = typeof(T);
	var properties = t.GetProperties(BindingFlags.DeclaredOnly | BindingFlags.Instance | BindingFlags.Public).Where(EventTypeFilter).ToArray();
	var table = new DataTable();
	foreach ( var property in properties )
	{
		...
		table.Columns.Add(new DataColumn(property.Name, propertyType));
	}
	foreach ( var entity in entities )
	{
		var row = properties.Select(property => GetPropertyValue(property.GetValue(entity, null))).ToArray();
		table.Rows.Add(row);
	}
	var sqlconn = new SqlConnection(_connString);
	sqlconn.Open();
	var bulkCopy = new SqlBulkCopy(sqlconn) { DestinationTableName = destinationTbl };
	foreach ( var col in properties )
	{
		bulkCopy.ColumnMappings.Add(col.Name, col.Name);
	}
	// bulkCopy.BatchSize = 200;
	bulkCopy.WriteToServer(table);
	sqlconn.Close();
}
```

基本　CSVファイルをDataTableに読み込んで表示する  
http://www.oborodukiyo.info/Forms/VS2008/F-ReadCSVToDataTable.aspx

c# - How to do a Bulk Insert -- Linq to Entities - Stack Overflow  
http://stackoverflow.com/questions/1609153/how-to-do-a-bulk-insert-linq-to-entities

RonnieOverbyGrabBag/BulkInserter.cs at master · ronnieoverby/RonnieOverbyGrabBag · GitHub  
https://github.com/ronnieoverby/RonnieOverbyGrabBag/blob/master/BulkInserter.cs

c# - bulk insert with linq-to-sql - Stack Overflow  
http://stackoverflow.com/questions/9220901/bulk-insert-with-linq-to-sql

Using SQL bulk copy with your LINQ-to-SQL datacontext - CodeProject  
http://www.codeproject.com/Tips/297582/Using-bulk-insert-with-your-linq-to-sql-datacontex


- Dictionaryを使ってMeasurementID有無を確認
- PartialViewで経過時間表示→これはうまく行っていない

MeasurementContoroller.cs
```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Upload(HttpPostedFileWrapper postedFile)
{
    DateTime start = DateTime.Now;

    // postedFile.SaveAs()でファイルに保存するか
    // postedFile.InputStreamでストリームから内容を読み出して何かをする
    if (postedFile != null && postedFile.ContentLength != 0)
    {
        var path = Server.MapPath("~/App_Data/uploads_") + postedFile.FileName;
        postedFile.SaveAs(path);

        StreamReader reader = new StreamReader(path, System.Text.Encoding.GetEncoding("shift_jis"));

        Dictionary<string, int> dic = new Dictionary<string, int>();

        var parse = new TextFieldParser(reader) { TextFieldType = FieldType.Delimited, Delimiters = new[] { "," } };
        while (!parse.EndOfData)
        {
            // parse records
            string[] row = parse.ReadFields();

            const int idxUUID = 1;
            const int idxDate = 2;
            const int idxTime = 3;
            const int idxDesc = 4;
            const int idxSerNum = 5;
            const int idxTemp = 6;
            const int idxSupply = 7;
            const int idxLane = 8;
            const int idxMeasCat = 9;
            const int idxMeasItem = 10;
            const int idxPrefix = 11;
            const int idxUnit = 12;
            const int idxValue = 13;

            // [0],UUID[1],Date[2],Time[3],Description[4],SerialNumber[5],TempCondition[6],SupplyCondition[7],
            // Lane[8],MeasurementCategory[9],MeasurementItem[10],Prefix[11],Unit[12],Value[13],Value2,Value3,Value4,Value5

            if (row[0] == "" || row[idxDate] == "") continue;

            int lane;
            if (!int.TryParse(row[idxLane].Substring(2), out lane))
            {
                lane = 0;
            }

            if (!dic.ContainsKey(row[idxUUID]))
            {
                // 登録されていなかったら、新たにmeasureamentを登録する
                Guid uuid = Guid.Empty;
                if (row[idxUUID] != "") uuid = Guid.Parse(row[idxUUID]);
                var meas = db.Measurements.Add(new Measurement
                {
                    Uuid = uuid,
                    StartDateTime = DateTime.Parse(row[idxDate] + " " + row[idxTime]),
                    Description = row[idxDesc],
                    SerialNumber = row[idxSerNum],
                    SupplyCondition = row[idxSupply],
                    TemperatureCondition = row[idxTemp],
                    MeasurementCategory = row[idxMeasCat]
                });
                db.SaveChanges();
                dic[row[idxUUID]] = meas.Id;
            }

            // measurementにrecord追加する

            if (row[idxPrefix] == "0") row[idxPrefix] = "";
            if (row[idxUnit] == "0") row[idxUnit] = "";

            var rec = db.Records.Add(new Record
            {
                LaneNumber = lane,
                MeasurementItem = row[idxMeasItem],
                //Value = value,
                Prefix = row[idxPrefix],
                Unit = row[idxUnit],
                //DataJson = data,
                MeasurementId = dic[row[idxUUID]]
            });

            double value;
            if (double.TryParse(row[idxValue], out value))
            {
                rec.Value = value;
            }
            else
            {
                rec.DataJson = row[idxValue];
            }

            db.SaveChanges();

        }
        reader.Close();
    }

    TimeSpan ts = DateTime.Now - start;
    return PartialView("_Upload", ts);

    //return RedirectToAction("UploadResult");
}
```

- アップロードファイルサイズ拡大
Web.config
```xml
<system.web>
<authentication mode="None" />
<compilation debug="true" targetFramework="4.5.1" />
<httpRuntime 
  targetFramework="4.5.1" 
  maxRequestLength="65535"
/>
</system.web>
```

