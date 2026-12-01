# 13주차 - GitOps 및 모니터링

## 1. 실습 목표

- Argo CD를 이용한 GitOps 환경 구축
- 자동 동기화 및 SelfHeal 기능 확인
- Git Revert를 이용한 롤백
- Prune을 이용한 리소스 자동 삭제
- GitHub Actions를 이용한 CI/CD 구축
- Prometheus와 Grafana를 이용한 모니터링

## 2. 실습 환경

- macOS (Apple Silicon ARM64)
- Docker Desktop
- Minikube
- Kubernetes
- Argo CD
- GitHub Actions
- GitHub Container Registry (GHCR)
- Helm
- Prometheus / Grafana

## 3. Argo CD 설정

Argo CD Application을 생성하고 GitHub 저장소의
guestbook/k8s 디렉터리와 연결하였다.

- Automated Sync: Enabled
- SelfHeal: Enabled
- Prune: Enabled
- Sync Status: Synced
- Health Status: Healthy

## 4. GitOps 실습 결과

| 실습 | 결과 |
|---|---|
| Scaling | 3 → 4 |
| SelfHeal | 10 → 4 |
| Rollback | 4 → 3 |
| Prune | hello ConfigMap 자동 삭제 |
| CI/CD | 새로운 이미지 자동 배포 |

## 5. CI/CD 파이프라인

GitHub Actions를 이용하여 테스트, Docker 이미지
빌드 및 GHCR 업로드를 자동화하였다.

- Python 단위 테스트 성공
- Docker 멀티 플랫폼 이미지 빌드
- linux/amd64 및 linux/arm64 지원
- Commit SHA를 이미지 태그로 사용

배포 이미지:

`ghcr.io/ela-a11/guestbook:f952c8f`

Deployment YAML의 이미지 태그를 변경하고
Argo CD를 통해 새로운 버전을 배포하였다.

최종 결과:

- Guestbook: 3/3 Running
- Redis: Running
- Argo CD: Synced / Healthy
- 웹 페이지 CI/CD 제목 변경 확인

## 6. 모니터링

Metrics Server를 활성화하고 Helm을 이용하여
Prometheus와 Grafana를 설치하였다.

사용한 명령어:

    kubectl top nodes
    kubectl top pods -n default

최종 측정 결과:

| 항목 | CPU | Memory |
|---|---|---|
| Minikube | 529m (5%) | 3376Mi (42%) |
| Guestbook Pod 1 | 3m | 28Mi |
| Guestbook Pod 2 | 3m | 29Mi |
| Guestbook Pod 3 | 3m | 28Mi |
| Redis | 5m | 12Mi |

Grafana에서 CPU 및 메모리 사용량을 확인하였다.

## 7. 문제 해결

### 7-1. Redis AuthenticationError

Redis 인증 오류로 Guestbook Pod의
Readiness Probe가 실패하였다.

Redis와 Guestbook Deployment를 순서대로
재시작하여 연결을 복구하였다.

### 7-2. GHCR Permission Denied

Docker 이미지 업로드 과정에서
write_package 권한 오류가 발생하였다.

GitHub Package Settings의 Manage Actions access에서
devops 저장소에 Write 권한을 부여하였다.

GitHub Actions를 다시 실행하여 이미지 업로드에 성공하였다.

### 7-3. ImagePullBackOff

이미지가 업로드되기 전에 Kubernetes가
새로운 이미지를 가져오려고 하여 오류가 발생하였다.

이미지 업로드를 확인한 후 실패한 Pod를 삭제하였다.
Kubernetes가 새로운 Pod를 생성하였고 배포에 성공하였다.

### 7-4. TLS Handshake Timeout

부하 테스트 중 Kubernetes API Server에
연결할 수 없는 문제가 발생하였다.

리소스 부족 가능성을 확인하였으나
정확한 원인은 확정하지 못하였다.

minikube start 명령어로 클러스터를 복구하고
load Pod를 삭제하였다.

부하 테스트의 CPU 변화 측정은 완료하지 못했지만
Guestbook, Argo CD 및 모니터링 시스템을 복구하였다.

## 8. 관련 Pull Requests

- [PR #18 - Argo CD Application](https://github.com/Ela-a11/devops/pull/18)
- [PR #19 - Scaling](https://github.com/Ela-a11/devops/pull/19)
- [PR #20 - Rollback](https://github.com/Ela-a11/devops/pull/20)
- [PR #21 - ConfigMap 추가](https://github.com/Ela-a11/devops/pull/21)
- [PR #22 - ConfigMap 삭제](https://github.com/Ela-a11/devops/pull/22)
- [PR #23 - CI/CD Build](https://github.com/Ela-a11/devops/pull/23)
- [PR #24 - Image Deployment](https://github.com/Ela-a11/devops/pull/24)

## 9. 느낀 점

이번 실습을 통해 GitOps의 자동 배포와 상태 관리
방식을 이해할 수 있었다.

실습 과정에서 Redis 인증 오류, 이미지 업로드 권한
오류 및 Kubernetes 연결 문제를 경험하였다.

로그와 상태 확인 명령어를 활용하여 문제의 원인을
분석하고 시스템을 복구하는 방법을 배웠다.

DevOps에서는 자동화뿐만 아니라 모니터링,
권한 관리 및 장애 대응도 중요하다는 것을 느꼈다.
