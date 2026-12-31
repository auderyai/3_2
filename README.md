# 3-2 AWS 웹 서비스 공개 실습 보고서

이 문서는 [`3-2.md`](3-2.md)의 요구사항을 기준으로 실제 수행 결과를 기록한 보고서입니다. AWS (Amazon Web Services)와 명령어를 처음 접하는 사람도 이해할 수 있도록, 사용한 명령어와 각 명령어의 의미를 쉬운 말로 설명합니다.

> 이 문서 안에 있는 명령어는 작업 기록과 재현을 위한 설명입니다. 이미 실행한 명령어와 아직 실행하지 않은 정리 명령어를 구분해서 기록했습니다.

## 1. 결론 요약

### 1.1 실제로 완성된 것

- 서울 리전 `ap-northeast-2`에 EC2 (Elastic Compute Cloud) 인스턴스 1대 실행
- Public Subnet에 EC2 배치
- Internet Gateway와 기본 인터넷 경로 확인
- HTTP 80 포트 공개
- SSH 22 포트를 CloudShell의 현재 IP로 제한
- Ubuntu 24.04와 Nginx 설치
- GitHub의 `auderyai/portfolio` 정적 웹사이트 배포
- 외부 HTTP 접속과 `/health` 응답 확인
- Docker `nginx:alpine` 컨테이너로 웹 서비스 전환
- Docker 컨테이너의 외부 HTTP 접속 확인
- `3-38-190-53.nip.io` 주소에 Let’s Encrypt 인증서 발급
- HTTPS 443 포트 공개
- HTTP에서 HTTPS로 자동 이동하는 리다이렉트 설정
- 브라우저에서 HTTPS 포트폴리오 화면 확인

### 1.2 엄격한 과제 조건에서 남은 차이

`3-2.md`의 모든 요구사항을 엄격하게 보면 다음 항목은 아직 미완료입니다.

| 항목 | 상태 | 이유 |
|---|---|---|
| 새 VPC 생성 | 완료 | `vpc-0ae6815f4b5cce334` 생성 |
| 새 Public Subnet 생성 | 완료 | `subnet-0fa055858cc1bca9b` 생성 |
| IAM (Identity and Access Management) 최소 권한 | 완료 | `PortfolioDeployRole` 사용 |
| 아키텍처 다이어그램 파일 | 완료 | `docs/architecture.png` 생성 완료 |
| 트러블슈팅 보고서 파일 | 완료 | `docs/troubleshooting.md` 생성 완료 |
| 자원 정리 체크리스트 파일 | 완료 | `docs/cleanup-checklist.md` 생성 완료 |
| 실제 자원 정리 | 완료 | 최종 EC2·네트워크·IAM 리소스 삭제 및 조회 확인 |
| CloudTrail 증빙 | 완료 | `evidence/cloudtrail-portfolio-deploy-role.txt` |

따라서 새 VPC (Virtual Private Cloud)·새 Subnet·최소 권한 IAM (Identity and Access Management)·CloudTrail 증빙 조건을 최종 재실행으로 충족했고, 이후 실제 AWS 리소스 정리까지 완료했습니다.

## 2. 최종 배포 구조

여기서 `네트워크`는 컴퓨터끼리 데이터를 주고받는 길입니다. `VPC (Virtual Private Cloud)`는 AWS 안에 만든 나만의 가상 네트워크이고, `CIDR (Classless Inter-Domain Routing)`은 그 네트워크에서 사용할 `IP (Internet Protocol)` 주소 범위를 짧게 표현한 표기입니다. `Public`은 인터넷에서 들어오고 나갈 수 있다는 뜻입니다.

`Internet Gateway`는 VPC와 인터넷을 연결하는 출입문입니다. 줄여서 `IGW (Internet Gateway)`라고도 부릅니다. `Route Table`은 “어떤 목적지로 갈 때 어느 문으로 보낼지” 적어 놓은 교통표입니다. `0.0.0.0/0`은 “모든 `IPv4 (Internet Protocol version 4)` 인터넷 주소”라는 뜻이므로, 아래 경로가 있어야 Public Subnet의 서버가 인터넷과 통신할 수 있습니다. `Subnet`은 VPC를 더 작은 구역으로 나눈 공간이고, EC2는 그 구역 안에 배치됩니다.

`Security Group`은 그 컴퓨터 앞의 출입 허가 목록입니다. `TCP (Transmission Control Protocol) 80`은 일반 `HTTP (Hypertext Transfer Protocol)` 웹 접속, `TCP 443`은 암호화된 `HTTPS (Hypertext Transfer Protocol Secure)` 웹 접속, `TCP 22`는 `SSH (Secure Shell)` 원격 관리 접속에 사용하는 문 번호(포트)입니다. 아래 구조에서 80·443은 방문자에게 열고, 22는 관리자인 CloudShell의 IP에만 열었습니다.

아키텍처 그림: [docs/architecture.png](docs/architecture.png)

```text
인터넷 사용자
    │
    ▼
공인 IPv4: 3.38.190.53
도메인: 3-38-190-53.nip.io
    │
    ▼
Internet Gateway: igw-00579af8f49035bf4
    │
    ▼
기본 Route Table: rtb-017b16bee37640d5a
기본 경로: 0.0.0.0/0 → Internet Gateway
    │
    ▼
기본 VPC: vpc-0edb56f4fe6cf7867
CIDR: 172.31.0.0/16
    │
    ▼
Public Subnet: subnet-013338176a6478bf4
AZ: ap-northeast-2a
CIDR: 172.31.0.0/20
    │
    ▼
EC2: i-011f15cf41d9a3d37
Ubuntu 24.04 / t3.micro
    │
    ▼
Security Group: sg-0728c434cd2c7d7d8
    │
    ├─ TCP 80  → 0.0.0.0/0
    ├─ TCP 443 → 0.0.0.0/0
    └─ TCP 22  → CloudShell 현재 IP /32
    │
    ▼
Docker: nginx:alpine
호스트 80 → 컨테이너 80
호스트 443 → 컨테이너 443
    │
    ▼
GitHub Portfolio 정적 파일
index.html, css/, js/, images/
```

