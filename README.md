# pleasanter_devcontainer

## 概要
* Pleasanter のソースを DevContainer で実行する

GitHub - Pleasanter  
https://github.com/Implem/Implem.Pleasanter  

## 詳細

開発環境の構築手順  
https://github.com/Implem/Implem.Pleasanter/blob/main/CONTRIBUTING_JA.md  

### Node.jsのインストール

VOLTA  
https://volta.sh/  
手間いらずのJavaScriptツールマネージャー  
```
curl https://get.volta.sh | bash
```
```
export VOLTA_HOME="$HOME/.volta"
export PATH="$VOLTA_HOME/bin:$PATH"
```
```
volta install node@latest
```

### データベースの準備

```
Implem.Pleasanter_Rds_PostgreSQL_SaConnectionString=Server=localhost;Database=postgres;UID=postgres;PWD=postgres
Implem.Pleasanter_Rds_PostgreSQL_OwnerConnectionString=Server=localhost;Database=#ServiceName#;UID=#ServiceName#_Owner;PWD=postgres
Implem.Pleasanter_Rds_PostgreSQL_UserConnectionString=Server=localhost;Database=#ServiceName#;UID=#ServiceName#_User;PWD=postgres
```

### リポジトリのクローン

```
git clone --depth=1 https://github.com/Implem/Implem.Pleasanter
```
※全部クローンするとサイズが大きいし不要なので最新のみ取得

TODO: workspace が一つ上の projects フォルダになっている

### フロントエンド開発環境のインストール

```
cd ./Implem.Pleasanter/Implem.PleasanterFrontend/wwwroot
npm install
```

### ソースコードのビルド

```
dotnet build ./Implem.Pleasanter/Implem.Pleasanter.sln
```

Implem.TestAutomation.csproj が見つからないエラーが発生する  
→ Implem.Pleasanter.sln に記述されたパスはファイル名の先頭が大文字だが、実際のファイル名は先頭が小文字で `implem.TestAutomation.csproj` となっている  
→ Linux 環境では大文字小文字を区別するため当該エラーが発生する
→ 他のプロジェクトファイル名は先頭が大文字なので合わせて `implem.TestAutomation.csproj` を `Implem.TestAutomation.csproj` に修正する　
```
/workspaces/pleasanter_devcontainer/Implem.Pleasanter/Implem.TestAutomation/Implem.TestAutomation.csproj : error MSB4025: The project file could not be loaded. Could not find file '/workspaces/pleasanter_devcontainer/Implem.Pleasanter/Implem.TestAutomation/Implem.TestAutomation.csproj'.
```

### データベースの初期化

```
dotnet run --project ./Implem.Pleasanter/Implem.CodeDefiner/Implem.CodeDefiner.csproj --launch-profile "Implem.CodeDefiner_rds"
```

TODO: 以下が省略できるか確認

途中ライセンスで y/n の入力を求められる
→ Community Edition で問題ない場合は /y で入力を省略できる
```
<INFO> Configurator.OutputLicenseInfo: This edition is "Community Edition".
Type "y" (yes) if the license is correct, otherwise type "n" (no).
y
```

### プリザンターのデバッグ実行

```
dotnet run --project ./Implem.Pleasanter/Implem.Pleasanter
```

ID: `Administrator`
PW: `pleasanter`


TODO: Overriding HTTP_PORTS '8080' and HTTPS_PORTS 
TODO: Content root path
```
$ dotnet run --project ./Implem.Pleasanter/Implem.Pleasanter
warn: Microsoft.AspNetCore.Hosting.Diagnostics[15]
      Overriding HTTP_PORTS '8080' and HTTPS_PORTS ''. Binding to values defined by URLS instead 'http://localhost:59803/'.
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:59803
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /workspaces/pleasanter_devcontainer/Implem.Pleasanter/Implem.Pleasanter
```

### フロントエンドのデバッグ実行

TODO