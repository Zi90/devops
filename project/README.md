# 방명록 (DevOps 프로젝트)

> 컴퓨터정보공학과 202544073 박건희
> 코드를 고치고 PR만 올리면, 검사·빌드·배포가 자동으로 이어져 화면까지 바뀌도록 만들었다.

| before | after |
|---|---|
| ![before](images/before.png) | ![after](images/after.png) |
| 부제 "프로젝트", 파란 테마, 글 1개 | ConfigMap의 `THEME_COLOR`만 바꿈 → 초록 테마, Pod 교체, 글은 그대로 |

발표 자료: [`DevOps_프로젝트_발표_박건희.pptx`](DevOps_프로젝트_발표_박건희.pptx)

## 1. 아키텍처

```text
코드 ──git push──▶ GitHub (Zi90/devops)
                     │ PR + Branch Protection (필수 검사: build)
                     ▼
              GitHub Actions ──lint & test & build──▶ ghcr.io/zi90/guestbook:<커밋 해시>
                                                              │ 이미지 pull
   deployment.yaml의 image 태그를 바꾸는 PR                    │
                     │                                        ▼
                     ▼              ┌──────────── Kubernetes (minikube) ─────────────┐
                  Argo CD ──sync──▶ │ [Service guestbook, NodePort 30080]            │
           (guestbook/k8s 감시,     │        │ selector: app=guestbook               │
            prune + selfHeal)       │ [Deployment guestbook, replicas 2] ── Pod ── Pod│ ◀── ConfigMap, Secret
                                    │        │                                       │
                                    │ [Service redis, ClusterIP] ── [Deployment redis] ── Pod │
                                    └─────────────────────────────────────────────────┘
                                                     ▲
사용자 ──브라우저──────────────────────────────────────┘
```

사람이 하는 일은 **코드 수정, PR, 머지**뿐이다. 나머지(검사, 이미지 빌드, 게시, 클러스터 반영, Pod 복구)는 시스템이 한다.

## 2. 기술 스택

| 분류 | 사용한 것 | 배운 주차 |
|---|---|---|
| 앱 | Python 3.12, Flask, Redis 7 | - |
| 버전 관리 | Git, GitHub, gh CLI (브랜치 → PR → 스쿼시 머지) | 2~3주차 |
| 컨테이너 | Docker, Dockerfile, ghcr.io | 4~6주차 |
| 로컬 다중 컨테이너 | Docker Compose (nginx + web + redis) | 7주차 |
| 오케스트레이션 | Kubernetes (minikube), Deployment, Service | 9~10주차 |
| 설정·상태 검사 | ConfigMap, Secret, liveness `/healthz`, readiness `/readyz`, requests/limits | 11주차 |
| CI | GitHub Actions (ruff → unittest → buildx → push), Branch Protection | 12주차 |
| CD (GitOps) | Argo CD (자동 동기화, prune, selfHeal) | 13주차 |
| 모니터링 | metrics-server, `kubectl top` | 13주차 |

## 3. 실행 방법

처음 받는 사람이 그대로 따라 할 수 있도록 적었다. (WSL2 Ubuntu 24.04, Docker, kubectl, minikube, gh 설치 기준)

```bash
# 1. 클러스터 켜기
minikube start --driver=docker

# 2. 저장소 받기
gh repo clone Zi90/devops
cd devops/guestbook

# 3. Secret 만들기 (실제 비밀번호 파일은 Git에 올리지 않는다)
cp k8s/secret.yaml.example k8s/secret.yaml
sed -i "s/CHANGE_ME/$(openssl rand -hex 12)/" k8s/secret.yaml
kubectl apply -f k8s/secret.yaml

# 4. 나머지 배포
kubectl apply -f k8s

# 5. 확인: guestbook Pod 2개, redis Pod 1개가 모두 1/1 Running
kubectl get pods

# 6. 접속 (이 터미널은 닫지 않는다)
minikube service guestbook --url
```

Argo CD로 배포할 때는 4번 대신 아래를 실행한다. 이후로는 Git만 바꾸면 된다.

```bash
kubectl apply -f ../argocd-application.yaml
kubectl get application guestbook -n argocd      # Synced, Healthy
kubectl port-forward svc/argocd-server -n argocd 8443:443   # https://localhost:8443
```

## 4. 배포 절차