## 3. AWS 계정과 리전 확인

### 실행한 명령어

```bash
aws sts get-caller-identity
```

### 명령어 설명

- `aws`: AWS 명령줄 프로그램을 실행합니다.
- `sts`: AWS Security Token Service를 뜻합니다. 현재 로그인한 주체를 확인하는 서비스입니다.
- `get-caller-identity`: 현재 명령을 실행하는 계정과 역할을 보여 달라는 뜻입니다.

옵션은 따로 없었습니다. 이 명령은 리소스를 만들거나 삭제하지 않고, 현재 로그인 정보만 읽습니다.

### 결과

```json
{
  "UserId": "AROAYUUKUB6C3QDKA2QJZ:f4e80458-40e1-706c-50ef-53d6a3cbce44",
  "Account": "594069950341",
  "Arn": "arn:aws:sts::594069950341:assumed-role/AccountFullAccessRole/f4e80458-40e1-706c-50ef-53d6a3cbce44"
}
```

- `UserId`: 현재 로그인 세션을 식별하는 값입니다.
- `Account`: AWS 계정 번호입니다. `594069950341`입니다.
- `Arn`: AWS 자원의 이름을 표현하는 고유 주소입니다.
- `assumed-role`: 일반 IAM 사용자가 아니라 Role을 임시로 맡아 사용하고 있다는 뜻입니다.
- `AccountFullAccessRole`: 현재 사용한 Role 이름입니다.

### 주의점

과제는 `AdministratorAccess`를 사용하지 말고 최소 권한을 사용하라고 요구합니다. 그러나 실제 세션은 `AccountFullAccessRole`이었습니다. 이 Role은 프로젝트에서 제공한 역할일 수 있지만, 과제의 최소 권한 원칙을 엄격하게 충족한다고 보기는 어렵습니다. 제출할 때 이 사실을 숨기지 말고 예외 사항으로 기록해야 합니다.

### 서울 리전 설정

`리전(Region)`은 AWS 데이터센터가 있는 지리적 지역입니다. `ap-northeast-2`는 서울 리전입니다. `AZ (Availability Zone)`는 한 리전 안에서 서로 분리된 데이터센터 구역입니다. 같은 리전을 계속 지정해야 VPC, Subnet, EC2, 보안 규칙을 서로 다른 지역에서 잘못 찾지 않습니다.

```bash
export AWS_REGION=ap-northeast-2
aws configure set region "$AWS_REGION"
aws configure get region
```

- `export AWS_REGION=ap-northeast-2`: 현재 CloudShell 창에서 `AWS_REGION`이라는 변수에 서울 리전 이름을 저장합니다.
- `AWS_REGION`: 리전 이름을 담는 변수입니다.
- `ap-northeast-2`: AWS 서울 리전의 코드입니다.
- `aws configure set region`: AWS CLI의 기본 리전을 설정합니다.
- `"$AWS_REGION"`: 변수 안에 저장된 `ap-northeast-2`를 꺼내 사용합니다.
- `aws configure get region`: 설정된 리전을 다시 읽어 확인합니다.

결과는 다음과 같았습니다.

```text
ap-northeast-2
```

## 4. 기존 AWS 네트워크 조회

이 단계의 목적은 새로 만들기 전에 이미 있는 네트워크를 보는 것입니다. VPC는 큰 아파트 단지, Subnet은 그 안의 동, Route Table은 목적지 안내판, Internet Gateway는 단지의 출입문이라고 생각하면 쉽습니다. 이 작업에서는 새 단지를 만들지 않고 AWS 기본 단지를 사용했습니다.

처음에는 바로 생성하지 않고 기존 자원을 조회했습니다. 조회 명령은 AWS 상태를 읽기만 하므로 안전한 확인 단계입니다.

```bash
aws ec2 describe-vpcs --region ap-northeast-2 --output table
aws ec2 describe-subnets --region ap-northeast-2 --output table
aws ec2 describe-instances --region ap-northeast-2 --output table
```

- `ec2`: EC2와 VPC 관련 기능을 사용합니다.
- `describe-vpcs`: VPC 목록과 속성을 조회합니다.
- `describe-subnets`: Subnet 목록과 속성을 조회합니다.
- `describe-instances`: EC2 목록과 상태를 조회합니다.
- `--region ap-northeast-2`: 서울 리전만 조회합니다.
- `--output table`: JSON 대신 사람이 읽기 쉬운 표로 출력합니다.

### VPC 결과

```text
VpcId:      vpc-0edb56f4fe6cf7867
CidrBlock:  172.31.0.0/16
IsDefault:  True
State:      available
```

- `VpcId`: VPC의 고유 ID입니다.
- `CidrBlock`: VPC 안에서 사용할 사설 IP 주소 범위입니다. CIDR (Classless Inter-Domain Routing) 표기입니다.
- `IsDefault: True`: AWS가 기본으로 만들어 둔 VPC라는 뜻입니다.
- `State: available`: 사용할 수 있는 상태라는 뜻입니다.

### Subnet 결과

다음 4개의 기본 Subnet이 확인되었습니다.

```text
subnet-013338176a6478bf4  ap-northeast-2a  172.31.0.0/20   PublicIP=True
subnet-0bd16af5f670336ff  ap-northeast-2b  172.31.16.0/20  PublicIP=True
subnet-05a552a26178aa2d4  ap-northeast-2c  172.31.32.0/20  PublicIP=True
subnet-0e5d935fa69187376  ap-northeast-2d  172.31.48.0/20  PublicIP=True
```

