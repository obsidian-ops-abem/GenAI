---
doc_id: GEN-RAW-131
title: Amazon Aurora PostgreSQLのデータベースブランチング機能を利用してPRごとの検証環境を作成する - 電通総研 テックブログ
aliases:
- GEN-RAW-131
domain: DEV
doc_type: raw-source
status: raw-pending
rev: '1.0'
source: https://tech.dentsusoken.com/entry/aurora-postgresql-pr-preview
published: 2026-12-10
created: 2026-12-12
original_filename: Amazon Aurora PostgreSQLのデータベースブランチング機能を利用してPRごとの検証環境を作成する - 電通総研 テックブログ.md
description: クロスイノベーション本部リーディングエッジテクノロジーセンターの宮原です。 本記事は電通総研 Advent Calendar 2026 8日目の記事です。 昨日は大岡さんのAWS re:Invent 2026に行ってきました！の記事でした。ぜひこちらの記事もご覧ください。 本記事も昨日に引き続き、AWS re:Inventに関連するブログ記事になります。 先週、AWS re:Inventがラスベガスで開催され、さまざまなサービスのアップデートがありました！本記事ではアップデートの中でも、Amazon Aurora PostgreSQLのデータベースブランチング機能を取り上げます！ こちらの機能…
tags:
- clippings
- raw-source
---
共通CSS

共通JS