1. **코드 PR**: `feature/...` 브랜치에서 수정 → `gh pr create --fill` → `gh pr merge --auto --squash --delete-branch`
2. **CI**: PR에서는 lint, test, build만 한다. main에 머지되면 `ghcr.io/zi90/guestbook:<커밋 해시 7자리>`로 이미지를 게시한다.
3. **태그 PR**: **`git pull`을 먼저 하고** 태그를 딴 뒤 `guestbook/k8s/deployment.yaml`의 `image:`를 바꾸는 PR을 올린다.
   ```bash
   git switch main && git pull --ff-only
   TAG=$(git rev-parse --short HEAD)       # 코드 커밋의 main push CI가 ✓인지 gh run list로 확인
   git switch -c ops/image-$TAG
   sed -i "s|image: ghcr.io/zi90/guestbook:.*|image: ghcr.io/zi90/guestbook:$TAG|" guestbook/k8s/deployment.yaml
   git commit -am "배포: $TAG" && git push -u origin HEAD
   gh pr create --fill && gh pr merge --auto --squash --delete-branch
   ```
4. **Argo CD**: main을 감시하다가 자동으로 동기화한다. 바로 반영하려면
   `kubectl annotate application guestbook -n argocd argocd.argoproj.io/refresh=normal --overwrite`
5. **확인**: `kubectl get pods -w`로 새 Pod가 1/1이 되는지 보고 브라우저를 새로고침한다.

이번 프로젝트에서 실제로 돈 기록 (아래에서 위 순서, [`results/runs.txt`](results/runs.txt))

| PR | 내용 | 결과 |
|---|---|---|
| #15 | 부제를 프로젝트로 변경 (코드, 커밋 `9275c4b`) | CI ✓, 이미지 게시 |
| #16 | 배포: `8bffc38` | **잘못된 태그** (트러블슈팅 1) |
| #17 | 배포: `9275c4b` | 부제 "프로젝트" 반영 |
| #18 | 설정: 테마 색 초록으로 변경 (ConfigMap) | rollout restart 후 반영 (트러블슈팅 2) |

![Actions 기록](images/actions.png)

## 5. 설정

### ConfigMap (`guestbook/k8s/configmap.yaml`): Git에 올림

```yaml
data:
  APP_TITLE: "박건희의 방명록 (202544073)"
  THEME_COLOR: "#16a34a"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
```

Deployment가 `envFrom`으로 통째로 환경 변수에 넣는다. **환경 변수는 Pod가 시작할 때 한 번만 읽기 때문에**, ConfigMap을 바꾼 뒤에는 `kubectl rollout restart deployment guestbook`이 필요하다.

### Secret (`guestbook-secret`): Git에 올리지 않음

- `REDIS_PASSWORD` 한 개. 저장소에는 `secret.yaml.example`(`CHANGE_ME`)만 있고 실제 `secret.yaml`은 `.gitignore`에 들어 있다.
- base64는 암호화가 아니라 인코딩이라 누구나 풀 수 있다. 그래서 값은 출력하지 않고 존재 여부만 확인했다 ([`results/secret.txt`](results/secret.txt)).

```text
guestbook-secret   Opaque   1      20d
.gitignore:6:guestbook/k8s/secret.yaml  guestbook/k8s/secret.yaml
```

### 상태 검사와 자원 제한 ([`results/deployment.txt`](results/deployment.txt))

```text
Image:      ghcr.io/zi90/guestbook:9275c4b
Limits:     cpu 500m, memory 128Mi
Requests:   cpu 100m, memory 64Mi
Liveness:   http-get http://:5000/healthz delay=5s period=10s
Readiness:  http-get http://:5000/readyz delay=3s period=5s
```

`/readyz`는 Redis에 연결되지 않으면 503을 돌려서, 준비 안 된 Pod로는 요청이 가지 않는다.

### 운영 확인

- **셀프 힐**: `kubectl scale deployment guestbook --replicas=5` → Argo CD가 Git에 적힌 2개로 되돌렸다. 이벤트에 `Scaled down replica set guestbook-56b656f475 from 5 to 2`가 남았다 ([`results/deployment.txt`](results/deployment.txt), [`results/selfheal.txt`](results/selfheal.txt)).
- **자원 사용량** ([`results/top.txt`](results/top.txt)): 웹 Pod 1m CPU / 27~35Mi, Redis 5m / 7Mi. limit 128Mi에 비해 여유가 있다.
- **보호 규칙** ([`results/rules.txt`](results/rules.txt)): `pull_request`, `required_status_checks`, `non_fast_forward`, `deletion`

![Argo CD](images/argocd.png)

## 6. 트러블슈팅 기록

### 1. Synced인데 화면이 그대로 (잘못된 이미지 태그)