- `Availability Zone (AZ)`: 서울 리전 안의 물리적으로 분리된 위치입니다.
- `MapPublicIpOnLaunch=True`: 이 Subnet에서 EC2를 만들 때 공인 IP를 자동으로 붙일 수 있다는 뜻입니다.
- `/20`: IP 주소 공간의 크기를 나타냅니다.

이번 작업에서는 첫 번째 Subnet을 사용했습니다.

### Internet Gateway와 Route Table

```text
Internet Gateway: igw-00579af8f49035bf4
Attached VPC:     vpc-0edb56f4fe6cf7867
Route Table:      rtb-017b16bee37640d5a
Route:            0.0.0.0/0 → igw-00579af8f49035bf4
State:            active
```

- `Internet Gateway`: VPC와 인터넷 사이를 연결하는 문입니다.
- `Route Table`: 목적지별로 다음에 보낼 곳을 정하는 표입니다.
- `0.0.0.0/0`: 특정 사설망이 아닌 모든 IPv4 목적지를 뜻합니다.
- `GatewayId`: 그 목적지로 보낼 다음 통로입니다.
- `active`: 경로가 활성 상태라는 뜻입니다.

이 확인으로 VPC에서 인터넷으로 나가는 기본 네트워크 경로가 존재한다는 것을 확인했습니다.

## 5. Security Group 생성

`Security Group`은 EC2에 붙이는 가상 방화벽입니다. 방화벽은 문마다 “누가 들어올 수 있는가”를 검사합니다. 웹 방문자는 80 또는 443 문으로 들어오고, 관리자는 22번 SSH 문으로 들어옵니다. 필요한 문만 열어야 공격받을 가능성이 줄어듭니다.

### 생성 명령

```bash
VPC_ID=vpc-0edb56f4fe6cf7867
SG_ID=$(aws ec2 create-security-group --group-name web-sg-3-2 --description "3-2 web server security group" --vpc-id "$VPC_ID" --region ap-northeast-2 --query GroupId --output text)
echo "$SG_ID"
```

- `VPC_ID=...`: VPC ID를 변수에 저장합니다.
- `SG_ID=$(...)`: 명령 안쪽의 결과를 `SG_ID` 변수에 저장합니다.
- `create-security-group`: 새 Security Group을 만듭니다.
- `--group-name web-sg-3-2`: 사람이 읽을 이름입니다.
- `--description`: Security Group의 용도 설명입니다.
- `--vpc-id`: 어느 VPC에 만들지 지정합니다.
- `--query GroupId`: 결과 중 GroupId만 뽑습니다.
- `--output text`: ID만 짧은 글자로 출력합니다.

결과:

```text
sg-0728c434cd2c7d7d8
```

### HTTP 80 허용

```bash
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0 --region ap-northeast-2
```

- `authorize-security-group-ingress`: 외부에서 들어오는 통신 규칙을 추가합니다.
- `--group-id`: 규칙을 추가할 Security Group입니다.
- `--protocol tcp`: 웹과 SSH에서 사용하는 TCP 통신입니다.
- `--port 80`: 일반 HTTP 포트입니다.
- `--cidr 0.0.0.0/0`: 인터넷의 모든 IPv4 주소를 허용합니다.

`HTTP`는 웹브라우저와 웹서버가 페이지를 주고받는 기본 통신 규칙입니다. `80`은 HTTP의 약속된 포트 번호입니다. 누구나 웹사이트를 볼 수 있어야 하므로 80번 포트를 공개했습니다. 다만 HTTP 자체는 내용을 암호화하지 않습니다. 그래서 최종적으로는 HTTPS를 사용합니다.

### SSH 22 허용

처음 CloudShell IP는 `13.236.136.60`이었고, 컴퓨터를 종료한 뒤 새 CloudShell IP는 `3.104.55.219`로 바뀌었습니다.

```bash
CURRENT_IP=$(curl -s https://checkip.amazonaws.com)
echo "$CURRENT_IP"
```

- `curl`: 웹 주소에 요청을 보내는 프로그램입니다.
- `-s`: 진행 표시를 숨기고 결과만 출력합니다.
- `checkip.amazonaws.com`: 현재 접속한 컴퓨터의 외부 IP를 알려 주는 서비스입니다.

결과:

