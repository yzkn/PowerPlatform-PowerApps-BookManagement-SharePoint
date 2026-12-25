# PowerPlatform-PowerApps-BookManagement-SharePoint

Power Apps キャンバスアプリと SharePoint で実装した蔵書管理アプリ

書籍を登録するアプリ `Admin` と、書籍のバーコードを読み取って貸出と返却を記録するアプリ `Checkout` があります。

| 書籍の登録 (`Admin`) | 登録済みの書籍を保存するとき | 貸出と返却 (`Checkout`) |
| --- | --- | --- |
| ![書籍の登録](Images/App01.png) | ![冊数を増やすか書誌を更新するかの選択](Images/admin-registered.png) | ![貸出と返却](Images/checkout.png) |

中央と右の画像は、見本のデータを表示する確認用のアプリで撮影しました。

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Books_1_1_0_0.zip](Solutions/Books_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [SharePointLists](SharePointLists) | リスト `Books`、`Histories`、`Settings` の定義 |
| [CustomConnectors/openBD](CustomConnectors/openBD) | カスタムコネクタの定義 |
| [openBD](openBD) | openBD の応答の例とスキーマ |
| [Solutions/Books_1_0_0_0.zip](Solutions/Books_1_0_0_0.zip)、[Apps](Apps) | 以前のバージョン |

ソリューション `Books` には、次のものが含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `Admin` | 書籍の登録。タブレット用 |
| アプリ | `Checkout` | 貸出と返却。スマートフォン用 |
| クラウドフロー | `InitializeSettings` | リスト `Settings` が空のとき、設定の初期値を作成する |
| カスタムコネクタ | `openBD` | [openBD](https://openbd.jp/) から書誌を取得する |
| 環境変数 | `SiteBooks`、`Books`、`Histories`、`Settings` | SharePoint のサイトとリスト |
| 環境変数 | `Books 管理者のメール アドレス` | フローの失敗を通知する宛先 |

### 接続とライセンス

| 接続 | 使用するもの | コネクタの種類 |
| --- | --- | --- |
| SharePoint | `Admin`、`Checkout`、`InitializeSettings` | 標準 |
| Office 365 Outlook | `InitializeSettings` | 標準 |
| openBD | `Admin` | カスタム |

カスタムコネクタを使用するため、`Admin` のユーザーには Power Apps Premium などのプレミアムライセンスが必要です。

## 導入

### 新しく導入する場合

1. SharePoint サイトに、[SharePointLists](SharePointLists) の CSV ファイルからリスト `Books`、`Histories`、`Settings` を作成します。
2. リスト `Histories` に参照列 `Book` がない場合は、追加します。参照先は、リスト `Books` のタイトルです。
3. [Solutions/Books_1_1_0_0.zip](Solutions/Books_1_1_0_0.zip) をインポートします。接続を選択し、環境変数に手順 1 のサイトとリストを指定します。
4. フローの失敗をメールで受け取る場合は、環境変数 `Books 管理者のメール アドレス` に宛先を指定します。
5. リスト `Settings` が空の場合は、フロー `InitializeSettings` をオンにして、1 回実行します。

### 以前のバージョンから更新する場合

1. リスト `Books` に、数値の列 `Copies` を追加します。既定値は `1` です。登録済みの書籍は、`Copies` が空のままで使用できます。
2. [Solutions/Books_1_1_0_0.zip](Solutions/Books_1_1_0_0.zip) をインポートします。
3. `Checkout` は、ソリューションに含まれる新しいアプリになります。ユーザーに共有し、以前の `Checkout` の使用を終了します。

## 使い方

### 書籍を登録する (`Admin`)

1. [Scan] でバーコードを読み取るか、ISBN を入力します。
2. [Acquire] を選択し、書誌を取得します。
3. [Save] を選択します。

同じ ISBN の書籍が登録済みの場合は、[冊数を 1 冊増やす] か [書誌を更新する] を選択します。保存に失敗した場合、入力した内容は画面に残ります。

### 貸出と返却を記録する (`Checkout`)

1. [スキャン] を選択し、書籍のバーコードを読み取ります。
2. [借りる / 返す] を選択します。

読み取った書籍には、次のどれかが表示されます。

| 表示 | 状態 | [借りる / 返す] を選択したときの処理 |
| --- | --- | --- |
| 借りる | 貸し出せる冊数が残っている | 貸出を記録する |
| 返す | 自分が借りている | 返却を記録する |
| 利用中 | すべての冊数をほかの人が借りている | 記録せず、借りている人の名前を表示する |

貸出と返却の状態は、[借りる / 返す] を選択した時点のデータで判定し直します。記録できなかった書籍は、一覧に残ります。

貸出中の記録が、アプリのデータ行の制限 (既定値は 500 件) を超えると、貸出と返却の状態を正しく判定できない場合があります。

## 設定

リスト `Settings` の値で、アプリの動作を変更できます。

| タイトル | 初期値 | 内容 |
| --- | --- | --- |
| `IsDebugMode` | `false` | `true` にすると、見本の ISBN を読み取る開発用のボタンを `Checkout` に表示する。`Admin` では、ISBN の初期値に見本を入力する |
| `IsMaintenanceMode` | `false` | 現在のバージョンでは使用しない |
| `AppVersion` | `0.0` | アプリ内の値と異なる場合に、開き直すよう案内する |

## フローが失敗した場合

環境変数 `Books 管理者のメール アドレス` に宛先を指定すると、失敗した実行の URL がメールで届きます。

`InitializeSettings` は、リスト `Settings` が空のときだけ初期値を作成します。途中で失敗した場合は、`Settings` の項目をすべて削除してから、もう一度実行してください。

## 以前のバージョンからの変更点

- 1.0.0.0 の `Checkout` は [Apps](Apps) にある単独のパッケージでした。1.1.0.0 では、ソリューションに含まれます。
- リスト `Books` に、冊数の列 `Copies` を追加しました。
- ほかの人がすべての冊数を借りている書籍は、貸出も返却も記録しないようにしました。
- フローの失敗を、メールで通知できるようにしました。

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
