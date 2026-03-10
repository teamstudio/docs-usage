# Teamstudio Usage のインストール

## システム要件
Teamstudio Usage はワークステーションにインストールします。サーバーコンポーネントはありません。ただし、以下に説明するように各サーバーを適切に設定する必要があります。

## ワークステーション要件
Teamstudio Usage には 64bit 版 Windows が必要です。サポートするバージョンは

|製品|バージョン|
|---|---|
|Windows 10|1607 以降|
|Windows 11|すべてのバージョン|

サーバーをスキャンするためには、次も必要です。

* バージョン 8.5 以上の Notes クライアント（バージョン 10 以上を強く推奨）32bit / 64bit の Notes クライアントの両方に対応しています。
* スキャン対象のサーバーに必要なアクセス権を持つ Notes ID

## サーバー要件
### ACL
スキャン対象となる各サーバーについて、Teamstudio Usage で使用する ID は以下のデータベースに対して読者権限以上のアクセス権が必要です。

* catalog.nsf
* log.nsf
* names.nsf

### Activity Logging
Domino サーバーはデフォルトでは詳細な使用状況情報を収集しません。スキャン対象のすべてのサーバーに対して以下が必要です。

Activity Logging は Domino Directory データベースの *サーバー設定* 文書で有効化できます。Teamstudio Usage で必要な以下のアクティビティストリームを設定してください:

* Domino.Notes.Database
* Domino.AGENT
* Domino.HTTP

<figure markdown="1">
  ![Activity Logging](img/activitylogging.png)
</figure>

これらがすでに有効化されている場合、Usage の初回スキャン時に過去のログも取り込まれます。
有効化されていない場合は、有効化した時点以降のデータのみ取得できます。

## インストール

要件を満たすワークステーションを準備し、各サーバーを適切に設定したら、
最新バージョンの Teamstudio Usage を以下からダウンロードしてインストールします。 [jp.teamstudio.com](https://jp.teamstudio.com/downloads). インストール後、プログラムを起動してライセンス情報を入力してください。その後 [設定](configuration.md) に進みます。
