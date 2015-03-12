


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
- 部分ビュー画面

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

