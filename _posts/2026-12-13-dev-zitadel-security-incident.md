---
title: "dev ZITADEL 관리자 계정이 뚫린 이유와 대응"
date: 2026-12-13 00:00:00 +0900
author: oogie
categories: [infra, security]
tags: [zitadel, envoy-gateway, tailscale, headscale, kubernetes, security]
use_math: false
toc: true
---

요새 보안이 참 화제인데, 우리도 보안 사고가 발생했다. dev 환경의 인증 서버(ZITADEL) 관리자 계정(`zitadel-admin`) 비밀번호가 변경됐다는 알림 메일을 받았는데, 팀에서 바꾼 사람이 없었다.

계정을 먼저 잠그고 두 가지를 조사했다. 어떻게 들어왔는지, 그리고 서비스 데이터까지 접근했는지였다.

상황을 이해하려면 우리 인증 구조부터 짧게 짚고 넘어가야 한다. 운영 환경과 dev 환경 모두 인증(auth)을 ZITADEL에 위임하고, `core-api`가 ZITADEL을 호출해 인증과 사용자 관리를 처리하는 구조다. 서비스의 API 경계는 세 갈래다.

| 주소 | 실제 서버 | 역할 | 로그인 수단 | 권한 판단 |
|---|---|---|---|---|
| `auth.example.com` | ZITADEL | 로그인, 토큰 발급, ZITADEL 관리 API | ZITADEL 계정 | ZITADEL 내부 |
| `api.example.com` | `core-api` (`app`) | 서비스용 API | ZITADEL 토큰 | Core DB tenant 멤버십 |
| `admin-api.example.com` | `core-api` (`admin`) | 내부 백오피스 API | Google 로그인 | Core DB 관리자 테이블 |

## 발생 원인

배포 설정과 로그인 기록을 보니 원인은 단순했다. ZITADEL은 빈 DB에서 처음 뜰 때 `FirstInstance` 설정으로 초기 관리자(IAM owner) 계정을 만든다. 값을 따로 주지 않으면 `zitadel-admin` / `Password1!`이 기본값으로 들어간다.

이 부분은 알고 있어서 prod에서는 초기에 비밀번호를 바꿔 두었고, 이번에도 prod 로그인 시도는 막혔다. 문제는 dev라서 방심한 두 가지가 겹쳤다는 점이다.

1. **dev의 `FirstInstance` 기본 비밀번호를 바꾸지 않았다.** Helm values에 `FirstInstance` 오버라이드가 없었는데, prod만 수동으로 비밀번호를 바꾸고 dev는 기본값 그대로 뒀다. `FirstInstance`는 빈 DB 초기화 때만 적용되므로, values를 고치지 않으면 재설치 시 같은 기본 계정이 다시 생긴다.
2. **dev를 공개 DNS로 인터넷에 열어뒀다.** 로그인 경로뿐 아니라 ZITADEL 관리 API(`/management/v1`, `/admin/v1` 등)와 관리 콘솔(`/ui/console`)까지 외부에서 바로 접근할 수 있었다.

## 피해 범위

공격자 IP를 찾아 차단한 뒤 Envoy 접근 로그와 ZITADEL 이벤트스토어를 시간순으로 확인했다.

웹 콘솔(`/ui/console`)을 쓴 게 아니었다. 공격자는 로그인 화면과 device flow(`/oauth/v2/device_authorization` → `/oauth/v2/token`)로 토큰을 발급받은 뒤, `curl`로 ZITADEL REST 관리 API(`/admin/v1`, `/management/v1`)를 직접 호출했다.

ZITADEL 이벤트스토어는 상태 변경만 기록하고 조회는 남기지 않아, 무엇을 봤는지는 게이트웨이 로그의 경로와 응답 크기로 추적했다. 조직 목록, 앱·SMTP 설정, 사용자 목록 조회에 수십 KB 응답이 여러 번 나갔다.

변경이 성공한 요청은 테스트 계정 하나의 비밀번호 변경과 백업용 서비스 계정 생성 두 건뿐이었고, 그 계정에 PAT(Personal Access Token)를 발급하려던 시도는 관리 경로를 막은 직후 403으로 차단됐다.

