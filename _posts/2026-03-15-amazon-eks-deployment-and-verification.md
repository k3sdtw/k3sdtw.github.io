---
title: "1주차 - EKS 킥오프"
date: 2026-03-15 10:00:00 +0900
categories: [AEWS4]
tags: [eks, aws, kubernetes, networking, security, private-endpoint]
---
## TL;DR

- 가시다님이 진행하는 AEWS 4기 과정에서 배운 내용을 정리합니다.
- EKS Control Plane은 AWS Managed VPC 안에서 3 AZ에 분산 배치되고, API Server 앞에는 NLB가 붙어있다
- Endpoint 모드는 3가지: Public / Public+Private / Private. 핵심 차이는 워커 노드가 API Server를 어떤 경로로 찾아가느냐
- Private으로 가려면 VPC Endpoint(ECR, S3, STS 등)를 먼저 깔아놔야 한다. 안 그러면 노드가 이미지도 못 받고 인증도 못 함
- kubelet이 `aws eks get-token`으로 STS 호출해서 인증하기 때문에 STS Endpoint가 빠지면 노드 등록 자체가 안 된다
- Public → Private 전환할 때는 인프라(VPC Endpoint, SG, DNS)를 먼저 다 세팅하고 나서 전환해야 사고가 안 남

---

## 개요

가시다님이 진행하시는 AEWS 4기 과정에서 학습한 내용을 정리한 내용입니다.
1주차에는 기본적인 구성 배포와 Fully Public, Public & Private, Fully Private 구성의 EKS 아키텍처 구성에 대해 학습했습니다.


---

## EKS Control Plane은 어떻게 생겼나

EKS를 만들면 내 VPC가 아닌 **AWS가 관리하는 별도 VPC**에 Control Plane이 올라간다. API Server 2대, etcd 3대가 3개 AZ에 걸쳐서 배치되는 구조다.

여기서 중요한 건 세 가지:
- **API Server** 앞에 NLB가 붙어서 로드밸런싱
- **etcd**는 예전에는 CLB를 거쳐서 통신했는데, 지금은 API Server가 직접 ENI-to-ENI로 연결
- **EKS owned ENI**라는 게 내 VPC 서브넷에 꽂혀서, Control Plane ↔ 워커 노드 간 다리 역할

> NLB를 쓰는 이유가 궁금했는데, ALB는 내부적으로 VM 기반이라 warm-up이 필요하고, NLB는 Hyperplane이라는 AWS 자체 분산 시스템 위에서 돌아간다. L4에서 메모리 기반으로 처리하니까 초당 수억 연결을 수십 ms 미만으로 처리할 수 있다고 한다. API Server처럼 수백~수천 노드가 동시에 붙는 상황에서는 NLB가 맞다.
{: .prompt-info }

### API ↔ etcd 통신이 바뀐 이유

re:Invent 2021 영상에서 나온 건데, 초기 EKS는 API Server → CLB → etcd 구조였다. CLB를 한 번 더 거치니까 latency도 늘고, CLB 자체가 스케일링 병목이 됐다고 한다.

지금은 CLB를 걷어내고 API Server가 각 etcd 노드에 직접 연결한다. 재밌는 건 Pods, Nodes, Secrets 같은 리소스 타입별로 **독립적인 etcd 클라이언트 연결**을 만든다는 것. 특정 리소스 타입의 etcd 연결이 문제가 생겨도 다른 타입에는 영향이 안 간다.

---

## Endpoint Access 3가지 모드

실습하면서 가장 헷갈렸던 부분이 이거다. 셋 다 Control Plane → 워커 방향은 EKS owned ENI를 타는 건 똑같은데, **워커 → API Server** 방향이 달라진다.

### Public (기본값)

| 통신 경로 | 경유 |
|-----------|------|
| Control Plane → Worker kubelet | EKS owned ENI |
| Worker → API Server | **퍼블릭 도메인 (인터넷 경유)** |
| kubectl → API Server | 퍼블릭 도메인 |

```bash
aws eks describe-cluster --name myeks | jq '.cluster.resourcesVpcConfig'
# "endpointPublicAccess": true,
# "endpointPrivateAccess": false
```

이 모드에서 좀 찝찝한 게, 워커 노드의 kubelet이 API Server 갈 때 **인터넷을 타고 나갔다 돌아온다**는 것이다. 내 VPC 안에 있는 노드가 같은 클러스터의 API Server 가는데 NAT Gateway를 거친다니 좀 비효율적이다. 비용도 비용이고.

### Public + Private