- **증상**: Actions 전부 ✓, Argo CD `Synced`·`Healthy`인데 부제가 "6주차 실습" 그대로였다.
- **확인**: Git의 태그와 Pod 안의 파일을 비교했다.
  ```text
  == Git의 이미지 태그
  image: ghcr.io/zi90/guestbook:8bffc38
  == 최근 커밋
  9275c4b 부제를 프로젝트로 변경 (#15)
  == 실행 중 Pod 안의 부제
  <p>인하공전 컴퓨터정보공학과 DevOps 6주차 실습</p>
  ```
- **원인**: `TAG=$(git rev-parse --short HEAD)`를 `git pull` **전에** 실행해서, 내 PC의 예전 HEAD(`8bffc38`)가 태그로 들어갔다. ReplicaSet 기록을 보면 같은 실수를 `2ebf1b7` 때도 한 번 했다.
- **조치**: 태그를 `9275c4b`로 직접 지정해 PR #17을 올렸다. `kubectl exec deploy/guestbook -- grep DevOps templates/index.html`로 "프로젝트"를 확인했다.
- **결과·배운 점**: `Synced`는 "Git과 같다"는 뜻이지 "내가 원한 버전"이라는 뜻이 아니다. 사람이 손으로 하는 단계는 또 틀리므로, 다음에는 CI가 태그 PR까지 자동으로 올리게 만들 것이다.

![Synced인데 그대로](images/old-subtitle.png)

### 2. ConfigMap을 바꿨는데 색이 그대로

- **증상**: 테마 색 PR(#18)이 머지되고 Argo CD가 반영했는데 화면은 파란색이었다.
- **확인**: `kubectl get configmap guestbook-config -o jsonpath='{.data.THEME_COLOR}'` → `#16a34a`. 그런데 Pod 이름은 `7d5c8d65d7-lvzh2` 그대로였다.
- **원인**: `envFrom` 환경 변수는 Pod가 시작할 때 한 번만 읽는다. ConfigMap만 바뀌면 Deployment의 Pod 템플릿은 그대로라 Pod가 새로 뜨지 않는다.
- **조치**: `kubectl rollout restart deployment guestbook` → 새 Pod `56b656f475`에서 초록 테마.
- **결과·배운 점**: 설정 변경에는 재시작이 따라와야 한다. Pod가 바뀌어도 글은 Redis에 있어서 그대로 남았다.

| ConfigMap은 이미 초록 | 재시작 전 (같은 Pod) |
|---|---|
| ![configmap](images/configmap-green.png) | ![재시작 전](images/config-not-applied.png) |

### 3. 검사는 통과했는데 머지가 잠김 (BLOCKED)

- **증상**: `build` 검사가 ✓인데 PR 상태가 `BLOCKED`였다.
- **확인**: `gh api repos/Zi90/devops/rules/branches/main`으로 실제 규칙 값을 조회했다 → `"required_status_checks":[{"context":"bulid"}]`
- **원인**: 규칙에 검사 이름을 직접 입력하다 `bulid`로 오타가 났다. 그런 이름의 검사는 실행되지 않으니 영원히 기다린다.
- **조치**: Settings → Rules → Rulesets에서 목록에 뜨는 `build`를 선택해 다시 등록했다. (auto-merge는 `gh repo edit --enable-auto-merge`로 켰다)
- **결과·배운 점**: 규칙은 이름(문자열)으로 연결된다. 화면보다 API로 실제 값을 확인하는 게 빠르다.

### 그 밖에

| 증상 | 원인 | 조치 |
|---|---|---|
| `ErrImagePull`, `401 Unauthorized` | ghcr.io 패키지가 private | 패키지를 Public으로, Actions access를 Write로 |
| Pod `0/1 Running`, 로그에 `/readyz 503` | minikube를 켤 때 guestbook이 Redis보다 먼저 뜸 | `kubectl rollout restart deployment guestbook` |
| main에서 커밋 후 push 거절 (non-fast-forward) | 보호 규칙으로 main 직접 push 금지 | 브랜치로 옮기고 `git reset --hard origin/main` 후 PR |
| `localhost:8080 ... refused` | minikube가 꺼져 있음 | `minikube start --driver=docker` |
| `https://localhost:8443` 접속 불가 | 포트 포워딩 터미널이 꺼짐 | `kubectl port-forward svc/argocd-server -n argocd 8443:443` |

## 한계와 다음에 할 일

- Redis에 영구 저장소(PV)가 없어 minikube를 다시 켜면 글이 사라진다 → PVC 연결
- 컨테이너 시간이 UTC라 글 시간이 9시간 느리게 보인다 → `TZ=Asia/Seoul`
- 태그 PR을 사람이 올린다 → CI가 이미지 게시 후 태그 PR을 자동 생성