```text
3.104.55.219
```

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0728c434cd2c7d7d8 --protocol tcp --port 22 --cidr 3.104.55.219/32 --region ap-northeast-2
```

- `--port 22`: SSH 원격 관리 포트입니다.
- `3.104.55.219/32`: 정확히 한 개의 IP 주소만 허용한다는 뜻입니다.
- `/32`를 사용한 이유: SSH를 인터넷 전체에 공개하면 위험하기 때문입니다.

### 발생한 오류와 해결

처음에는 다음처럼 입력했습니다.

```bash
--cidr <내공인IP>/32
```

Bash는 `<`와 `>`를 설명용 표시가 아니라 입출력 리디렉션 기호로 해석합니다. 그래서 `No such file or directory` 오류가 발생했습니다. 실제 IP인 `3.104.55.219`로 바꾸어 해결했습니다.

## 6. EC2 (Elastic Compute Cloud) 인스턴스 생성

`EC2 (Elastic Compute Cloud)`는 Amazon Web Services (AWS)가 제공하는 가상 컴퓨터 서비스입니다. 여기서 `인스턴스(instance)`는 그 서비스를 이용해 실제로 실행 중인 가상 컴퓨터 한 대를 뜻합니다. 즉, EC2는 “가상 컴퓨터 상품”의 이름이고, 인스턴스는 그 상품으로 만들어 실행한 컴퓨터입니다.

이번 작업에서 만든 인스턴스는 `i-011f15cf41d9a3d37`입니다. 이 긴 값은 AWS가 해당 가상 컴퓨터를 다른 컴퓨터와 구별하기 위해 붙인 고유 번호입니다. 인스턴스에는 운영체제, CPU (Central Processing Unit, 중앙처리장치), 메모리 (RAM, Random Access Memory), 저장장치, 네트워크 카드가 포함됩니다. 그래서 인스턴스가 실행 중이어야 Nginx 웹서버와 Docker 컨테이너도 실행할 수 있습니다.

인스턴스의 상태는 보통 다음처럼 바뀝니다.

1. `pending`: 가상 컴퓨터를 만드는 중입니다.
2. `running`: 컴퓨터가 켜져서 SSH 접속과 웹서비스가 가능한 상태입니다.
3. `stopping` 또는 `stopped`: 컴퓨터를 잠시 멈춘 상태입니다. 저장된 디스크는 남을 수 있습니다.
4. `shutting-down` 또는 `terminated`: 컴퓨터를 종료하고 삭제하는 과정입니다. `terminated`가 되면 다시 사용할 수 없습니다.

`AMI (Amazon Machine Image)`는 인스턴스를 만들 때 사용하는 운영체제 원본 이미지입니다. 이번에는 Ubuntu 24.04가 들어 있는 AMI를 사용했습니다. `t3.micro`는 CPU와 메모리가 작은 인스턴스 유형(instance type)으로, 정적 포트폴리오 실습처럼 큰 계산이 필요하지 않은 작업에 적합합니다. `Public IP`는 인터넷에서 이 인스턴스를 찾아오는 주소이고, `Private IP`는 VPC (Virtual Private Cloud) 내부에서만 주로 사용하는 주소입니다. `EBS (Elastic Block Store)`는 인스턴스의 운영체제와 파일을 저장하는 가상 디스크입니다.

인스턴스를 사용하는 이유는 내 컴퓨터가 꺼져 있어도 웹사이트를 인터넷에 계속 공개할 수 있기 때문입니다. 반대로 인스턴스를 `terminated`하면 서버 자체가 삭제되므로 웹사이트도 더 이상 제공되지 않습니다. 따라서 실습이 끝난 뒤 비용을 막으려면 먼저 증빙을 저장하고, 필요 없을 때만 종료해야 합니다.

### 키 페어 생성

`Key Pair(키 페어)`는 공개키와 개인키 한 쌍입니다. AWS는 공개키를 EC2에 넣고, 사용자는 개인키 `.pem` 파일을 보관합니다. SSH 로그인 때 두 키가 맞아야 하므로 비밀번호 없이 안전하게 접속할 수 있습니다. 개인키는 집 열쇠와 같아서 GitHub나 다른 사람에게 공개하면 안 됩니다.

```bash
aws ec2 create-key-pair --key-name practice-key-seoul --query KeyMaterial --output text > practice-key-seoul.pem
chmod 400 practice-key-seoul.pem
```

- `create-key-pair`: SSH 로그인에 사용할 공개키와 개인키를 만듭니다.
- `--key-name`: AWS에 저장할 키 이름입니다.
- `--query KeyMaterial`: 개인키 내용만 추출합니다.
- `>`: 명령 결과를 파일로 저장합니다.
- `chmod 400`: 소유자만 파일을 읽을 수 있게 제한합니다.

개인키 파일은 비밀번호와 비슷합니다. 다른 사람에게 공개하면 안 됩니다.

### Ubuntu AMI 조회

```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --region ap-northeast-2 \
  --query Parameter.Value \
  --output text)
echo "$AMI_ID"
```

- `ssm get-parameter`: AWS가 제공하는 공식 파라미터 값을 읽습니다.
- `--name`: Ubuntu 24.04 최신 AMI를 가리키는 공식 경로입니다.
- `amd64`: 일반적인 Intel/AMD 64비트 CPU용입니다.
- `ebs-gp3`: EBS gp3 루트 디스크를 사용하는 이미지입니다.
- `Parameter.Value`: 파라미터 안의 실제 AMI ID만 가져옵니다.

결과:

```text
ami-0989d715481214803
```

### 인스턴스 생성

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --key-name practice-key-seoul \
  --security-group-ids "$SG_ID" \
  --subnet-id subnet-013338176a6478bf4 \
  --associate-public-ip-address \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":10,"VolumeType":"gp3","DeleteOnTermination":true}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=3-2-web-server}]' \
  --region ap-northeast-2 \
  --query 'Instances[0].InstanceId' \
  --output text)
echo "$INSTANCE_ID"
```

- `run-instances`: EC2 인스턴스를 생성합니다.
- `--image-id`: 사용할 운영체제 이미지입니다.
- `--instance-type t3.micro`: 작은 실습용 인스턴스 유형입니다.
- `--key-name`: SSH 키 페어를 연결합니다.
- `--security-group-ids`: 방화벽 규칙을 연결합니다.
- `--subnet-id`: 인스턴스를 배치할 Subnet입니다.
- `--associate-public-ip-address`: 인터넷에서 접속할 공인 IP를 붙입니다.
- `--block-device-mappings`: 디스크 설정입니다.
- `VolumeSize=10`: EBS 크기를 10GiB로 설정합니다.
- `VolumeType=gp3`: 범용 SSD 타입입니다.
- `DeleteOnTermination=true`: EC2 종료 시 루트 볼륨도 삭제되도록 합니다.
- `--tag-specifications`: 인스턴스에 알아보기 쉬운 이름을 붙입니다.

결과:

```text
i-011f15cf41d9a3d37
```

공인 IP 확인:

```bash
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --region ap-northeast-2 \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)
echo "$PUBLIC_IP"
```

결과:

```text
3.38.190.53
```

## 7. Nginx 설치와 웹사이트 배포

`Nginx(엔진엑스)`는 웹서버 프로그램입니다. 브라우저가 HTML, CSS, JavaScript, 이미지 파일을 요청하면 Nginx가 파일을 찾아 응답합니다. 웹서버가 실행 중이어야 인터넷 사용자가 포트폴리오를 볼 수 있습니다.