| 통신 경로 | 경유 |
|-----------|------|
| Control Plane → Worker kubelet | EKS owned ENI |
| Worker → API Server | **Private Hosted Zone → EKS owned ENI** |
| kubectl (외부) → API Server | 퍼블릭 도메인 |

이게 핵심인데, Private을 켜는 순간 EKS가 **Route 53 Private Hosted Zone**을 자동으로 만든다. VPC 안에서 API Endpoint 도메인을 질의하면 퍼블릭 IP가 아니라 EKS owned ENI의 프라이빗 IP가 응답으로 온다. 그래서 워커 노드 트래픽이 VPC 밖으로 안 나간다.

외부에서 kubectl 치는 건 여전히 퍼블릭으로 가니까, 운영자 입장에서는 크게 달라지는 게 없다. 실무에서 가장 많이 쓰는 모드인 것 같다.

### Private Only

| 통신 경로 | 경유 |
|-----------|------|
| Control Plane → Worker kubelet | EKS owned ENI |
| Worker → API Server | Private Hosted Zone → EKS owned ENI |
| kubectl → API Server | **VPC 내부 또는 VPN/DirectConnect 필수** |

```bash
aws eks update-cluster-config --name myeks \
  --resources-vpc-config endpointPublicAccess=false,endpointPrivateAccess=true
```

여기서부터 진짜 빡세진다. 외부에서 `dig +short`로 API Endpoint를 조회하면 **아무것도 안 나온다**. DNS 질의 자체가 안 된다. kubectl을 치려면 무조건 VPC 안에 들어가야 한다.

> 처음에 Private으로 전환하고 내 로컬에서 kubectl이 안 먹혀서 당황했는데, 당연한 거였다. 외부에서 API Endpoint DNS가 해석이 안 되니까.
{: .prompt-warning }

---

## Private 모드에서 트래픽이 실제로 어떻게 흐르나

### EKS owned ENI

EC2 콘솔에서 네트워크 인터페이스를 보면 description에 "Amazon EKS"가 붙은 ENI가 보인다. 이게 EKS owned ENI다.

```bash
aws ec2 describe-network-interfaces \
  --filters "Name=description,Values=*Amazon EKS*" \
  --query 'NetworkInterfaces[].{ID:NetworkInterfaceId,SubnetId:SubnetId,PrivateIp:PrivateIpAddress,AZ:AvailabilityZone}' \
  --output table
```

좀 묘한 게, ENI 자체는 내 VPC 서브넷에 있는데 연결된 인스턴스는 AWS 소유다. NIC는 내 집에 있는데 케이블 반대쪽 끝은 AWS 집으로 연결된 느낌이랄까. API Server가 2대니까 ENI도 2개 생긴다.

### 워커 → API Server

```
kubelet이 API Endpoint 도메인으로 DNS 질의
    ↓
Route 53 Private Hosted Zone이 EKS owned ENI 프라이빗 IP 응답
    ↓
VPC 내부 라우팅으로 EKS owned ENI까지 도달
    ↓
Cross-account ENI 연결을 타고 AWS Managed VPC로 넘어감
    ↓
API Server에 도착
```

실제로 노드에 SSH 들어가서 `ss -tnp`로 확인해보면 kubelet의 Peer Address가 EKS owned ENI의 IP와 일치하는 걸 볼 수 있다.

```bash
for i in $NODE1 $NODE2; do
  echo ">> node $i <<"
  ssh ec2-user@$i sudo ss -tnp | grep -E "kubelet|kube-proxy|aws-k8s-agent"
  echo
done
```

### API Server → 워커 (kubectl exec, logs)

`kubectl exec`이나 `kubectl logs`를 실행하면 반대 방향으로 흐른다. API Server가 EKS owned ENI를 통해 워커 노드의 kubelet(10250 포트)에 접속한다.

```bash
# 한 터미널에서 exec 걸어두고
kubectl exec -it -n kube-system deploy/kube-ops-view -- bash

# 다른 터미널에서 확인하면 새 연결이 보인다
ssh ec2-user@$NODE1 sudo ss -tnp | grep kubelet
```

kubelet TLS 인증서의 SAN을 보면 노드의 사설IP, 공인IP 둘 다 들어있는데, Private 환경에서는 사설IP로 TLS 핸드셰이크가 일어난다.

---

## Private 환경 만들 때 빠뜨리면 안 되는 것들

### kubectl은 어떻게 접근할 건지

외부에서 API에 못 붙으니까 방법을 정해야 한다.

