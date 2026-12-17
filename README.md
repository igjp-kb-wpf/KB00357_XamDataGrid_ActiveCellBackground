# XamDataGrid – 選択セルの背景色を変更

XamDataGrid で、選択中 (アクティブ) のセルの背景色を変更するサンプルです。
`CellValuePresenter` を対象にした `Style` で、`BackgroundActive` プロパティに背景色 (LightGreen) を指定しています。
サンプルでは、セルが編集モードにならないよう、`FieldSettings` の `AllowEdit` を `False` にしています。

詳しい解説は、KB 記事「[XamDataGrid  – 選択セルの背景色を変更](https://kb.jp.infragistics.com/?p=357)」を参照してください。

## ポイント

- [MainWindow.xaml](Sample/Sample/MainWindow.xaml): `CellValuePresenter` の `BackgroundActive` を設定する `Style` と、`AllowEdit="False"` を宣言しています。データは `BindToSampleData="True"` によるサンプルデータです。

## 実行方法

Visual Studio でソリューション `Sample/Sample.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.DataPresenter.v19.1` など) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