### SSH 접속

`SSH`는 인터넷을 통해 다른 Linux 컴퓨터의 터미널을 안전하게 조작하는 방법입니다. 아래 명령은 CloudShell에서 EC2 안으로 들어가는 명령입니다. `ubuntu`는 Ubuntu의 기본 사용자 이름이고, 뒤의 IP는 EC2의 공인 주소입니다.

```bash
ssh -i practice-key-seoul.pem ubuntu@3.38.190.53
```

- `ssh`: 원격 Linux 서버에 접속합니다.
- `-i practice-key-seoul.pem`: 사용할 개인키 파일을 지정합니다.
- `ubuntu@...`: Ubuntu 기본 사용자와 EC2 공인 IP입니다.

### Nginx 설치

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

- `sudo`: 관리자 권한으로 실행합니다.
- `apt update`: 설치할 수 있는 패키지 목록을 최신화합니다.
- `apt install -y nginx`: Nginx를 설치하고 질문에 자동으로 yes를 답합니다.
- `systemctl enable --now nginx`: 지금 시작하고 다음 부팅 때도 자동 시작하게 합니다.

확인:

```bash
curl -i http://localhost
systemctl is-active nginx
```

`HTTP/1.1 200 OK`와 `active`가 출력되어 Nginx가 정상임을 확인했습니다.

### GitHub 소스 배포

```bash
sudo apt install -y git
git clone --depth 1 https://github.com/auderyai/portfolio.git /tmp/portfolio-3-2
sudo cp /tmp/portfolio-3-2/index.html /var/www/html/index.html
sudo cp -r /tmp/portfolio-3-2/css /var/www/html/
sudo cp -r /tmp/portfolio-3-2/js /var/www/html/
sudo cp -r /tmp/portfolio-3-2/images /var/www/html/
```

- `git`: GitHub 저장소를 복사하는 프로그램입니다.
- `clone`: 원격 저장소를 서버로 복사합니다.
- `--depth 1`: 최신 상태만 얕게 복사해 다운로드 양을 줄입니다.
- `/tmp/portfolio-3-2`: 임시 저장 위치입니다.
- `/var/www/html`: Nginx가 기본으로 웹 파일을 제공하는 위치입니다.
- `cp`: 파일을 복사합니다.
- `-r`: 폴더 내부까지 재귀적으로 복사합니다.

`index.html`, `css`, `js`, `images`가 모두 복사되어 웹페이지가 정상 표시되었습니다.

## 8. 외부 접속 검증

```bash
echo "OK" | sudo tee /var/www/html/health > /dev/null
```

- `echo "OK"`: OK라는 글자를 출력합니다.
- `|`: 앞 명령의 결과를 뒤 명령으로 전달합니다.
- `tee`: 전달받은 내용을 파일에 씁니다.
- `/var/www/html/health`: Nginx가 제공할 헬스체크 파일입니다.
- `> /dev/null`: 화면에 중복 출력하지 않습니다.

내부와 외부에서 각각 확인했습니다.

```bash
curl -i http://localhost/health
curl -i http://3.38.190.53/health
```

결과:

```text
HTTP/1.1 200 OK
OK
```

`200`은 요청을 성공적으로 처리했다는 뜻이고, `OK`는 파일 내용입니다. 외부 명령은 EC2 밖의 CloudShell에서 실행했기 때문에 인터넷 경로 검증이 됩니다.

## 9. Docker 보너스

`Docker`는 프로그램을 필요한 설정과 함께 컨테이너라는 작은 실행 상자에 넣는 도구입니다. 이렇게 하면 호스트 운영체제의 설정과 프로그램을 분리할 수 있습니다. `이미지`는 컨테이너를 만들기 위한 원본이고, `컨테이너`는 실제로 실행 중인 이미지입니다.

### Docker 설치

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker --version
sudo docker pull nginx:alpine
```

- `docker.io`: Ubuntu 저장소의 Docker 패키지입니다.
- `docker --version`: 설치된 Docker 버전을 확인합니다.
- `docker pull nginx:alpine`: Docker Hub에서 Nginx 이미지를 다운로드합니다. `nginx`는 웹서버 이름이고, `alpine`은 매우 작은 Linux 배포판 이름입니다. 이미지가 작으면 다운로드와 실행에 필요한 자원이 줄어듭니다.

### Docker 컨테이너 실행

기존 호스트 Nginx가 포트 80을 사용하고 있으므로 먼저 중지했습니다.

```bash
sudo systemctl disable --now nginx
```

그 다음 컨테이너를 실행했습니다.

```bash
sudo docker run -d \
  --name portfolio-3-2 \
  --restart unless-stopped \
  -p 80:80 \
  -v /tmp/portfolio-3-2:/usr/share/nginx/html:ro \
  nginx:alpine