| 방법 | 한 줄 요약 |
|------|-----------|
| Bastion Host | VPC 안에 EC2 하나 두고 거기서 kubectl. 제일 단순 |
| AWS Client VPN | 내 노트북에서 VPN 연결. 편하긴 한데 비용 나옴 |
| SSM Session Manager | 포트 포워딩으로 접근. 인바운드 안 열어도 됨 |
| Direct Connect | 온프레미스에서 전용선. 가장 안정적인데 비쌈 |

실습에서는 Bastion Host가 제일 깔끔했다. SSM도 괜찮은데 설정이 좀 번거롭다.

```bash
# SSM 포트 포워딩 예시
aws ssm start-session \
  --target i-0xxxxx \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["API_ENDPOINT_IP"],"portNumber":["443"],"localPortNumber":["6443"]}'
```

### VPC Endpoint는 꼭 만들어야 한다

Private 환경에서는 워커 노드가 인터넷으로 못 나가니까, AWS 서비스 호출할 때도 VPC Endpoint를 통해야 한다. 이거 빠뜨리면 별의별 에러가 다 나온다.

| VPC Endpoint | 없으면 어떻게 되나 |
|--------------|-------------------|
| `ecr.api` + `ecr.dkr` | 이미지 pull 실패, ImagePullBackOff |
| `s3` (Gateway) | ECR 이미지 레이어를 못 받음 (레이어가 S3에 있다) |
| `sts` | kubelet이 토큰 발급 못 받아서 노드 등록 실패 |
| `ec2` | 노드 메타데이터 조회 실패 |
| `logs` | CloudWatch Logs 전송 실패 |
| `elasticloadbalancing` | ALB/NLB Ingress 생성 실패 |

```bash
# Interface 타입 Endpoint 생성
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxx \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.ap-northeast-2.ecr.api \
  --subnet-ids subnet-aaa subnet-bbb \
  --security-group-ids sg-xxxxx \
  --private-dns-enabled
```

> 처음에 VPC Endpoint 안 만들고 Private으로 전환했다가 파드가 전부 ImagePullBackOff 터진 적 있다. ECR 이미지 레이어가 S3에 있다는 걸 몰랐는데, S3 Gateway Endpoint까지 만들어줘야 한다.
{: .prompt-danger }

### 보안 그룹 설계

그림으로 보면 이해가 빠르다:

```
┌─────────────────────────────────────────────────────┐
│ EKS Cluster Security Group (Control Plane)          │
│                                                     │
│  Inbound:                                           │
│    TCP 443  ← Worker Node SG (kubelet → API)        │
│    TCP 443  ← Bastion SG (kubectl)                  │
│                                                     │
│  Outbound:                                          │
│    TCP 10250 → Worker Node SG (API → kubelet)       │
│    TCP 53    → Worker Node SG (CoreDNS)             │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Worker Node Security Group                          │
│                                                     │
│  Inbound:                                           │
│    TCP 10250 ← Cluster SG (kubelet)                 │
│    TCP 53    ← Cluster SG (CoreDNS)                 │
│    ALL      ← Self (노드 간 통신)                    │
│                                                     │
│  Outbound:                                          │
│    TCP 443  → Cluster SG (API 통신)                  │
│    TCP 443  → VPC Endpoint SG (AWS 서비스)           │
│    ALL      → Self (노드 간 통신)                    │
└─────────────────────────────────────────────────────┘
```

### DNS 설정

Private 켜면 EKS가 Route 53 Private Hosted Zone을 알아서 만들어주긴 하는데, VPC의 `enableDnsSupport`랑 `enableDnsHostnames`가 `true`여야 동작한다. terraform으로 VPC 만들 때 기본값이 false인 경우가 있어서 확인해봐야 한다.

```bash
# VPC 안에서 질의하면 프라이빗 IP 응답
dig +short $APIDNS
# 192.168.1.100
# 192.168.3.200

# VPC 밖에서 질의하면 아무것도 안 나옴
```

---

## kubelet 인증은 어떻게 되나

이 부분이 처음에 좀 헷갈렸다. kubelet이 API Server에 붙을 때 kubeconfig를 보면 `aws eks get-token`을 exec로 호출하게 되어있다.

```yaml
# /var/lib/kubelet/kubeconfig
users:
  - name: kubelet
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: aws
        args:
          - "eks"
          - "get-token"
          - "--cluster-name"
          - "myeks"
          - "--region"
          - "ap-northeast-2"
```