서비스 데이터와 prod는 무사했다. `core-api`의 `app` 레이어는 ZITADEL 토큰으로 사용자(`sub`)만 식별하고, 실제 권한은 Core DB의 tenant 멤버십으로 판단한다. ZITADEL의 role claim은 읽지 않는다.

공격자가 자가가입으로 만든 계정이나 ZITADEL 관리자 권한만으로는 멤버십을 만들 수 없어, 공개돼 있던 dev OpenAPI 스펙으로 수백 종의 RPC를 호출해 봤지만 전부 실패했다. `admin-api`는 Google OIDC(OpenID Connect) 기반이라 토큰이 발급되지 않았고, prod도 로그와 이벤트스토어에서 로그인 성공이나 유출 흔적이 없었다.

다만 남은 위험이 하나 있었다. ZITADEL 관리자가 Core 권한을 새로 만들지는 못해도, 실제 사용자의 비밀번호를 바꾸면 그 사람으로 로그인할 수 있다. 그러면 `core-api`는 그 사용자의 멤버십을 그대로 인정한다.

실제로 테스트 계정 하나의 비밀번호가 바뀌어 있었고, 차단 전까지 그 계정으로 앱 API를 호출하지 않았을 뿐이었다.

## 대처 내용

### ZITADEL 관리 경로 차단과 재발 방지

공격자 IP를 막은 데 이어, ZITADEL에서 열어둘 경로와 닫을 경로를 나눴다.

- **로그인 경로**(`/ui/v2/login/*`, `/oauth/v2/*`): 브라우저 로그인과 토큰 발급에 필요해 외부에 열어둔다.
- **관리 API**(`/management/v1`, `/admin/v1`, `/v2` 등): `core-api`가 초대 사용자 생성과 조직 멤버 조회에 쓴다.
- **관리 콘솔**(`/ui/console`): 운영 시에만 쓴다.

Envoy Gateway의 `SecurityPolicy`로 관리 API와 콘솔 경로에 allowlist를 걸어 클러스터 내부 대역만 허용했다(`defaultAction: Deny`).

- 파드 대역(`10.244.0.0/16`): `core-api` 등 클러스터 내부 컨테이너
- 노드 대역(`10.x.0.0/16`): AKS(Azure Kubernetes Service) VM의 VNet 대역
- `127.0.0.1/32`: `kubectl port-forward`용 운영 접속

<figure markdown="1">

![Envoy Gateway에서 ZITADEL 관리 경로에 SecurityPolicy allowlist를 적용하기 전과 후 비교. 적용 전에는 외부 공인 IP도 관리 경로로 들어올 수 있었고, 적용 후에는 외부 요청이 로그인 경로만 통과하며 관리 경로는 403으로 차단된다.](/assets/img/posts/zitadel-security/mgmt-route-before-after.svg)

<figcaption>이 단계는 prod와 dev 공통 정책이라 브라우저 로그인 경로는 열어 두고 관리 경로만 막았다. dev의 로그인 경로까지 외부에서 닫는 작업은 다음 단계에서 처리했다.</figcaption>
</figure>

외부 IP는 사무실 IP도 넣지 않아 브라우저로 콘솔에 들어가면 `RBAC: access denied`가 뜬다.

`core-api`는 공개 도메인(`https://auth.dev.example.com`)으로 ZITADEL을 호출하지만, 클러스터 안에서 LB(Load Balancer) IP로 보낸 요청은 `kube-proxy`가 바로 Envoy로 넘겨 출발지가 파드 IP(`10.244.x.x`)로 찍히므로 정상 통과한다.

IP allowlist만 쓰면 `X-Forwarded-For` 헤더를 속여 우회할 수 있지 않을까 확인해 봤다. 클러스터에 Envoy `ClientTrafficPolicy`가 없어 Envoy는 헤더가 아니라 실제 TCP 출발지 IP만 본다. 외부에서 `X-Forwarded-For`, `X-Real-IP`에 내부 IP를 실어 보내도 전부 403이 나왔다.

`auth` 네임스페이스에 `NetworkPolicy`가 없어 내부 파드는 어차피 `zitadel:8080`에 직접 붙을 수 있으므로, gateway에서 관리 경로를 완전히 빼지 않고 RBAC(Role-Based Access Control) 차단만 유지했다.

긴급으로 `kubectl` 적용한 정책은 GitOps로 옮기고, 기본 비밀번호와 로그 설정도 함께 고쳤다.