```

- `run`: 새 컨테이너를 만듭니다.
- `-d`: 터미널을 막지 않고 백그라운드로 실행합니다.
- `--name portfolio-3-2`: 컨테이너 이름입니다.
- `--restart unless-stopped`: 사용자가 명시적으로 멈추지 않는 한 재시작합니다.
- `-p 80:80`: EC2의 80번 포트를 컨테이너의 80번 포트에 연결합니다.
- `-v 호스트:컨테이너:ro`: 웹 파일을 컨테이너에 읽기 전용으로 연결합니다.
- `ro`: 컨테이너가 원본 파일을 수정하지 못하게 합니다.

### Docker 결과

```bash
sudo docker ps
```

결과에는 다음이 표시되었습니다.

```text
IMAGE        nginx:alpine
STATUS       Up
PORTS        0.0.0.0:80->80/tcp
NAMES        portfolio-3-2
```

- `IMAGE`: 컨테이너를 만든 이미지입니다.
- `STATUS Up`: 컨테이너가 실행 중이라는 뜻입니다.
- `PORTS`: 외부 포트와 컨테이너 포트 연결입니다.
- `NAMES`: 컨테이너 이름입니다.

Docker 내부와 외부에서 모두 `200 OK`를 확인했습니다. 이로써 Docker 보너스는 완료되었습니다.

## 10. HTTPS 보너스

`HTTPS`는 HTTP에 암호화를 더한 웹 통신입니다. 브라우저와 서버 사이의 내용을 다른 사람이 중간에서 읽기 어렵게 만들고, 인증서를 통해 “이 주소의 서버가 맞는지” 확인합니다. `HTTP`는 80번, `HTTPS`는 443번을 기본 포트로 사용합니다.

### 도메인

`도메인(domain)`은 사람이 읽기 쉬운 인터넷 이름입니다. `URL (Uniform Resource Locator)`은 브라우저에 입력하는 전체 인터넷 주소입니다. IP 주소 `3.38.190.53` 대신 `3-38-190-53.nip.io`라고 입력할 수 있게 해 줍니다. 브라우저는 먼저 도메인을 IP로 바꾸는 `DNS (Domain Name System)` 조회를 한 다음 서버에 접속합니다.

보유 도메인 대신 IP를 자동으로 가리키는 무료 DNS 이름을 사용했습니다. `nip.io`는 도메인 이름 안의 숫자를 읽어 해당 IP로 연결해 주므로 별도 DNS 서버 설정 없이 테스트할 수 있습니다.

```text
3-38-190-53.nip.io
```

이 이름은 현재 공인 IP `3.38.190.53`을 가리킵니다. EC2 공인 IP가 바뀌면 이 주소도 다시 만들어야 합니다.

### HTTPS 포트 개방

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0728c434cd2c7d7d8 \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0 \
  --region ap-northeast-2
```

`443`은 HTTPS 통신의 표준 포트입니다. 웹브라우저가 인터넷에서 HTTPS로 접속해야 하므로 공개했습니다.

### Certbot 설치

`Certbot`은 Let’s Encrypt에서 HTTPS 인증서를 자동으로 발급받고 갱신하는 도구입니다. `인증서`는 브라우저에게 서버의 신원을 증명하는 파일이고, `개인키`는 그 증명을 위한 비밀 파일입니다. Certbot을 사용하면 인증서를 직접 만들고 갱신하는 복잡한 작업을 줄일 수 있습니다.

```bash
sudo apt install -y snapd
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -sf /snap/bin/certbot /usr/local/bin/certbot
certbot --version
```

- `snapd`: Snap 패키지 관리 프로그램입니다.
- `core`: Snap 프로그램 실행에 필요한 기본 구성입니다.
- `--classic`: Certbot이 서버 파일과 네트워크를 관리할 수 있게 합니다.
- `ln -sf`: `certbot` 명령을 쉽게 실행할 수 있는 연결을 만듭니다.

### 인증서 발급

```bash
sudo certbot certonly \
  --webroot \
  -w /tmp/portfolio-3-2 \
  -d 3-38-190-53.nip.io \
  --register-unsafely-without-email \
  --agree-tos \
  --non-interactive
```

- `certonly`: 웹서버 설정은 아직 바꾸지 않고 인증서만 발급합니다.
- `--webroot`: 현재 웹 루트에 인증 확인 파일을 잠시 만들어 검증합니다.
- `-w`: 인증 확인 파일을 둘 웹 루트입니다.
- `-d`: 인증서를 발급할 도메인입니다.
- `--agree-tos`: 약관에 동의합니다.
- `--non-interactive`: 질문을 화면에 묻지 않고 실행합니다.

결과:

```text
Successfully received certificate.
Certificate is saved at:
/etc/letsencrypt/live/3-38-190-53.nip.io/fullchain.pem
Key is saved at:
/etc/letsencrypt/live/3-38-190-53.nip.io/privkey.pem
This certificate expires on 2027-03-31.
```

`fullchain.pem`은 공개 인증서와 중간 인증서를 포함하고, `privkey.pem`은 비밀 개인키입니다. 개인키는 외부에 공개하면 안 됩니다.

### Docker Nginx HTTPS 설정

호스트에서 Nginx 설정 파일을 만들었습니다. 설정의 핵심은 다음과 같습니다.

- 80번으로 들어온 요청을 443번 HTTPS로 이동
- 443번에서 인증서와 개인키 사용
- 웹 파일은 기존 Docker 볼륨에서 제공

설정 검증:

```bash
sudo docker run --rm \
  -v /tmp/portfolio-3-2:/usr/share/nginx/html:ro \
  -v /tmp/portfolio-nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /etc/letsencrypt:/etc/letsencrypt:ro \
  nginx:alpine nginx -t
```

- `--rm`: 테스트가 끝나면 임시 컨테이너를 자동 삭제합니다.
- `-v /etc/letsencrypt:ro`: 인증서 디렉터리를 읽기 전용으로 연결합니다.
- `nginx -t`: Nginx 설정 문법을 검사합니다.

결과:

```text
syntax is ok
test is successful
```

검증 후 Docker 컨테이너를 80·443 두 포트로 다시 실행했습니다.

```bash
sudo docker rm -f portfolio-3-2
sudo docker run -d \
  --name portfolio-3-2 \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  -v /tmp/portfolio-3-2:/usr/share/nginx/html:ro \
  -v /tmp/portfolio-nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /etc/letsencrypt:/etc/letsencrypt:ro \
  nginx:alpine
```

### HTTPS 결과

```bash
curl -i https://3-38-190-53.nip.io/health
```

결과:

```text
HTTP/1.1 200 OK
OK
```

```bash
curl -I http://3-38-190-53.nip.io/
```

결과:

```text
HTTP/1.1 301 Moved Permanently
Location: https://3-38-190-53.nip.io/
```

