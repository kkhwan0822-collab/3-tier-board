# AWS 멀티 VPC 기반 3-Tier 게시판/방명록 서비스

- **기간**: 2026.04.09 ~ 2026.04.11 (3일) / **형태**: 개인 프로젝트
- **담당**: 멀티 VPC 네트워크 설계, RDS Proxy 연동, ALB 경로 기반 라우팅 구성
- FastAPI와 Aurora MySQL로 만든 게시판/방명록을 역할별로 나눈 VPC 3개 위에 구축하고, 도메인 하나(`www.kkhwan.cloud`)로 들어오는 요청을 경로별로 서로 다른 VPC로 라우팅

## 결과 요약

- VPC 3개를 애플리케이션 2개와 DB 1개로 역할을 나누고 Peering 3개로 연결
- 외부 ALB에서 내부 ALB로 넘기는 2단 라우팅으로 도메인 하나에서 경로별로 다른 VPC 서비스 제공
- DB 자격 증명을 코드에 두지 않고 Secrets Manager에서 조회하도록 구성
- `/`, `/board`, `/company`, `/guest` 4개 경로가 각 VPC 서비스로 정상 연결되는 것 확인

## 아키텍처

![VPC 구성도](./images/VPC_Connect_구성도_박스삭제.png)

| VPC | CIDR | 용도 |
|---|---|---|
| std5-aws-vpc1 | 10.1.0.0/16 | 메인 페이지(`/`), 게시판(`/board`) — Nginx, FastAPI, ASG |
| std5-db-vpc2 | 10.2.0.0/16 | Aurora MySQL(Multi-AZ), RDS Proxy |
| std5-aws-vpc3 | 10.3.0.0/16 | 회사 소개(`/company`), 방명록(`/guest`) — Nginx, FastAPI, ASG |

각 VPC는 가용 영역별 Public과 Private 서브넷으로 나누고, Public 서브넷에 NAT Gateway, Private 서브넷에 Nginx와 FastAPI EC2를 배치

```
사용자
  ↓ Route 53 (www.kkhwan.cloud)
외부 ALB
  ├─ "/", "/board"        → VPC-1 내부 ALB → VPC-1 Nginx / FastAPI
  └─ "/company", "/guest" → VPC-3 내부 ALB → VPC-3 Nginx / FastAPI
                                       ↓
                            VPC Peering (1↔2, 2↔3, 1↔3)
                                       ↓
                            VPC-2: RDS Proxy → Aurora MySQL
```

## 핵심 설계 포인트

- **VPC 역할 분리와 Peering**: DB 전용 VPC(VPC-2)와 애플리케이션 VPC(VPC-1, VPC-3)를 나누고 Peering 3개(1↔2, 2↔3, 1↔3)로 연결. DB는 Private 서브넷에만 두고 RDS Proxy를 거쳐 접근하도록 구성
- **RDS Proxy와 Secrets Manager**: RDS Proxy 인증에 IAM 역할과 Secrets Manager 보안 암호를 연결. 애플리케이션은 DB 자격 증명을 코드에 두지 않고 `boto3`로 Secrets Manager에서 조회. EC2가 시작될 때마다 이 권한을 갖도록 IAM 역할을 시작 템플릿의 인스턴스 프로파일로 지정
- **ALB 2단 라우팅**: 외부 ALB가 도메인 전체 요청을 받아 `/`, `/board`는 VPC-1 내부 ALB로, `/company`, `/guest`는 VPC-3 내부 ALB로 전달. 내부 ALB의 네트워크 인터페이스 프라이빗 IP를 외부 ALB의 IP 대상 그룹에 등록해 VPC 사이 트래픽을 연결
- **시작 템플릿 4개와 ASG**: VPC마다 Nginx와 FastAPI 시작 템플릿을 따로 만들어 ASG로 운영. userdata로 서버가 뜰 때 설정과 애플리케이션이 자동 배포되도록 구성
- **한글 처리 통일**: Nginx는 `charset utf-8`, DB는 `utf8mb4`(`utf8mb4_unicode_ci`)로 맞춰 화면부터 DB까지 한글 처리를 통일

## 트러블슈팅

### 1) RDS Proxy 인증 실패

RDS Proxy가 Secrets Manager의 DB 자격 증명을 읽지 못해 연결이 계속 실패. → Proxy IAM 역할에 `secretsmanager:GetSecretValue` 권한이 빠진 것을 확인하고 추가해 해결

### 2) ALB 리스너 규칙 우선순위 오설정

`/board`로 요청해도 계속 기본 규칙(Nginx 대상 그룹)으로 라우팅됨. ALB 리스너 규칙은 숫자가 낮을수록 먼저 평가되는데 `/board` 규칙이 기본 규칙(`/`)보다 뒤에 있었음. → `/board` 규칙을 우선순위 1번, `/`를 2번으로 조정해 해결

### 3) FastAPI 대상 그룹 unhealthy

FastAPI 대상 그룹의 상태 검사가 기본 경로(`/`)로 되어 있는데 FastAPI에는 `/` 경로가 없어 404를 반환하며 unhealthy 발생. → 상태 검사 경로를 실제 API 경로(VPC-1 `/board`, VPC-3 `/guest`)로 바꿔 해결

### 4) 한글 깨짐

Nginx로 서빙한 HTML과 API 응답의 한글이 깨짐. Nginx 기본 설정에 charset이 지정되어 있지 않았음. → `/etc/nginx/conf.d/charset.conf`에 `charset utf-8;`을 추가해 해결

## 결과

| 주소 | 내용 |
|---|---|
| `www.kkhwan.cloud` | 메인 페이지, 실시간 게시판(VPC-1)과 최근 방명록(VPC-3) 표시 |
| `www.kkhwan.cloud/company` | 회사 소개 페이지 (VPC-3) |
| `www.kkhwan.cloud/board` | 게시판 API, JSON (VPC-1) |
| `www.kkhwan.cloud/guest` | 방명록 API, JSON (VPC-3) |

## 한계와 개선 방향

- RDS Proxy 엔드포인트로 접속 테스트까지 했지만, 최종 애플리케이션 코드(`main.py`)의 DB 주소는 Aurora 클러스터 엔드포인트로 남아 있음 → 프록시 엔드포인트로 변경 필요
- EC2 역할에 `SecretsManagerReadWrite`, `AmazonRDSFullAccess` 관리형 정책을 썼음 → 필요한 보안 암호와 동작만 허용하는 최소 권한 정책으로 좁힐 필요
- 방명록 비밀번호가 평문으로 저장됨 → 해시로 저장하도록 개선 필요

## 폴더 구조

```
.
├── README.md
├── images/
│   └── VPC_Connect_구성도_박스삭제.png
├── vpc1-nginx/
│   └── userdata.sh          # VPC-1 Nginx 시작 템플릿 (메인 페이지)
├── vpc1-fastapi/
│   ├── main.py              # VPC-1 FastAPI (/board)
│   ├── fastapi.service      # systemd 유닛 파일
│   └── userdata.sh          # VPC-1 FastAPI 시작 템플릿
├── vpc3-nginx/
│   └── userdata.sh          # VPC-3 Nginx 시작 템플릿 (회사 소개 페이지)
└── vpc3-fastapi/
    ├── main.py              # VPC-3 FastAPI (/guest)
    ├── fastapi.service
    └── userdata.sh
```
