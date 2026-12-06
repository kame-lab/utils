# 試験入力 A：AWS Webアプリケーション基盤

## 確定要求（ユーザー指定）

- ユーザーはALB経由でアクセス。WAF、ACMを使用。
- ALBのバックエンドはECS。Parameter Store / Secrets Managerを使用。
- ECSはRDS (MySQL) Multi-AZを使用。
- ECSからS3へ特殊アプリケーションログをPUT。CloudWatch Logsも使用。
- NAT Gateway、Internet Gatewayを使用。
- VPCから対象のVPC外AWSサービスへはVPC Endpointを使用。
- デプロイはCodePipeline + CodeBuild + CodeDeploy。コンテナイメージはECR。

## 試作上の仮定

- 単一リージョン、単一VPC、2AZ。各AZにPublic / Private App / Private DB Subnetを配置。
- Internet-facing ALB、HTTPS 443。ACM証明書とWAF Web ACLはALBに関連付ける。
- ECSはFargate、各AZに通常時のタスクを配置。CodeDeploy Blue/Green用の2つのTarget Groupを使用し、通常時はBlueをActiveの例とする。Greenは待機ターゲットグループであり、待機タスクを常設することを意味しない。
- RDSはMulti-AZ DBインスタンス（Primary / Standby）。通常時はRDS DNS endpoint経由でPrimaryへMySQL接続し、Standbyへの直接接続は行わない。
- 従来型のPublic NAT Gatewayを各AZに1つ。Private Appのインターネット向けデフォルトルートは同一AZのNAT経由。AWSサービス向け経路はEndpointを優先し、NAT利用は対象外の外部通信に限定する。外部通信の具体的な宛先は未指定。
- ECR API/DKR、SSM、Secrets Manager、CloudWatch LogsはInterface Endpoint。Endpoint ENIを両AZのApp Subnetに配置する想定。S3はGateway EndpointでApp Subnetのルートテーブルに関連付ける。
- ECRイメージのレイヤー取得はAWS管理のS3へのGET。特殊ログ用バケットへのPUTとは別用途。通常ログはCloudWatch Logs（awslogs想定）。
- CodePipelineのソースは製品未指定。CodeBuildがコンテナイメージをECRへpushし、タスク定義・AppSpec等の成果物をCodeDeployアクションに渡す。CodeDeployはECSサービスとALBターゲットグループの切替を制御する。CodeBuildはVPC外実行を仮定する。
- IAMロール、SG個別ルール、CIDR、KMS、CodePipeline用S3アーティファクトストア、DNS、ルートテーブル詳細は省略（構成図の主題外）。アプリケーションポート番号は未指定。
