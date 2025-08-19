# CycleCloud サーバーの設定

## Azure CycleCloud 管理ポータルへのアクセス

一連の Azure リソースがデプロイされた後は、CycleCloud サーバーの設定を行います。
Azure CycleCloud サーバーは管理ポータルを提供していますので、Bation 経由で管理 VM にログインし、管理 VM からブラウザで Azure CycleCloud 管理ポータルにアクセスします。

Azure CycleCloud 管理ポータルにアクセスすると、以下のような画面が表示されます。

※CycleCloud VM に対して、システム割り当て済みマネージド ID を設定する必要がある。

![管理ポータル#1](/docs/images/ccadminportal01.png)

Azure CycleCloud 管理ポータルにアクセスすると、以下のような画面が表示されます。
ここでの入力項目は以下の通りです。

| 項目      | 説明                                                     | 入力値の例           |
| --------- | -------------------------------------------------------- | -------------------- |
| Site Name | サイト名 を作成します。 任意の名前をここで使用できます。 | Test CycleCloud Site |

![管理ポータル#2](/docs/images/ccadminportal02.png)

| 項目           | 設定内容         | 説明                                                                    | 入力値の例       |
| -------------- | ---------------- | ----------------------------------------------------------------------- | ---------------- |
| User UD        | 管理者アカウント | CycleCloud 管理ポータルの管理者アカウント名を設定します。               | cycleadmin       |
| Name           | 管理者の名前     | CycleCloud 管理ポータルの管理者の名前を設定します。                     | Satya Nadella    |
| Password       | パスワード       | CycleCloud 管理者ポータルにログインするときのパスワードを設定します。   | 任意のパスワード |
| Confirm        | パスワードの確認 | パスワードの確認をします。                                              | 任意のパスワード |
| SSH Public Key | SSH 公開鍵       | 展開されるクラスターなどに接続する際に利用する SSH 公開鍵を設定します。 | 以下参照         |

ssh-keygen 等のコマンドを使用して SSH 公開鍵を生成します。或いは、既存の SSH 公開鍵を使用することもできます。
ここでは、CycleCloud サーバー上で SSH 公開鍵を生成し、その内容をコピーして Azure CycleCloud 管理ポータルに貼り付けます。

```text
[cycleadmin@vm-cyclecloud .ssh]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/cycleadmin/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/cycleadmin/.ssh/id_rsa.
Your public key has been saved in /home/cycleadmin/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:12zOR8jv0UR+DNYx96YqeJgRpsjDOksbTXgJGputcPk cycleadmin@vm-cyclecloud
The key's randomart image is:
+---[RSA 3072]----+
|               o.|
|               .=|
|. .     o     o =|
| * * o o . + o B |
|= = O . S . * o =|
|.o * .   * + + o.|
|. = E   + o + + .|
| . =     . . o . |
|  o           .  |
+----[SHA256]-----+
```

上記の場合は、/home/cycleadmin/.ssh/id_rsa.pub として公開鍵が生成されています。

## サブスクリプションの設定

次に、利用するサブスクリプションの設定を行います。

![サブスクリプションの追加](images/addsubscription.png)

以下の項目を設定します。

| 設定項目          | 設定内容              | 説明                                                         |
| ----------------- | --------------------- | ------------------------------------------------------------ |
| Subscription Name | azure                 | ここで設定するサブスクリプションの名称を設定します。         |
| Set Default       | チェックを入れる      | この設定をデフォルトとして利用する場合はチェックを入れます。 |
| Cloud Environment | Azure Public Cloud    | 利用する Azure クラウド環境を選択します。                    |
| Managed Identity  | チェックを入れる      | マネージド ID を利用する場合はチェックを入れます。           |
| Subscription ID   | サブスクリプション ID | サブスクリプション ID が自動的に入力されています。           |

ここまで、設定したら「Validate Credentials」を押します。「Test succeeded」と表示されれば、設定が正しいことが確認できます。

![Credential確認](/docs/images/validatecredential.png)

引き続き以下の設定を行います。

| 設定項目          | 設定内容         | 説明                                                                                                                                                                                                                                                                                                                   |
| ----------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Default Location  | East US          | デフォルトのリージョンを設定します。                                                                                                                                                                                                                                                                                   |
| Resource Group    | rg-cc            | この CycleCloud サーバから展開されるクラスターのリソースグループを設定します。既存のリソースグループを選択することもできますが、<Create New Per Cluster>を選択すると展開されるクラスターごとにリソースグループが作成されます。                                                                                         |
| Storage Account   | ccsatoohta001    | クラスターの設定などを格納するためのストレージアカウントを設定します。既存のストレージアカウントを設定するか、新規で作成します。入力したストレージアカウント名が既存のストレージアカウントにない場合、新規に作成されます。新規作成する場合、ストレージアカウント名はユニークである必要がありますので、注意が必要です。 |
| Storage Container | cyclecloud       | ストレージアカウント内に格納するためのコンテナを作ります。                                                                                                                                                                                                                                                             |
| Marketplace Terms | チェックを入れる | Marketplace Terms を Accept する                                                                                                                                                                                                                                                                                       |

※Locker Identify を設定するために、マネージド ID を作成する必要がある。”ストレージ BLOB 閲覧者”の権限で作成。
https://learn.microsoft.com/ja-jp/azure/cyclecloud/how-to/managed-identities?view=cyclecloud-8#storage-locker-access

## CycleCloud CLI の設定

次に、CycleCloud CLI の設定を行います。

Azure CycleCloud のコマンドラインツール Azure CycleCloud CLI の設定をします。Azure CycleCloud CLI は CycleCloud サーバにインストールされています。また、CycleCloud 管理ポータルの右上のクエスチョンマークを押し、Azure CycleCloud CLI をダウンロードして任意のマシンへインストールすることができます。

![](images/2024-04-11-14-51-23.png)

ここでは、CycleCloud サーバにインストールされている Azure CycleCloud CLI の設定をしていきます。
まず、CycleCloud サーバへ SSH で接続します。Azure Portal で CycleCloud サーバをデプロイした際に設定したユーザ名/パスワードを使用します。

※ ssh cycleadmin@{IP Address}

![](images/2024-04-11-14-51-34.png)

以下のコマンドで CycleCloud CLI のバージョンを確認することができます。(CycleCloud サーバには、すでに CycleCloud CLI がインストール済みです。)

```bash
[cycleadmin@vm-cyclecloud ~]$ cyclecloud --version
CycleCloud 8.6.1-3248
```

まず、”cyclecloud initialize”コマンドで初期化します。以下の設定をします。
設定項目 | 設定内容 | 説明
-----|------|---
CycleServer URL | https://vm-cyclecloud |仮想ネットワーク内からのアクセスのため、https://vm-cyclecloud を指定します。
CycleServer username | 管理者ユーザ名 | CycleCloud のポータルへ初回アクセス時に指定した vm-cycleadmin の管理者ユーザ名を指定します。
CycleServer password | 管理者ユーザのパスワード | CycleCloud のポータルへ初回アクセス時に指定した vm-cycleadmin の管理者ユーザのパスワードを指定します。

```bash
cyclecloud initialize
```

実行例

```bash
[cycleadmin@vm-cyclecloud ~]$ cyclecloud initialize
CycleServer URL: [http://localhost] https://vm-cyclecloud
Detected untrusted certificate.  Allow?: [yes] yes
CycleServer username: [cycleadmin]
CycleServer password:

Generating CycleServer key...
Initial account already exists, skipping initial account creation.
CycleCloud configuration stored in /home/cycleadmin/.cycle/config.ini
```

次に、以下のコマンドでロッカー(CyclecCloud の設定などを保存するためのストレージアカウント)が表示できるかを確認します。

```bash
 cyclecloud locker list
```

実行例

```bash
[cycleadmin@vm-cyclecloud ~]$ cyclecloud locker list
azure-storage (az://ccsatoohta001/cyclecloud)
```
