### データベースマイグレーション手順
Code Firstでスキャフォールディング後に、フィールドを変更したときの修正方法  

#### Migrastionsフォルダを削除する  
以前に実行していた場合など残っているときがあるので削除する。  

#### Enable-Migrations を実行する  
パッケージマネージャコンソールを開く  
「ツール」-「NuGetパッケージマネージャ」-「パッケージマネージャコンソール」  
コンテキスト名も指定する。  
```
PM> Enable-Migrations -ContextTypeName app_name.Models.context_name -EnableAutomaticMigrations -Force
```
Migrastionsフォルダと、Configuration.csファイルが作られるので、Configuration.csファイルの中身を確認する。  
AutomaticMigrationsEnabled がTrueになっていることと、ContextKeyが指定されていることを確認する。
```
public Configuration()
{
    AutomaticMigrationsEnabled = true;
    ContextKey = "app_name.Models.context_name";
}
```

#### 一旦ビルドする  

#### add-migrationを実行する

適当な識別名を付けてadd-migrationを実行する
```
PM> add-migration 001
```
または
```
PM> add-migration 001 -Force
```

Migrationフォルダ内に「{timestamp}_001.cs」ファイルが出来る。  
コラム追加などの変更であれば、とくに変更する必要はない。  
DB変更が必要な場合は、ファイル内のUp/Down関数を編集する。  


#### データベースに反映する  

    PM> update-database

データベースマイグレーション | densan-labs.net  
http://densan-labs.net/tech/codefirst/migration.html

> Add-Migrationコマンドの発行に成功すると、Migrationsディレクトリ化に、作成日時 + _InitialModels.cs というファイルが生成される  
> マイグレーションクラスには、UpとDownという二つの関数が存在します。   
> Upにはこれから変更したいDBへの変更を書きます。Downは反対に、変更を取り消したい場合に利用します。  

ASP.NET MVC5実践ﾌﾟﾛｸﾞﾗﾐﾝｸﾞ - 山田祥寛 - Google ブックス  
https://books.google.co.jp/books?id=SAlTBgAAQBAJ&lpg=PA203&ots=l2VWEvAkog&dq=ASP.NET%20DB%20migration%20column%E5%90%8D%E5%A4%89%E6%9B%B4&hl=ja&pg=PA202#v=onepage&q&f=false

> マイグレーションファイルで利用できるメソッド例  
> AddColumn/DropColumn コラム追加／削除  
> AddPrimary/DropPrimary 主キー追加／削除  
> AlterColumn 列属性変更  
> CreateIndex/DropIndex インデックス作成／削除  
> CreateTable/DropTable テーブル作成／削除  
> MoveTable テーブル移動  
> RenameColumn コラム名変更  
> RenameTable テーブル名変更  
> Sql SQL命令発行  

特集：ASP.NET 4.5新機能概説（3）：ASP.NET MVCの新機能 (3/6) - ＠IT  
http://www.atmarkit.co.jp/ait/articles/1304/23/news056_3.html

Entity Framework 5の大きな機能の1つに、データベース・マイグレーションがある。この機能を使うと、コード・ファーストなデータベース・スキーマの移行を容易に行えるようになる。

例えばWebアプリをリリースした後に、データベースのテーブルにフィールドを追加する際に、マイグレーション用コードとパッケージ・マネージャ・コン ソールを利用して、モデル・クラスとデータベースのスキーマとの対応関係を保ちながらデータベースを移行できるようになる。

データベース・マイグレーションには、パッケージ・マネージャ・コンソール（ツール-NuGetパッケージマネージャの中）を使用し、以下のような手順で行う。

- データベース・マイグレーションを有効にする  
パッケージ・マネージャ・コンソールで、「Enable-Migrations」コマンドを実行すると、プロジェクト・フォルダに「Migrations」フォルダが作成され、この中に「Configuration.cs」ファイルが作成される  
複数のコンテキスト型が見つかると、ContextTypeNameを指定するようにエラーメッセージが出る。  
その場合、メッセージに従って、マイグレーションしたいコンテキスト型を選んでコマンドを実行する
- Add-Migrationコマンドで初期マイグレーション・ファイルを作成  
引数を指定しないと「Name:」と聞かれるが識別用なので適当に入力する。下記の例では「Initial」としている
例）最初にコードからテーブルを作成するために「Add-Migration Initial」コマンドでDbMigrationクラスを継承したクラスを生成する。実行するとMigrationsフォルダ以下に「タイム・スタンプ_Initial.cs」ファイルが作成される
- Update-Databaseコマンドでデータベースを更新
Update-Databaseコマンドを実行すると、先ほど作成したDbMigrationの継承クラスが作成した順に実行される（ファイル名の先頭に タイム・スタンプがあるのはこのためだ）。最初の状態では「タイム・スタンプ_Initial.cs」ファイルのみが実行され、初期状態のテーブルが作成 される。全てのDbMigration継承クラスが実行された後に、Configuration.csファイルのSeedメソッドが呼び出されるので、こ のメソッドにモデル・オブジェクトの登録処理を記述することで、該当するレコードがテーブルにインサートされる
- Add-Migrationコマンドでカラム追加／変更用マイグレーション・ファイルを作成
- 次に、カラムの追加などを行うためのマイグレーション・ファイルを作成する。例えばテーブルにAddressなどのカラムを追加するには、「Add- Migration AddAddressToPerson」のようにファイル名を見て何を行っているか分かりやすい名前を指定する
- このコマンドを実行するとInitialと同様にタイム・スタンプがプレフィックスとして付加されたファイルが作成される。そしてこのファイルにカラム追 加などの必要な処理を記述する。Configuration.csファイルにサンプル・データ登録処理を行っている場合には、こちらにも忘れずにプロパ ティを追加する
- Update-Databaseコマンドでデータベースを更新
- 再度Update-Databaseコマンドを実行すると、テーブルにカラム追加などの処理が行われる