- `FirstInstance` 비밀번호를 무작위 Secret으로 주입하고, 기본값이 들어가면 CI가 실패하도록 막았다.
- 로그인·초대·device flow에 IP별 rate limit을 걸고, 자가가입 비활성화·비밀번호 실패 잠금·보안 이벤트 알림을 켰다.
- 게이트웨이 접근 로그에 `grpc-status`와 `x-zitadel-orgid`를 추가해 gRPC 성공 여부와 조회 대상 조직을 추적할 수 있게 했다.

### Headscale로 dev 외부 접근 차단

관리 경로는 막았지만 dev 자체가 인터넷에 열려 있었다. dev는 내부 용도이므로 Headscale 망에 들어온 단말만 접속할 수 있도록 제한했다.

단순하게는 Envoy allowlist에 Tailscale 대역(`100.64.0.0/10`)을 넣으면 될 것 같았다. 하지만 dev 도메인이 공인 LB IP를 가리키고 있어, Tailscale을 켠 노트북이라도 일반 인터넷을 타고 나가 Envoy에는 노트북 공인 IP가 찍힌다.

그래서 클러스터 안에 `tailscale/tailscale` 컨테이너를 별도 Deployment로 띄워 Headscale의 **subnet router**로 붙였다. 이 파드가 dev LB IP(`/32`)를 광고하고 단말에서 `--accept-routes`를 켜면, 기존 도메인으로 보낸 요청이 WireGuard 터널을 거쳐 클러스터 안의 subnet router 파드로 들어온다.

<figure markdown="1">

![dev 클러스터를 Headscale subnet router 뒤로 숨기기 전과 후 비교. 적용 전에는 외부와 팀원 모두 공인 IP로 dev Envoy Gateway에 들어왔고, 적용 후에는 외부 공인 IP가 클러스터 경계에서 403으로 차단되며 Headscale tailnet 단말만 subnet router 파드를 거쳐 들어온다.](/assets/img/posts/zitadel-security/dev-headscale-isolation.svg)

<figcaption>dev Gateway 전체에 내부 대역 allowlist를 적용한 전후 비교.</figcaption>
</figure>

Envoy 입장에서는 출발지가 subnet router 파드 IP(`10.244.x`)로 찍힌다. 덕분에 도메인, DNS-01 TLS 인증서, OAuth redirect URI를 바꾸지 않고도 dev Gateway 전체에 내부 대역만 허용하는 규칙 하나로 외부 접근을 닫을 수 있다.

Gateway부터 닫으면 기존 접속이 바로 막히기 때문에, 아래 순서로 새 경로를 먼저 열고 검증한 뒤 닫았다.

1. **호출자 확인**: dev Loki 로그에서 최근 출발지를 집계해 tailnet 밖에서 호출하는 내부 단말과 CI를 먼저 추렸다.
2. **subnet router 배포**: `tailscale/tailscale` Deployment에 `--login-server`, `TS_ROUTES=<dev LB IP>/32`, Key Vault의 Headscale pre-auth key를 넣어 GitOps로 배포하고 Headscale에서 `/32` route를 승인했다.
3. **클라이언트·CI 전환**: 내부 단말에 `--accept-routes`를 켜고, GitHub Actions에는 `tailscale/github-action`을 붙였다.
4. **검증 후 차단**: 노트북 요청이 Envoy 로그에 파드 IP(`10.244.x`)로 찍히는 것을 확인한 뒤, dev Gateway 전체에 내부 대역만 허용하는 `SecurityPolicy`를 걸었다.

## 마치며

조치를 마친 뒤 외부 공인 IP에서 dev 도메인으로 요청을 보내 보니 로그인 경로까지 전부 403으로 막혔고, Headscale에 붙은 단말에서만 정상 접속됐다. 기본 비밀번호 검증과 ZITADEL 관리 경로 제한도 prod와 dev 모두 GitOps·CI로 묶어 두어, 다시 설치하더라도 같은 구멍이 열리지 않도록 정리했다.

돌이켜 보면 복잡한 취약점이 아니라 "dev니까 괜찮겠지" 하고 넘긴 당연한 기본 설정이 그대로 문제가 됐다. 개발 환경이라도 외부에 열려 있는 경로와 기본 계정은 운영 환경처럼 신경 써야겠다는 교훈을 얻었다.