- `301`: 영구적으로 다른 주소를 사용하라는 응답입니다.
- `Location`: 브라우저가 이동할 새 주소입니다.

브라우저에서도 `https://3-38-190-53.nip.io`를 열어 인증서 경고 없이 포트폴리오가 표시되는 것을 확인했습니다. HTTPS 보너스는 완료되었습니다.

## 11. 첨부 사진 증빙

아래 사진들은 지시문이 아니라 실제 실행 결과와 브라우저 표시 결과입니다.

### HTTPS 홈 화면

![HTTPS 포트폴리오 홈 화면](evidence/https-home.png)

### HTTPS About 화면

![HTTPS 포트폴리오 About 화면](evidence/https-about.png)

### HTTPS Skills 화면

![HTTPS 포트폴리오 Skills 화면](evidence/https-skills.png)

### HTTPS Projects와 Contact 화면

![HTTPS 포트폴리오 Projects Contact 화면](evidence/https-projects-contact.png)

사진에서 확인되는 정보는 다음과 같습니다.

- 브라우저 주소창의 `3-38-190-53.nip.io`
- 포트폴리오의 Home, About, Skills, Projects, Contact 영역
- HTTPS 상태에서 정적 이미지·CSS·JavaScript가 정상 표시되는 화면

### 최종 재실행 결과: 최소 권한 Role과 새 네트워크

처음의 기본 VPC 실습을 종료한 뒤, 과제 조건에 맞추어 `PortfolioDeployRole`로 새 네트워크와 EC2를 다시 만들었습니다. 아래 값이 최종 재실행 환경입니다.

| 항목 | 최종 값 |
|---|---|
| IAM Role | `PortfolioDeployRole` |
| VPC | `vpc-0ae6815f4b5cce334` / `10.20.0.0/16` |
| Public Subnet | `subnet-0fa055858cc1bca9b` / `10.20.1.0/24` / `ap-northeast-2a` |
| Internet Gateway | `igw-0d79c4027e23bfbbf` |
| Route Table | `rtb-07f3fd63404545fc0` |
| Security Group | `sg-01d1e217a676cd129` |
| EC2 | `i-005c0615128069ad2` |
| Public IP | `54.180.151.226` |
| Domain | `54-180-151-226.nip.io` |
| Docker image | `nginx:alpine` |

최종 외부 검증 결과는 `https://54-180-151-226.nip.io/health`에서 `200 OK`와 `OK`였습니다. HTTP 요청은 HTTPS로 `301 Moved Permanently` 리다이렉트되었습니다.

![최종 HTTPS 포트폴리오 브라우저 증빙](evidence/https-home-v2.png)

### 정리 후 리소스 및 Billing 증빙

EC2 (Elastic Compute Cloud) 종료 후 다음 상태를 확인했습니다.

- EC2 인스턴스 `i-011f15cf41d9a3d37`: `terminated`
- 실행 중인 EC2: 없음
- 남은 EBS (Elastic Block Store) 볼륨: 없음
- Elastic IP (Elastic IP address): 없음
- NAT Gateway (Network Address Translation Gateway): 없음
- Load Balancer (로드 밸런서): 없음

AWS Billing 화면에서는 월간 누계 비용 `US$0.11`이 표시되었습니다. 이 금액은 EC2를 종료하기 전에 사용한 시간에 이미 발생한 비용입니다. 종료 후에도 과거 사용 비용이 사라지지는 않으므로, 금액이 0이 아닌 것이 리소스 정리 실패를 의미하지는 않습니다.

![정리 후 Billing 및 리소스 목록 증빙](evidence/billing-after-cleanup.png)

최종 정리 명령의 조회 결과도 [evidence/cleanup-final-resource-list.txt](evidence/cleanup-final-resource-list.txt)에 보관했습니다. 실행 중인 EC2, 사용 중이거나 남아 있는 EBS (Elastic Block Store) 볼륨, NAT Gateway (Network Address Translation Gateway), Elastic IP (Elastic IP address)가 모두 조회되지 않았습니다.

### CloudTrail 생성 이력 증빙

CloudTrail (AWS CloudTrail) 조회 결과, 다음 최종 인프라 생성 이벤트의 `userIdentity.arn`에 모두 `assumed-role/PortfolioDeployRole/portfolio-deploy`가 표시되었습니다.

- `CreateVpc`
- `CreateSubnet`
- `CreateInternetGateway`
- `AttachInternetGateway`
- `CreateRouteTable`
- `CreateRoute`
- `CreateSecurityGroup`
- `RunInstances`

상세 텍스트 결과는 [evidence/cloudtrail-portfolio-deploy-role.txt](evidence/cloudtrail-portfolio-deploy-role.txt)에 보관했습니다.

## 12. 트러블슈팅 기록

### 문제 1: SSH 접속 시간 초과

#### 증상

컴퓨터를 종료한 뒤 다시 CloudShell에서 다음 명령을 실행했지만 접속이 되지 않았습니다.

```text
ssh: connect to host 3.38.190.53 port 22: Connection timed out
```

#### 원인

Security Group은 SSH 22번 포트를 이전 CloudShell IP `13.236.136.60/32`에만 허용하고 있었습니다. 컴퓨터를 다시 켜고 새 CloudShell을 열자 CloudShell 외부 IP가 `3.104.55.219`로 바뀌었습니다. AWS 입장에서는 새 IP가 허용 목록에 없었기 때문에 연결을 차단했습니다.

#### 확인 명령

```bash
CURRENT_IP=$(curl -s https://checkip.amazonaws.com)
echo "$CURRENT_IP"
```

결과:

```text
3.104.55.219
```

#### 해결 명령

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0728c434cd2c7d7d8 \
  --protocol tcp \
  --port 22 \
  --cidr 3.104.55.219/32 \
  --region ap-northeast-2