[![電通総研テックブログ](https://uploads.cms.st-hatena.com/6802418398535955736/5722403995206058130 "電通総研テックブログ")](https://tech.dentsusoken.com/)

クロスイノベーション本部リーディングエッジテクノロジーセンターの宮原です。  
本記事は [電通総研 Advent Calendar 2026](https://adventar.org/calendars/13043) 8日目の記事です。  
昨日は大岡さんの [AWS re:Invent 2026に行ってきました！](https://tech.dentsusoken.com/entry/aws-reinvent-2026-report) の記事でした。ぜひこちらの記事もご覧ください。

本記事も昨日に引き続き、AWS re:Inventに関連するブログ記事になります。  
先週、AWS re:Inventがラスベガスで開催され、さまざまなサービスのアップデートがありました！本記事ではアップデートの中でも、 [Amazon Aurora PostgreSQLのデータベースブランチング機能](https://aws.amazon.com/jp/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) を取り上げます！

こちらの機能は特定のデータベースのデータを元に、独立した検証用のデータベース（データベースブランチ）を用意できる便利な機能になっております。  
ドキュメントにも記載がありますが、GitHubのPRごとに検証用の環境を用意するようなユースケースが想定されています。

今回は想定ユースケース通り、データベースブランチング機能を利用して、GitHubのPRごとの検証用環境を構築し、機能の検証を実施してみました。

## データベースブランチング機能について

まずは機能の概要についてです。冒頭に記載したように、こちらの機能を利用することでAmazon Aurora PostgreSQLクラスターのデータを元に、独立した検証用のデータベースを作成することができます。

[ドキュメント](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html) に記載がある通り、以下の特徴があります。

- コピーオンライト
	- データベースブランチ作成時にはデータコピーは行われず、書き込み発生時にデータがコピーされるため、ブランチを高速に作成可能
- サーバーレス実行
	- ブランチは常にAurora Serverless環境にて実行され、アイドル時はゼロスケール
- 占有エンドポイント
	- 読み込み書き込みが可能な占有エンドポイントが作成される
- セキュリティ設定の継承
	- ブランチは親クラスターの暗号化、データベースユーザー、データベースロールなどセキュリティの設定事項を継承
- TTL
	- 1時間から90日の間でTTLの設定が可能で、TTLを超えると自動でデータベースブランチは削除される
- ブランチオブブランチ
	- 作成されたブランチからさらにブランチを作成可能
- クラスターごとのブランチ数
	- クラスターごとにブランチは課金設定済みのアカウントで最大50個まで作成可能（無料プランのアカウントは10個）

次に利用にあたっての前提条件についてです。今回のデータベースブランチング機能については以下の前提があります。

- プレビューリリース
- Aurora PostgreSQL version 17以上が必須
- US East (Ohio), Europe (Frankfurt), Asia Pacific (Mumbai)リージョンでのみ利用可能

東京リージョンではまだ利用できないため、今回の検証ではUS East (Ohio)リージョンを使用して進めていきます。

## 想定するアーキテクチャ

今回は以下のようなアーキテクチャを構築していきます。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103333.png)

ALBとECS、およびAurora Serverless v2を利用したWebアプリケーションの構成です。  
ALBについては共通で利用し、ECSは常設用の環境（以下、メイン環境）と、PRごとの検証用の環境（以下、PR環境）をそれぞれ用意します。  
データベースはメイン環境がAurora Serverless v2のクラスターを、PR環境がそのデータベースブランチを使う構成になっています。

今回はパスベースで各環境にルーティングするように設定しており、URLパスのプレフィックスが`/main/*`であればメイン環境、`/pr-N/*`のパスであればPR環境にルーティングされるようにALBのリスナールールを設定していきます。

PR環境のECSとデータベースブランチはPRごとに動的に作成される想定です。PR環境のデータベースブランチに対して、PRで修正のあったDBマイグレーションについても実行する想定です。

データベースはプライベートサブネットにあるため、VPC内のEC2をGitHub Actionsのセルフホステッドランナーとして用意し、EC2上で各種AWSリソースの追加、DBマイグレーションを実施するようにします。

サンプルのWebアプリケーションはBun+TanStack Start+Reactで構築しました。インフラリソースの作成にはAWS CDK、データベースのマイグレーションにはpsqldefを利用しています。

今回の検証の中で利用した各ライブラリのバージョンは以下になります。

- Bun 1.4.5
- Node.js 26.14.0
- TypeScript 7.0.2
- TanStack Start 1.170.1
- React 19.3.1
- AWS CDK 2.278.0
- AWS CLI 2.43.3
- psqldef 3.11.31
- Aurora PostgreSQL 17.9（Aurora Serverless v2）

## PR環境の構築

今回はPR作成時に実行されるGitHub Actionsの処理の中でデータベースブランチの作成、マイグレーションの実行、追加のAWSリソースの作成、更新を実施していきます。  
まずは肝心のデータベースブランチの作成です。以下のコマンドをGitHub Actionsで実行していきます。

データベースブランチを作成するために、データのコピー元となるデータベースクラスターとブランチ名、TTL、スケーリングのオプションを指定します。

```sh
aws rds create-branch \
  --branch-name "$name" \
  --source-db-cluster-identifier "$cluster" \
  --ttl-seconds $((14 * 24 * 60 * 60)) \
  --scaling-configuration MaxCapacity=2,SecondsUntilAutoPause=300
```

今回はデータベースブランチの起動まで処理を待機するように以下のコマンドをさらに実行しています。

```sh
while true; do
  status=$(aws rds describe-branches \
    --db-cluster-identifier "$cluster" \
    --query "Branches[?BranchName=='$name'].Status" \
    --output text)

  if [ "$status" = available ]; then
    break
  fi
  if [ -n "$status" ] && [ "$status" != creating ]; then
    echo "ブランチ $name が $status の状態です" >&2
    exit 1
  fi
  echo "利用可能になるのを待っています"
  sleep 10
done

branch=$(aws rds describe-branches \
  --db-cluster-identifier "$cluster" \
  --branch-name "$name" \
  --query "Branches[0].[Endpoint,BranchResourceId,BranchExpiryTime]" \
  --output text)
read -r host resource_id expires_at <<<"$branch"

echo "エンドポイント: $host"
echo "リソース ID: $resource_id"
echo "有効期限: $expires_at"
```

データベースブランチが利用可能な状態になったらデータベースブランチのホスト名などの情報を取得します。

今回はホスト名とリソースIDを取得し、後続の処理で利用します（ホスト名はコンテナの環境変数DB\_HOSTに設定し、リソースIDはIAMの許可ポリシーの設定で利用します）。  
また、今回何度かデータベースブランチを作成してみましたが、起動までの待機時間は100秒から120秒程度でした。

次に以下のpsqldefコマンドでマイグレーションを実行します。  
ホスト名には先ほど取得したデータベースブランチのホスト名を利用します。  
（パスワードを省略していますが、処理の中で事前にPGPASSWORDの環境変数を設定しています）

```sh
psqldef "$database" --apply \
  --host "$host" \
  --port "$port" \
  --user "$user" \
  --file "$schema_file"
```

さらに、以下のAWS CDKのスタックをデプロイし、AWSリソースの追加、変更を行います。

```typescript
export interface AppStackProps extends StackProps {
  readonly shared: SharedStack;
  readonly envName: string;
  readonly priority: number;
  readonly database: {
    readonly host: string;
    readonly resourceId: string;
  };
}

export class AppStack extends Stack {
  constructor(scope: Construct, id: string, props: AppStackProps) {
    super(scope, id, props);
    const { shared, envName, database } = props;
    const basePath = `/${envName}`;

    const importSecurityGroup = (name: string, source: ec2.ISecurityGroup) =>
      ec2.SecurityGroup.fromSecurityGroupId(this, name, source.securityGroupId, {
        mutable: false,
      });
    const appSecurityGroup = importSecurityGroup("AppSecurityGroup", shared.appSecurityGroup);
    const listener = elbv2.ApplicationListener.fromApplicationListenerAttributes(this, "Listener", {
      listenerArn: shared.listener.listenerArn,
      securityGroup: importSecurityGroup("AlbSecurityGroup", shared.albSecurityGroup),
    });

    const taskDefinition = new ecs.FargateTaskDefinition(this, "TaskDefinition", {
      cpu: 256,
      memoryLimitMiB: 512,
      runtimePlatform: {
        cpuArchitecture: ecs.CpuArchitecture.ARM64,
        operatingSystemFamily: ecs.OperatingSystemFamily.LINUX,
      },
    });
    taskDefinition.addToTaskRolePolicy(
      new iam.PolicyStatement({
        actions: ["rds-db:connect"],
        resources: [
          `arn:aws:rds-db:${this.region}:${this.account}:dbuser:${database.resourceId}/${DB_APP_USER}`,
        ],
      }),
    );
    taskDefinition.addContainer("app", {
      image: ecs.ContainerImage.fromAsset(path.join(import.meta.dirname, "../../app"), {
        platform: ecrAssets.Platform.LINUX_ARM64,
        buildArgs: { BASE_PATH: basePath },
      }),
      portMappings: [{ containerPort: APP_PORT }],
      environment: {
        ENV_NAME: envName,
        PORT: String(APP_PORT),
        AWS_REGION: this.region,
        DB_HOST: database.host,
        DB_PORT: String(DB_PORT),
        DB_NAME,
        DB_USER: DB_APP_USER,
      },
      logging: ecs.LogDrivers.awsLogs({
        streamPrefix: "app",
        logGroup: new logs.LogGroup(this, "LogGroup", {
          retention: logs.RetentionDays.ONE_WEEK,
          removalPolicy: RemovalPolicy.DESTROY,
        }),
      }),
    });

    const service = new ecs.FargateService(this, "Service", {
      cluster: shared.ecsCluster,
      taskDefinition,
      desiredCount: 1,
      assignPublicIp: false,
      vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
      securityGroups: [appSecurityGroup],
      minHealthyPercent: 100,
      maxHealthyPercent: 200,
      circuitBreaker: { rollback: true },
    });

    const targetGroup = new elbv2.ApplicationTargetGroup(this, "TargetGroup", {
      vpc: shared.vpc,
      port: APP_PORT,
      protocol: elbv2.ApplicationProtocol.HTTP,
      targets: [service],
      healthCheck: {
        path: `${basePath}/healthz`,
        interval: Duration.seconds(10),
        timeout: Duration.seconds(5),
        healthyThresholdCount: 2,
      },
      deregistrationDelay: Duration.seconds(10),
    });

    const rule = new elbv2.ApplicationListenerRule(this, "Rule", {
      listener,
      priority: props.priority,
      conditions: [elbv2.ListenerCondition.pathPatterns([basePath, `${basePath}/*`])],
      action: elbv2.ListenerAction.forward([targetGroup]),
    });
    service.node.addDependency(rule);
  }
}
```

このスタックでは以下のことを実施しています。

- 検証用のECSサービスの追加
- 検証用のタスク定義を作成し、ECSサービスに紐付け
- ECSタスクからデータベースブランチに対してIAM認証で接続できるようにタスクロールに許可ポリシーを追加
- 検証用のECSサービスにルーティングするための検証用ターゲットグループを作成
- 共通のALBに`/pr-N/*`のパスに対して、検証用ターゲットグループにルーティングするようにリスナールールを追加

スタックをデプロイすることで、共通のALBが`/pr-N/*`のパスに対してPR環境にルーティングするようになります。  
これにてPR環境の作成については完了です。

GitHub ActionsでPR環境が作成されたらPRコメントに環境のURLを投稿するようにしています。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103338.png)

## 検証

以降は、この構成の動作確認と、データベースブランチングの機能を検証していきます。  
今回は以下の項目を検証していきます。

- データベースブランチ作成時点のメイン環境のデータがデータベースブランチに反映されていること
- データベースブランチに適用したマイグレーションが、メイン環境に反映されないこと
- データベースブランチへのデータ書き込み、更新がメイン環境に反映されないこと

簡単なTODOアプリとデータベースを利用してこちらの機能を検証します。  
検証の手順は以下になります。

1. メイン環境を用意し、データの登録を行う
2. スキーマ変更を含むPRを作成し、PR環境にメイン環境のデータが引き継がれていること、マイグレーションがメイン環境に影響していないことを確認する
3. PR環境でデータを更新し、メイン環境に反映されていないことを確認する

## ステップ1

まずはメイン環境を用意していきます。今回は以下のようなTODOアプリを利用して検証を進めていきます。  
ECSにデプロイされたTODOアプリの画面を開き、検証用のデータを登録します。

今回利用したデータベースのスキーマは以下になります。

```sql
CREATE TABLE todos (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title text NOT NULL,
    done boolean NOT NULL DEFAULT false,
    created_at timestamptz NOT NULL DEFAULT now()
);
```

初期データとしてタスクAからタスクEまでのTODOを用意し、タスクAとタスクBを完了済みに設定しておきます。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103344.png)

## ステップ2

次はスキーマ変更と画面の変更を加えたPRを作成し、GitHub Actions経由でPR環境を作成します。  
今回はdue\_dateをスキーマに追加する変更を加え、マイグレーションをデータベースブランチに適用していきます。

スキーマは以下になります。

```sql
CREATE TABLE todos (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title text NOT NULL,
    done boolean NOT NULL DEFAULT false,
    created_at timestamptz NOT NULL DEFAULT now(),
    due_date date
);
```

適用されるマイグレーションは以下になります。

```sql
-- Apply --
BEGIN;
ALTER TABLE "public"."todos" ADD COLUMN "due_date" date;
COMMIT;
```

PRを作成するとセルフホステッドランナー上でワークフローが実行され、データベースブランチの作成、データベースのマイグレーション実行、AWSリソースの追加、変更が行われます。

実際にPR環境で表示された画面は以下になります。  
PR環境であることがわかるように今回は画面にPR番号を表示するようにしています。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103350.png)

スキーマ変更と同時に画面の変更も加えており、各タスクに期限が表示されるようになっています（未設定のものは期限なし）。  
また、PR環境にもタスクAからタスクEまであり、タスクAとタスクBが完了済みで表示されています。  
このことから、メイン環境のデータがPR環境にも引き継がれていることが確認できます。

この時点でのメイン環境を見てみます。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103357.png)

メイン環境にはマイグレーションと画面の変更が反映されておらず、初期状態のままです。  
このことからPR環境にマイグレーションを当ててもメイン環境には影響しないことがわかります。

## ステップ3

次にPR環境にて、データの更新を行っていきます。  
タスクCを完了済みに、タスクEを削除、タスクFを作成し、期限を設定します。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103402.png)

PR環境で書き込みを実施した後にメイン環境を確認します。

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103408.png)

メイン環境については引き続き初期状態のままで、PR環境のデータ更新がメイン環境に影響していないことを確認できました。

## 検証結果

メイン環境とPR環境を用意し、PR環境にてマイグレーションとデータの更新を行ってみました。  
結果としては、メイン環境のデータはPR環境に引き継がれ、適用したマイグレーションやデータの更新がメイン環境には反映されないことを確認できました。

また、今回の実行では、データベースブランチを作成してから利用可能になるまでの時間は100秒から120秒程度でした。  
独立した環境が作成できることを考えるとある程度現実的な速度でデータベースブランチ、PR環境が作成できると感じました。

## まとめ

今回はAWS re:Inventで発表された、データベースブランチング機能を検証してみました。  
検証結果でも記載したとおり、データを引き継いだ独立した環境がある程度の実行時間で起動でき、PRごとの検証環境を作成することができました。

コーディングエージェントが作成したPRごとにPR環境が作成され、さらにエージェントがplaywright-cliなどでPR環境を動作確認・検証できるようになると開発の自動化もさらに進んでいきそうだと感じました。  
とても便利な機能なので、実際の開発にも導入していければと思います。

明日の電通総研 Advent Calendar 2026 9日目の塩澤さんの記事もぜひご覧ください！

私たちは一緒に働いてくれる仲間を募集しています！

[電通総研 キャリア採用サイト](https://www.career.dentsusoken.com/) [電通総研 新卒採用サイト](https://www.dentsusoken.com/saiyo/)

## このメディアについて

[![電通総研](https://uploads.cms.st-hatena.com/14945776032038674659/5722403995184210199 "電通総研")](https://tech.dentsusoken.com/about)

電通総研（旧ISID）で働くエンジニアによるテックブログです。AI・クラウド・セキュリティといった技術ナレッジはもちろん、開発の舞台裏やチームの働き方まで、現場の声をそのままお届けします。

### フォローして更新通知を受け取ろう

[![](https://uploads.cms.st-hatena.com/6802418398310686351/6802418398487870281)](https://x.com/dentsusoken)

## 最新記事

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261211/20261211094354.png)

### Linuxのgit logを分析してみた

金融IT本部のシオザワです。 12月11日のアドベントカレンダーの記事です。よろしくお願いします。 さて今回は、Linuxのコミット履歴を分析してみました。 どんなコミットがあるのかなと気になったのでやってみました。 目次 分析の対象 / データの集め方 分析1：コミットの分類とか推移を見てみる 分析2：コミットの日時とか 分析3：AIの関与 分析4：その他 おわりに 分析の対象 / データの集め…

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261209/20261209103333.png)

### Amazon Aurora PostgreSQLのデータベースブランチング機能を利用してPRごとの検証環境を作成する

クロスイノベーション本部リーディングエッジテクノロジーセンターの宮原です。 本記事は電通総研 Advent Calendar 2026 8日目の記事です。 昨日は大岡さんのAWS re:Invent 2026に行ってきました！の記事でした。ぜひこちらの記事もご覧ください。 本記事も昨日に引き続き、AWS re:Inventに関連するブログ記事になります。 先週、AWS re:Inventがラスベガ…

![](https://cdn.user.blog.st-hatena.com/default_entry_og_image/158529656/1704872217353595)

### AWS re:Invent 2026に行ってきました！

クロスイノベーション本部リーディングエッジテクノロジーセンター、2026 Japan AWS Jr. Championsの大岡叡です。本記事は電通総研 Advent Calendar 2026 7日目の記事です。 6日目の北涼太さんの記事もぜひご覧ください！ ラスベガスで開催された AWS re:Invent 2026 に、2026年11月30日から12月3日にかけて参加してきました。本記事では、…

![](https://cdn-ak.f.st-hatena.com/images/fotolife/d/dentsusoken/20261126/20261126152507.jpg)

### 少量の実機データで VLA はどこまで汎化するのか - Isaac Sim 増幅 × SmolVLA を実機で検証・評価してみた

こんにちは。XI本部の北涼太です。 本記事は電通総研 Advent Calendar 2026 6日目の記事です。 普段は、生成AIを用いた各種PoC構築や、フィジカルAI（ロボット×AI）領域の研究開発を担当しています。 今回は、Isaac SimとIsaac Lab Mimicでロボットの教師データを合成し、そのデータを使ったsim-to-realに取り組んだのでその内容を紹介します。 背景 …

![](https://media.shodousercontents.com/task_images/983/6c7f5bba-cb5a-4c5b-839a-17b561ef36b7.png)

### RigとCandleで作る完全ローカルAIエージェント

こんにちは。電通総研の金融IT本部（兼XI本部）の上野です。本記事は電通総研 Advent Calendar 2026 5日目の記事です。 最近の一番のニュースは、Amazon S3 Vectors がベクトル検索と全文検索を組み合わせたハイブリッド検索のサポートを開始したことです。これまで検索性に難のあった法令などの検索も、S3 単体で完結させられるかもしれません。 さて、本日は Rust 製の…

## 人気記事

## リンク

[![電通総研コーポレートサイト](https://uploads.cms.st-hatena.com/14945776032038674659/5722403995185997118 "電通総研コーポレートサイト")](https://www.dentsusoken.com/)

[![AIトランスフォーメーションセンター](https://uploads.cms.st-hatena.com/14945776032038674659/5722403995185997032 "AIトランスフォーメーションセンター")](https://aitc.dentsusoken.com/column/)

[![顧客接点DXソリューション](https://uploads.cms.st-hatena.com/14945776032038674659/5722403995185997096 "顧客接点DXソリューション")](https://crm.dentsusoken.com/)

[![ソシエテ with 電通総研](https://uploads.cms.st-hatena.com/14945776032038674659/5722403995185997156 "ソシエテ with 電通総研")](https://societe.dentsusoken.com/)

## アドベントカレンダー

## カテゴリー

カテゴリーが入ります

- [2025 Japan AWS Jr. Champions](https://tech.dentsusoken.com/archive/category/2025%20Japan%20AWS%20Jr.%20Champions)
- [25卒AWS勉強会](https://tech.dentsusoken.com/archive/category/25%E5%8D%92AWS%E5%8B%89%E5%BC%B7%E4%BC%9A)
- [25卒技術会](https://tech.dentsusoken.com/archive/category/25%E5%8D%92%E6%8A%80%E8%A1%93%E4%BC%9A)
- [3DCG](https://tech.dentsusoken.com/archive/category/3DCG)
- [AgenticCommerce](https://tech.dentsusoken.com/archive/category/AgenticCommerce)
- [AI](https://tech.dentsusoken.com/archive/category/AI)
- [AIエージェント](https://tech.dentsusoken.com/archive/category/AI%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88)
- [AI・機械学習](https://tech.dentsusoken.com/archive/category/AI%E3%83%BB%E6%A9%9F%E6%A2%B0%E5%AD%A6%E7%BF%92)
- [Amazon Q](https://tech.dentsusoken.com/archive/category/Amazon%20Q)
- [API Gateway](https://tech.dentsusoken.com/archive/category/API%20Gateway)
- [AWS](https://tech.dentsusoken.com/archive/category/AWS)
- [Azure](https://tech.dentsusoken.com/archive/category/Azure)
- [Backlog](https://tech.dentsusoken.com/archive/category/Backlog)
- [Benchmark](https://tech.dentsusoken.com/archive/category/Benchmark)
- [Blender](https://tech.dentsusoken.com/archive/category/Blender)
- [CAD](https://tech.dentsusoken.com/archive/category/CAD)
- [CAE](https://tech.dentsusoken.com/archive/category/CAE)
- [CDK](https://tech.dentsusoken.com/archive/category/CDK)
- [ChatGPT](https://tech.dentsusoken.com/archive/category/ChatGPT)
- [CI/CD](https://tech.dentsusoken.com/archive/category/CI%2FCD)
- [CIVILIOS](https://tech.dentsusoken.com/archive/category/CIVILIOS)
- [Claude Code](https://tech.dentsusoken.com/archive/category/Claude%20Code)
- [Codex](https://tech.dentsusoken.com/archive/category/Codex)
- [CompTIA](https://tech.dentsusoken.com/archive/category/CompTIA)
- [Copilot Studio](https://tech.dentsusoken.com/archive/category/Copilot%20Studio)
- [Databricks](https://tech.dentsusoken.com/archive/category/Databricks)
- [Datadog](https://tech.dentsusoken.com/archive/category/Datadog)
- [DB](https://tech.dentsusoken.com/archive/category/DB)
- [EM](https://tech.dentsusoken.com/archive/category/EM)
- [ERP](https://tech.dentsusoken.com/archive/category/ERP)
- [FlutterFlow](https://tech.dentsusoken.com/archive/category/FlutterFlow)
- [Gemini CLI](https://tech.dentsusoken.com/archive/category/Gemini%20CLI)
- [git](https://tech.dentsusoken.com/archive/category/git)
- [GitHub](https://tech.dentsusoken.com/archive/category/GitHub)
- [GitHub Codespace](https://tech.dentsusoken.com/archive/category/GitHub%20Codespace)
- [GitHub Copilot](https://tech.dentsusoken.com/archive/category/GitHub%20Copilot)
- [GitHub Universe](https://tech.dentsusoken.com/archive/category/GitHub%20Universe)
- [go](https://tech.dentsusoken.com/archive/category/go)
- [Google Cloud](https://tech.dentsusoken.com/archive/category/Google%20Cloud)
- [Google Workspace](https://tech.dentsusoken.com/archive/category/Google%20Workspace)
- [gRPC](https://tech.dentsusoken.com/archive/category/gRPC)
- [HCM事業部](https://tech.dentsusoken.com/archive/category/HCM%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [HCM本部](https://tech.dentsusoken.com/archive/category/HCM%E6%9C%AC%E9%83%A8)
- [Houdini](https://tech.dentsusoken.com/archive/category/Houdini)
- [HPC](https://tech.dentsusoken.com/archive/category/HPC)
- [ISC2](https://tech.dentsusoken.com/archive/category/ISC2)
- [Jakarta EE](https://tech.dentsusoken.com/archive/category/Jakarta%20EE)
- [JBang](https://tech.dentsusoken.com/archive/category/JBang)
- [Jira](https://tech.dentsusoken.com/archive/category/Jira)
- [Kong](https://tech.dentsusoken.com/archive/category/Kong)
- [Kubernetes](https://tech.dentsusoken.com/archive/category/Kubernetes)
- [Leaflet](https://tech.dentsusoken.com/archive/category/Leaflet)
- [Lerobot](https://tech.dentsusoken.com/archive/category/Lerobot)
- [Looker](https://tech.dentsusoken.com/archive/category/Looker)
- [MBD](https://tech.dentsusoken.com/archive/category/MBD)
- [MBSE](https://tech.dentsusoken.com/archive/category/MBSE)
- [MCPサーバ](https://tech.dentsusoken.com/archive/category/MCP%E3%82%B5%E3%83%BC%E3%83%90)
- [MetaHuman](https://tech.dentsusoken.com/archive/category/MetaHuman)
- [OIDC](https://tech.dentsusoken.com/archive/category/OIDC)
- [OpenAI](https://tech.dentsusoken.com/archive/category/OpenAI)
- [OSI参照モデル](https://tech.dentsusoken.com/archive/category/OSI%E5%8F%82%E7%85%A7%E3%83%A2%E3%83%87%E3%83%AB)
- [Pandas](https://tech.dentsusoken.com/archive/category/Pandas)
- [Photoshop](https://tech.dentsusoken.com/archive/category/Photoshop)
- [Power Automate](https://tech.dentsusoken.com/archive/category/Power%20Automate)
- [re:Invent](https://tech.dentsusoken.com/archive/category/re%3AInvent)
- [React](https://tech.dentsusoken.com/archive/category/React)
- [Reality Capture](https://tech.dentsusoken.com/archive/category/Reality%20Capture)
- [Rust](https://tech.dentsusoken.com/archive/category/Rust)
- [Salesforce](https://tech.dentsusoken.com/archive/category/Salesforce)
- [Snowflake](https://tech.dentsusoken.com/archive/category/Snowflake)
- [SPDM](https://tech.dentsusoken.com/archive/category/SPDM)
- [TabularData](https://tech.dentsusoken.com/archive/category/TabularData)
- [Teams](https://tech.dentsusoken.com/archive/category/Teams)
- [terraform](https://tech.dentsusoken.com/archive/category/terraform)
- [UE5](https://tech.dentsusoken.com/archive/category/UE5)
- [UEFN](https://tech.dentsusoken.com/archive/category/UEFN)
- [UI/UX](https://tech.dentsusoken.com/archive/category/UI%2FUX)
- [Unreal Engine](https://tech.dentsusoken.com/archive/category/Unreal%20Engine)
- [VisionPro](https://tech.dentsusoken.com/archive/category/VisionPro)
- [VLA](https://tech.dentsusoken.com/archive/category/VLA)
- [VSCode](https://tech.dentsusoken.com/archive/category/VSCode)
- [web3](https://tech.dentsusoken.com/archive/category/web3)
- [Xイノベーション本部](https://tech.dentsusoken.com/archive/category/X%E3%82%A4%E3%83%8E%E3%83%99%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%AC%E9%83%A8)
- [ZBrush](https://tech.dentsusoken.com/archive/category/ZBrush)
- [アジャイル](https://tech.dentsusoken.com/archive/category/%E3%82%A2%E3%82%B8%E3%83%A3%E3%82%A4%E3%83%AB)
- [アーキテクト](https://tech.dentsusoken.com/archive/category/%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%88)
- [イベント](https://tech.dentsusoken.com/archive/category/%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88)
- [イベント参加報告](https://tech.dentsusoken.com/archive/category/%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E5%8F%82%E5%8A%A0%E5%A0%B1%E5%91%8A)
- [インシデントレスポンス](https://tech.dentsusoken.com/archive/category/%E3%82%A4%E3%83%B3%E3%82%B7%E3%83%87%E3%83%B3%E3%83%88%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9)
- [エンタープライズ会計ソリューション本部](https://tech.dentsusoken.com/archive/category/%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%E4%BC%9A%E8%A8%88%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%AC%E9%83%A8)
- [エンタープライズ第一本部](https://tech.dentsusoken.com/archive/category/%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%E7%AC%AC%E4%B8%80%E6%9C%AC%E9%83%A8)
- [エンタープライズ第三本部](https://tech.dentsusoken.com/archive/category/%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%E7%AC%AC%E4%B8%89%E6%9C%AC%E9%83%A8)
- [エンタープライズ第二本部](https://tech.dentsusoken.com/archive/category/%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%E7%AC%AC%E4%BA%8C%E6%9C%AC%E9%83%A8)
- [エンタープライズＩＴ事業部](https://tech.dentsusoken.com/archive/category/%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%EF%BC%A9%EF%BC%B4%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [オープンイノベーションラボ](https://tech.dentsusoken.com/archive/category/%E3%82%AA%E3%83%BC%E3%83%97%E3%83%B3%E3%82%A4%E3%83%8E%E3%83%99%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A9%E3%83%9C)
- [クラウド](https://tech.dentsusoken.com/archive/category/%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89)
- [クラウドCAE](https://tech.dentsusoken.com/archive/category/%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89CAE)
- [クラウドHPC](https://tech.dentsusoken.com/archive/category/%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89HPC)
- [グループ経営ソリューション事業部](https://tech.dentsusoken.com/archive/category/%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E7%B5%8C%E5%96%B6%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [コミュニケーションＩＴ事業部](https://tech.dentsusoken.com/archive/category/%E3%82%B3%E3%83%9F%E3%83%A5%E3%83%8B%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%EF%BC%A9%EF%BC%B4%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [コンテナ](https://tech.dentsusoken.com/archive/category/%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A)
- [コーポレート本部](https://tech.dentsusoken.com/archive/category/%E3%82%B3%E3%83%BC%E3%83%9D%E3%83%AC%E3%83%BC%E3%83%88%E6%9C%AC%E9%83%A8)
- [スマートソサエティーセンター](https://tech.dentsusoken.com/archive/category/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%82%BD%E3%82%B5%E3%82%A8%E3%83%86%E3%82%A3%E3%83%BC%E3%82%BB%E3%83%B3%E3%82%BF%E3%83%BC)
- [セキュリティ](https://tech.dentsusoken.com/archive/category/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3)
- [ソフトウェア設計](https://tech.dentsusoken.com/archive/category/%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E8%A8%AD%E8%A8%88)
- [ソリューション](https://tech.dentsusoken.com/archive/category/%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)
- [テスト](https://tech.dentsusoken.com/archive/category/%E3%83%86%E3%82%B9%E3%83%88)
- [テックブログ運営](https://tech.dentsusoken.com/archive/category/%E3%83%86%E3%83%83%E3%82%AF%E3%83%96%E3%83%AD%E3%82%B0%E9%81%8B%E5%96%B6)
- [デザイン](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3)
- [デプロイ](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4)
- [データエンジニアリング](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%8B%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0)
- [データベース](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9)
- [データマネジメント](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%9E%E3%83%8D%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88)
- [データ分析](https://tech.dentsusoken.com/archive/category/%E3%83%87%E3%83%BC%E3%82%BF%E5%88%86%E6%9E%90)
- [ネットワーク](https://tech.dentsusoken.com/archive/category/%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF)
- [ノーコード](https://tech.dentsusoken.com/archive/category/%E3%83%8E%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89)
- [バリューチェーン本部](https://tech.dentsusoken.com/archive/category/%E3%83%90%E3%83%AA%E3%83%A5%E3%83%BC%E3%83%81%E3%82%A7%E3%83%BC%E3%83%B3%E6%9C%AC%E9%83%A8)
- [ビジネス](https://tech.dentsusoken.com/archive/category/%E3%83%93%E3%82%B8%E3%83%8D%E3%82%B9)
- [フィジカルAI](https://tech.dentsusoken.com/archive/category/%E3%83%95%E3%82%A3%E3%82%B8%E3%82%AB%E3%83%ABAI)
- [フロントエンド](https://tech.dentsusoken.com/archive/category/%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%83%89)
- [ブロックチェーン](https://tech.dentsusoken.com/archive/category/%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%83%81%E3%82%A7%E3%83%BC%E3%83%B3)
- [プラグイン開発](https://tech.dentsusoken.com/archive/category/%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E9%96%8B%E7%99%BA)
- [プログラマブルマネー](https://tech.dentsusoken.com/archive/category/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9E%E3%83%96%E3%83%AB%E3%83%9E%E3%83%8D%E3%83%BC)
- [プロジェクトマネジメント](https://tech.dentsusoken.com/archive/category/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%9E%E3%83%8D%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88)
- [プロセス](https://tech.dentsusoken.com/archive/category/%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9)
- [ベンチマーク](https://tech.dentsusoken.com/archive/category/%E3%83%99%E3%83%B3%E3%83%81%E3%83%9E%E3%83%BC%E3%82%AF)
- [ロボット](https://tech.dentsusoken.com/archive/category/%E3%83%AD%E3%83%9C%E3%83%83%E3%83%88)
- [ローカルLLM](https://tech.dentsusoken.com/archive/category/%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABLLM)
- [中途入社](https://tech.dentsusoken.com/archive/category/%E4%B8%AD%E9%80%94%E5%85%A5%E7%A4%BE)
- [事業支援部](https://tech.dentsusoken.com/archive/category/%E4%BA%8B%E6%A5%AD%E6%94%AF%E6%8F%B4%E9%83%A8)
- [事業開発室](https://tech.dentsusoken.com/archive/category/%E4%BA%8B%E6%A5%AD%E9%96%8B%E7%99%BA%E5%AE%A4)
- [人材育成](https://tech.dentsusoken.com/archive/category/%E4%BA%BA%E6%9D%90%E8%82%B2%E6%88%90)
- [働き方](https://tech.dentsusoken.com/archive/category/%E5%83%8D%E3%81%8D%E6%96%B9)
- [働き方紹介](https://tech.dentsusoken.com/archive/category/%E5%83%8D%E3%81%8D%E6%96%B9%E7%B4%B9%E4%BB%8B)
- [合格体験記](https://tech.dentsusoken.com/archive/category/%E5%90%88%E6%A0%BC%E4%BD%93%E9%A8%93%E8%A8%98)
- [基本情報技術者試験](https://tech.dentsusoken.com/archive/category/%E5%9F%BA%E6%9C%AC%E6%83%85%E5%A0%B1%E6%8A%80%E8%A1%93%E8%80%85%E8%A9%A6%E9%A8%93)
- [小ネタ](https://tech.dentsusoken.com/archive/category/%E5%B0%8F%E3%83%8D%E3%82%BF)
- [応用情報技術者試験](https://tech.dentsusoken.com/archive/category/%E5%BF%9C%E7%94%A8%E6%83%85%E5%A0%B1%E6%8A%80%E8%A1%93%E8%80%85%E8%A9%A6%E9%A8%93)
- [技術](https://tech.dentsusoken.com/archive/category/%E6%8A%80%E8%A1%93)
- [新卒](https://tech.dentsusoken.com/archive/category/%E6%96%B0%E5%8D%92)
- [業務効率化](https://tech.dentsusoken.com/archive/category/%E6%A5%AD%E5%8B%99%E5%8A%B9%E7%8E%87%E5%8C%96)
- [生成AI](https://tech.dentsusoken.com/archive/category/%E7%94%9F%E6%88%90AI)
- [私の作業環境](https://tech.dentsusoken.com/archive/category/%E7%A7%81%E3%81%AE%E4%BD%9C%E6%A5%AD%E7%92%B0%E5%A2%83)
- [脆弱性検査](https://tech.dentsusoken.com/archive/category/%E8%84%86%E5%BC%B1%E6%80%A7%E6%A4%9C%E6%9F%BB)
- [脆弱性管理](https://tech.dentsusoken.com/archive/category/%E8%84%86%E5%BC%B1%E6%80%A7%E7%AE%A1%E7%90%86)
- [製造](https://tech.dentsusoken.com/archive/category/%E8%A3%BD%E9%80%A0)
- [製造エンジニアリング本部](https://tech.dentsusoken.com/archive/category/%E8%A3%BD%E9%80%A0%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%8B%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0%E6%9C%AC%E9%83%A8)
- [製造ソリューション事業部](https://tech.dentsusoken.com/archive/category/%E8%A3%BD%E9%80%A0%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [解いてみた](https://tech.dentsusoken.com/archive/category/%E8%A7%A3%E3%81%84%E3%81%A6%E3%81%BF%E3%81%9F)
- [認可](https://tech.dentsusoken.com/archive/category/%E8%AA%8D%E5%8F%AF)
- [論文輪読会](https://tech.dentsusoken.com/archive/category/%E8%AB%96%E6%96%87%E8%BC%AA%E8%AA%AD%E4%BC%9A)
- [資格](https://tech.dentsusoken.com/archive/category/%E8%B3%87%E6%A0%BC)
- [資格/スキル](https://tech.dentsusoken.com/archive/category/%E8%B3%87%E6%A0%BC%2F%E3%82%B9%E3%82%AD%E3%83%AB)
- [部門紹介](https://tech.dentsusoken.com/archive/category/%E9%83%A8%E9%96%80%E7%B4%B9%E4%BB%8B)
- [金融IT本部](https://tech.dentsusoken.com/archive/category/%E9%87%91%E8%9E%8DIT%E6%9C%AC%E9%83%A8)
- [金融ソリューション事業部](https://tech.dentsusoken.com/archive/category/%E9%87%91%E8%9E%8D%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BA%8B%E6%A5%AD%E9%83%A8)
- [電通総研IT](https://tech.dentsusoken.com/archive/category/%E9%9B%BB%E9%80%9A%E7%B7%8F%E7%A0%94IT)
- [顧客接点](https://tech.dentsusoken.com/archive/category/%E9%A1%A7%E5%AE%A2%E6%8E%A5%E7%82%B9)