이게 내부적으로 `sts:GetCallerIdentity`의 pre-signed URL을 만들어서 토큰으로 쓴다. 그래서 **STS VPC Endpoint가 없으면 kubelet이 토큰 자체를 못 만들어서 노드 등록이 안 된다**. Private 환경에서 노드가 NotReady로 계속 남아있으면 STS Endpoint부터 확인해봐야 한다.

```bash
# kubelet TLS 인증서 확인
cat /var/lib/kubelet/pki/kubelet-server-current.pem | openssl x509 -text -noout
# Subject: O=system:nodes, CN=system:node:ip-192-168-2-110...
# SAN: IP Address:192.168.2.110, IP Address:54.180.255.23
```

kubelet TLS 인증서는 `RotateKubeletServerCertificate` 옵션이 켜져있어서 자동으로 rotation된다. 유효 기간은 약 45일이고, 만료 전에 알아서 새 CSR을 만든다.

---

## 트러블슈팅 기록

실습하면서 겪은 것들 위주로 정리.

### 노드가 NotReady에서 안 넘어갈 때

대부분 네트워크 문제다. 순서대로 확인:

```bash
# 1. kubelet이 API Server에 연결 됐는지 - ESTAB이면 정상, SYN-SENT면 통신 불가
ssh ec2-user@$NODE1 sudo ss -tnp | grep kubelet

# 2. EKS owned ENI가 살아있는지
aws ec2 describe-network-interfaces \
  --filters "Name=description,Values=*Amazon EKS*" \
  --query 'NetworkInterfaces[].{Status:Status,SubnetId:SubnetId}'

# 3. 보안 그룹에서 443 허용하고 있는지
aws ec2 describe-security-groups \
  --filters "Name=tag:Name,Values=myeks-cluster-sg" \
  --query 'SecurityGroups[*].IpPermissions'

# 4. 노드 안에서 API Endpoint DNS 해석되는지
dig +short $APIDNS
# 여기서 응답 없으면 Private Hosted Zone이나 VPC DNS 설정 문제
```

### ImagePullBackOff

대부분 VPC Endpoint 문제다.

```bash
# ECR Endpoint 있는지
aws ec2 describe-vpc-endpoints \
  --filters "Name=service-name,Values=com.amazonaws.ap-northeast-2.ecr.dkr" \
  --query 'VpcEndpoints[].{State:State,SubnetIds:SubnetIds}'

# S3 Gateway Endpoint도 확인 (ECR 이미지 레이어가 S3에 있다)
aws ec2 describe-vpc-endpoints \
  --filters "Name=service-name,Values=com.amazonaws.ap-northeast-2.s3" \
  --query 'VpcEndpoints[].{State:State,RouteTableIds:RouteTableIds}'
```

### CoreDNS가 안 될 때

```bash
kubectl get pod -n kube-system -l k8s-app=kube-dns -o wide
kubectl get cm -n kube-system coredns -o yaml

# 보안 그룹에서 53 포트 허용 확인
aws ec2 describe-security-groups \
  --filters "Name=tag:Name,Values=myeks-node-group-sg" \
  --query 'SecurityGroups[*].IpPermissions[?FromPort==`53`]'
```

---

## Public → Private 전환할 때 순서

이건 순서가 중요하다. 전환 먼저 하고 인프라 세팅하면 그 사이에 노드가 다 죽는다.

1. VPC Endpoint 생성 (ECR, S3, STS, EC2, Logs)
2. VPC Endpoint 보안 그룹에 443 인바운드 허용
3. kubectl 접근 경로 확보 (Bastion이든 VPN이든)
4. VPC DNS 설정 확인 (`enableDnsSupport`, `enableDnsHostnames` = true)
5. 전환 전 현재 노드의 Peer Address 기록해두기 (나중에 비교용)

```bash
# 전환
aws eks update-cluster-config --name myeks \
  --resources-vpc-config endpointPublicAccess=false,endpointPrivateAccess=true

# 상태 확인 (몇 분 걸린다)
aws eks describe-update --name myeks --update-id <UPDATE_ID>
```

> 전환 중 몇 분간 API 접근이 불안정하다. 운영 환경이면 점검 시간 잡고 해야 한다.
{: .prompt-warning }

전환 끝나면 확인:

```bash
# DNS가 프라이빗 IP로 응답하는지
dig +short $APIDNS

# 노드 상태
kubectl get nodes

# 시스템 파드 정상인지
kubectl get pod -n kube-system

# kubelet Peer Address가 프라이빗 IP인지
ssh ec2-user@$NODE1 sudo ss -tnp | grep kubelet
```