```

이 명령은 새 CloudShell IP 한 개만 SSH 대상으로 추가했습니다. 이후 SSH 접속이 성공했습니다.

#### 배운 점

SSH 접속이 안 될 때 무조건 EC2가 꺼졌다고 생각하면 안 됩니다. 다음을 차례로 확인해야 합니다.

1. EC2가 `running`인지 확인
2. 공인 IP가 바뀌지 않았는지 확인
3. Security Group 22번 출발지 IP 확인
4. 키 파일과 사용자 이름 확인

### 문제 2: 명령어의 자리표시자를 그대로 입력

#### 증상

다음 명령에서 오류가 발생했습니다.

```bash
--cidr <내공인IP>/32
```

#### 원인

`<내공인IP>`는 실제로 입력할 글자가 아니라 “여기에 본인의 IP를 넣으라”는 설명용 표시였습니다. Bash에서 `<`와 `>`는 파일 리디렉션 문자이므로 파일을 찾으려고 하다가 오류가 났습니다.

#### 해결

실제 IP를 넣었습니다.

```bash
--cidr 13.236.136.60/32
```

이후 CloudShell IP가 바뀐 뒤에는 다시 `3.104.55.219/32`를 추가했습니다.

### 문제 3: 호스트 Nginx와 Docker가 같은 포트를 사용

#### 원인

호스트 Nginx와 Docker 컨테이너가 모두 EC2의 80번 포트를 사용하려고 하면 두 프로그램이 동시에 같은 포트를 열 수 없습니다.

#### 해결

호스트 Nginx를 중지했습니다.

```bash
sudo systemctl disable --now nginx
```

그 후 Docker에 다음 포트 매핑을 주었습니다.

```text
호스트 80  → 컨테이너 80
호스트 443 → 컨테이너 443
```

### 문제 4: HTTP로 접속하면 HTTPS로 이동

#### 원인

보안 설정에서 HTTP를 계속 열어 두되, 실제 페이지는 HTTPS로만 제공하도록 설정했습니다.

#### 결과

```text
HTTP 301 → HTTPS
HTTPS 200 → 정상 포트폴리오
```

`301`은 실패가 아니라 HTTPS로 바꾸라는 정상적인 안내 응답입니다.

## 13. 제출물 체크리스트

### 공식 필수 제출물

- [x] `docs/architecture.png` 또는 `docs/architecture.pdf` 생성
- [x] README에 외부 접속 URL 기록
- [x] 외부 접속 브라우저 증빙 사진 확보
- [x] `docs/troubleshooting.md` 별도 파일 생성
- [x] `docs/cleanup-checklist.md` 별도 파일 생성
- [x] 정리 후 Billing 화면 또는 리소스 목록 증빙 — `evidence/billing-after-cleanup.png`

### 기술 요구사항

- [x] 서울 리전 사용
- [x] 새 VPC 생성 — `vpc-0ae6815f4b5cce334`
- [x] 새 Public Subnet 생성 — `subnet-0fa055858cc1bca9b`
- [x] Internet Gateway 연결 확인
- [x] `0.0.0.0/0 → Internet Gateway` 확인
- [x] Public IP가 있는 EC2
- [x] EC2 SSH 접속
- [x] Nginx 실행 확인
- [x] localhost HTTP 200
- [x] 외부 HTTP/HTTPS 접속
- [x] HTTP 80 공개
- [x] SSH 22 제한
- [x] IAM (Identity and Access Management) 최소 권한 Role 사용 — `PortfolioDeployRole`

### 보너스

- [x] Docker 설치
- [x] `nginx:alpine` 컨테이너 실행
- [x] `docker ps`에서 `Up` 확인
- [x] Docker 내부 HTTP 200
- [x] Docker 외부 HTTP 200
- [x] HTTPS 인증서 발급
- [x] HTTPS 외부 접속
- [x] HTTP→HTTPS 리다이렉트

## 14. 완료한 자원 정리

EC2 종료, 네트워크 리소스 삭제, Key Pair 삭제, IAM Role과 정책 삭제, 최종 리소스 목록 확인을 모두 완료했습니다. 정리 명령은 다음과 같으며, 실행 결과는 위의 증빙 파일에 기록했습니다.

```bash
sudo docker rm -f portfolio-3-2
exit
```

CloudShell에서 EC2를 종료합니다.

```bash
aws ec2 terminate-instances \
  --instance-ids i-011f15cf41d9a3d37 \
  --region ap-northeast-2
```

종료 상태 확인:

```bash
aws ec2 wait instance-terminated \
  --instance-ids i-011f15cf41d9a3d37 \
  --region ap-northeast-2
```

그 다음 확인할 항목입니다.

- EBS 볼륨이 `available`로 남아 있지 않은지
- Elastic IP를 만들었다면 Release했는지
- Docker 컨테이너와 EC2가 종료되었는지
- 실수로 만든 NAT Gateway나 Load Balancer가 없는지
- Billing Dashboard에 남은 과금 항목이 없는지

주의: 위 명령은 실제 AWS 자원을 종료하거나 삭제합니다. 이번 작업에서는 증빙을 저장한 뒤 실행했습니다.

## 15. 최종 평가

이번 작업은 “웹페이지를 EC2에 올리고 인터넷에서 접속”하는 핵심 목표와 Docker·HTTPS 보너스를 성공했습니다. 최소 권한 Role로 새 VPC·새 Public Subnet·EC2를 생성하고 검증한 뒤, CloudTrail 증빙과 실제 자원 정리까지 완료했습니다.

따라서 현재 판정은 다음과 같습니다.

```text
웹 서비스 공개:       완료
외부 접속 증빙:       완료
Docker 보너스:        완료
HTTPS 보너스:         완료
공식 문서 제출물:    완료
자원 정리 증빙:       완료
과제 전체 엄격 준수:  완료
```
