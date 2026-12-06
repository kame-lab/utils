# 試験入力 B：マルチアカウント集中型 IPv4 Egress

## 目的と仮定

AWS 1 Region / 3 accounts / 3 VPC / 2 AZ。Production VPC 10.10.0.0/16、Development VPC 10.20.0.0/16、Network account の Egress VPC 10.100.0.0/16。CIDR は試験用。AZ A/B はアカウントをまたいで一致する AZ ID を表す（実際の AZ 名はアカウントごとに異なり得る）。各 spoke の各 AZ に private workload subnet と TGW attachment subnet を置き、EC2 を代表ワークロードとする。各 VPC に論理的な TGW VPC attachment は1つ、選択した2 AZに ENI を持つ。TGW は Network account が所有し AWS RAM で共有。spoke に IGW/NAT は置かない。

Egress VPC の各 AZ に TGW attachment subnet、専用 Network Firewall endpoint subnet、public NAT gateway subnet を置く。Network Firewall は1つ、2 AZ の endpoint を持つ。各 public NAT gateway は EIP を持ち、VPC の IGW を利用する。spoke 間は遮断。応答以外のインターネットからの開始接続は対象外。往復通信を許すが、任意の方向の新規接続を許す意味ではない。AZ A/B のどちらが選ばれるかは固定しない。

## ルーティング契約（概念設計）

各 VPC の local route は省略。以下は実装用の完全な IaC ではない。

| ルートテーブル | 宛先 | Target |
|---|---|---|
| Spoke workload subnet (各 AZ) | 0.0.0.0/0 | TGW |
| TGW RT1 (spoke attachments に関連付け) | 0.0.0.0/0 | Egress VPC attachment |
| TGW RT1 | 10.10.0.0/16、10.20.0.0/16 | Blackhole（spoke 間禁止） |
| TGW RT2 (egress attachment に関連付け) | 10.10.0.0/16 | Production attachment（propagation） |
| TGW RT2 | 10.20.0.0/16 | Development attachment（propagation） |
| Egress TGW attachment subnet (AZごと) | 0.0.0.0/0 | 同 AZ の Firewall endpoint |
| Egress Firewall subnet (AZごと) | 0.0.0.0/0 | 同 AZ の NAT gateway |
| Egress Firewall subnet (AZごと) | 両 spoke CIDR | TGW |
| Egress NAT public subnet (AZごと) | 0.0.0.0/0 | IGW |
| Egress NAT public subnet (AZごと) | 両 spoke CIDR | 同 AZ の Firewall endpoint |

往路: EC2 → TGW → egress attachment ENI → firewall endpoint → NAT → IGW → Internet。復路: IGW → NAT → 同 AZ の firewall endpoint → TGW → 該当 spoke attachment → EC2。TGW RT1 の blackhole が他 spoke への通信を抑止。RT2 は戻り経路を保持する。純粋な centralized IPv4 egress のため AWS ホワイトペーパーでは appliance mode は必須ではない。東西検査を含む場合は別モデルとして検討する。

## 範囲外

詳細な subnet CIDR、SG/NACL、Firewall policy、HOME_NET（両 spoke CIDR を含める必要がある）、監査ログ、DNS、運用・監視、障害切替時の詳細は対象外。Firewall の許可ルールや実機上の到達性を検証したものではない。

## 参照

- https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/using-nat-gateway-with-firewall.html
- https://docs.aws.amazon.com/network-firewall/latest/developerguide/asymmetric-routing.html
- AWS Architecture Icons Release 23-2026.01.30（提供された PowerPoint）
