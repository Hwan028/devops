# 13주차 깃옵스

> Argo CD가 Git을 지켜보다가 클러스터를 알아서 맞춤 ("Git이 곧 진실"). 배포 전략(Recreate, Rolling, Blue/Green, Canary)과 모니터링(Prometheus, Grafana)까지

## 아직 손으로 하는 부분
```
코드 push → GitHub Actions 빌드 → ghcr.io → [ ??? ] → 쿠버네티스
                                            kubectl set image (손으로)
```
여기를 자동화 + 배포하고 끝이 아니라 운영(모니터링)이 남음

단어
- GitOps : Git + Operations. Git으로 운영
- Sync : 둘을 같게 맞추기
- Drift : 실제 상태가 선언에서 조금씩 벗어나는 것 (배가 표류하듯)
- Prune : Git에서 지운 리소스는 클러스터에서도 제거 (가지치기)
- Self-heal : Git 기준으로 되돌리기

## Push 방식 vs Pull 방식
Push : GitHub Actions가 클러스터에 직접 kubectl apply
- CI에 클러스터 접속 권한을 줘야 함. 클러스터가 내부망이면 밖에서 접근도 어려움
- 배포 기록을 따로 남기게 설계해야 함

Pull (GitOps) : 클러스터 안의 Argo CD가 Git을 지켜보다가 바뀌면 적용
```
[Git 저장소] ◀── 감시 ── [Argo CD] ── 적용 ──▶ [클러스터]
 원하는 상태           (클러스터 안)          현재 상태
```
- 바깥에 클러스터 권한 안 줘도 됨. 안에서 밖(GitHub)으로 나가니까 방화벽 뒤도 OK
- Git 히스토리 = 배포 기록, 되돌리기 = git revert
- 누가 손으로 고치면 감지하고 되돌림 (selfHeal)
- 내 노트북 minikube는 깃허브 runner에서 직접 접근하기 힘들어서 Pull 방식이 맞음

선언형의 완성 : Deployment가 Pod 개수를 맞추듯, Argo CD는 클러스터를 Git에 맞춤
Git = desired state / 클러스터 = actual state / Argo CD = 계속 비교하고 맞추는 감시자

## Argo CD 설치
```bash
minikube start --driver=docker
kubectl apply -f guestbook/k8s

kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w          # 전부 Running까지 1~3분

kubectl port-forward svc/argocd-server -n argocd 8443:443   # Pending이면 기다렸다 다시
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d ; echo
```
- https://localhost:8443 → "안전하지 않음"은 Argo CD가 직접 만든 인증서라서 → 고급 > 이동
- Username admin, Password는 위에서 꺼낸 값 (Secret이라 base64 -d)
- `-n argocd` 빼먹으면 default에 설치돼서 엉망 됨
- `--server-side` 큰 설정을 서버 쪽에서 적용, `--force-conflicts` 충돌하면 새 설정 우선

## Application 등록 - argocd-application.yaml (저장소 루트)
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application              # "이 Git을 이 클러스터에 맞춰라"
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Hwan028/devops.git   # public이어야 설정 없이 됨
    targetRevision: master     # 내 레포 기본 브랜치
    path: guestbook/k8s        # 이 폴더 YAML들을 적용
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:                 # 없으면 Sync 버튼 눌러야 함
      prune: true              # Git에서 지우면 삭제
      selfHeal: true           # 손으로 바꾸면 원복
```
```bash
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd      # SYNC STATUS / HEALTH STATUS
```
- guestbook/k8s 안에 두면 Argo CD가 자기 설정까지 관리하게 됨 → 루트에
- 등록 설정도 브랜치 → PR → 머지로 Git에 기록 (화면이 초록인지 보고 나서)

화면 읽기
- Health : Healthy(정상) / Progressing(바뀌는 중) / Degraded(문제, ImagePullBackOff 등) / Missing
- Sync : Synced(클러스터 = Git) / OutOfSync(다름)
- Synced + Degraded 가능 = Git대로 정확히 배포했는데 Git 내용이 틀림 (없는 태그 등) → 3단 루틴

Git 변경은 2~3분마다 확인함. 급하면 Refresh나 Sync 버튼. 클러스터를 손으로 바꾼 건 수 초 안에 감지

## 실습 - Git만 바꾸기
```bash
git switch master && git pull --ff-only && git switch -c ops/scale-four
# guestbook/k8s/deployment.yaml replicas 2 → 4
git add guestbook/k8s/deployment.yaml && git commit -m "replicas 4"
git push -u origin ops/scale-four
gh pr create --fill && gh pr merge --squash --delete-branch
git switch master && git pull --ff-only
SCALE_COMMIT=$(git rev-parse HEAD)     # 되돌릴 때 쓰려고 저장
kubectl get pods                        # 4개
```
kubectl은 안 쳤음. 머지만 함

## 손으로 바꾸면? (drift)
```bash
kubectl scale deployment guestbook --replicas=10
kubectl get pods -w        # 잠깐 10개 → 다시 4개
```
Git에 4개라고 적혀 있으니까. **Git에 없는 변경은 인정 안 됨** = GitOps
바꾸고 싶으면 PR 올리기 → 기록, 리뷰, 롤백까지 다 됨
drift가 생기는 이유 : 급해서 kubectl edit, 실험하고 원복 까먹음, 누가 몰래 고침 → 장애의 흔한 원인

## 롤백 = git revert
```bash
git switch -c ops/revert-scale
git revert "$SCALE_COMMIT" --no-edit
git push -u origin ops/revert-scale
gh pr create --fill && gh pr merge --squash --delete-branch
```
Argo CD가 알아서 replicas 2로

rollout undo vs git revert
- rollout undo : 클러스터에서 직접. 기록은 revision 번호뿐, 리뷰 없음. selfHeal 켜져 있으면 Git 버전으로 다시 돌아감
- git revert : Git에서. 누가 언제 왜가 커밋으로 남고 PR 리뷰 가능

## prune
```bash
# guestbook/k8s/hello.yaml (ConfigMap, MESSAGE: "GitOps") 추가 → PR → 머지
kubectl get cm hello       # 3분쯤 뒤 생김
# git rm guestbook/k8s/hello.yaml → PR → 머지
kubectl get cm hello       # NotFound
```
prune: true라서 클러스터에서도 지워짐. 지울 때도 kubectl delete 말고 Git에서 삭제

## 새 이미지 배포 흐름
1. 코드 수정 → PR → 머지 → CI가 ghcr.io/hwan028/guestbook:<커밋해시> 게시
2. `git rev-parse --short HEAD`로 태그 확인
3. deployment.yaml의 image: 를 그 태그로 수정
4. PR → 머지 (= 배포 기록)
5. Argo CD가 감지 → 롤링 업데이트

이미지만 푸시한다고 Git의 image:가 바뀌지는 않음 → Argo CD 입장에선 달라진 게 없음
2~4번은 CI가 PR까지 만들게 자동화 가능 (사람은 머지 = 배포 승인만). Argo CD Image Updater도 있음

```bash
kubectl delete -f argocd-application.yaml   # 끝낼 때 등록 해제
```

## 배포 전략
새 버전에 버그가 있으면 한꺼번에 내보낼 때 모두가 같은 버그를 겪음
- Recreate : 옛 Pod 다 내리고 새 Pod. 가게 문 닫고 인테리어 → 그 사이 중단. DB 구조가 바뀌어서 두 버전이 같이 돌면 안 될 때
- RollingUpdate (기본값) : 하나씩 교대 → 잠깐 두 버전 섞임. 평소의 작은 배포
- Blue/Green : 옆에 새 매장(v2)을 다 차려두고 간판만 바꿈 → 자원 두 배. 문제 생기면 바로 통째로 되돌림
  ```bash
  kubectl patch svc guestbook -p '{"spec":{"selector":{"app":"guestbook","version":"green"}}}'
  ```
  Service selector 한 줄로 전환, 되돌릴 땐 blue로
- Canary : 손님 일부(예 25%)만 v2 → 괜찮으면 늘리기. 괜찮은지는 에러율, 응답 시간 모니터링으로 (광부가 데려간 카나리아)
- A/B 테스트 : 배포 전략이 아니라 배포 위에서 하는 실험. Canary는 "새 버전 안전한가?", A/B는 "어느 쪽이 더 좋은가?" (버튼 색, 클릭률 등)

## 모니터링
배포 성공하면 끝? → 이제 시작. 새벽 4시에 느려지면 언제부터, 어디가, CPU인지 메모리인지 아무것도 모름
"측정할 수 없으면 개선할 수 없다"

- 메트릭 : 시간에 따른 숫자 (CPU 80%, 초당 요청 1200) → Prometheus
- 로그 : 텍스트 기록 ("ERROR: DB 연결 실패") → Loki, ELK
- 트레이스 : 요청 하나의 여정 ("이 요청이 3초 걸린 이유") → Jaeger

골든 시그널 : 지연(latency) / 트래픽(traffic) / 에러(errors) / 포화(saturation)

Prometheus가 주기적으로 찾아가서 숫자를 가져옴(Pull, probe랑 같은 원리) → Grafana가 대시보드로 → Alertmanager가 기준 넘으면 알림
앱이 `/metrics`에 `이름{라벨} 값` 형식으로 숫자를 내놓으면 가져감 (우리 방명록엔 아직 없음. prometheus_client 붙이면 생김)

```bash
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods          # 1m = 0.001코어, 28Mi ≈ 30MB → limits랑 비교
```

Grafana (helm = 쿠버네티스용 패키지 관리자, 맥은 brew install helm)
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl get pods -n monitoring -w
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
```
http://localhost:3000 → Dashboards > Kubernetes / Compute Resources / Pod, namespace default, Last 15 minutes

부하 걸기
```bash
kubectl run load --image=busybox --restart=Never -- \
  sh -c "while true; do wget -q -O /dev/null http://guestbook/; done"
kubectl top pods
kubectl delete pod load      # --rm이 없어서 꼭 지워야 계속 안 돎
```

로그
```bash
kubectl logs -l app=guestbook --tail=20
kubectl logs -l app=guestbook -f --prefix     # 어느 Pod 로그인지 표시
kubectl logs deploy/guestbook --since=5m
```
Pod 지워지면 로그도 같이 사라짐 → 모아두는 도구(Loki, ELK)

알림은 사람이 뭔가 해야 할 때만. 순간 튀는 값마다 울리면 아무도 안 봄
예) 메모리가 limit 90%를 5분 넘게 / /readyz 실패 4분 넘게 / 10분에 재시작 5번 이상

## 전체 그림
```
코드 수정 → git push → PR → CI (검사, 테스트, 빌드) → ghcr.io 이미지
              ▲ Branch Protection                          │
              │                                            │
              │      image 태그 바꾸는 PR                  ▼
모니터링 ◀── 운영 (자가 치유, 롤링 업데이트) ◀── Argo CD가 Git에 Sync
```
사람은 코드 작성, 리뷰, 머지, 그래프 보고 판단. 나머지는 시스템이

## 정리
GitOps는 클러스터에 있어야 할 상태를 Git에 기록하고, 클러스터가 언제나 Git과 같도록 유지하는 방식이다. Git이 유일한 기준(single source of truth)이 된다.

바깥의 CI가 클러스터에 직접 배포하는 Push 방식은 CI에 클러스터 권한을 줘야 하고 배포 기록도 따로 관리해야 한다. 반면 클러스터 안의 Argo CD가 Git을 지켜보다가 가져와서 적용하는 Pull 방식은 바깥에 권한을 줄 필요가 없고, Git 히스토리가 곧 배포 기록이 된다.

Argo CD는 Git의 원하는 상태와 클러스터의 현재 상태를 계속 비교한다. 누군가 손으로 바꿔 drift가 생기면 selfHeal이 Git 상태로 되돌리고, Git에서 지운 리소스는 prune이 클러스터에서도 지운다. 그래서 바꾸고 싶은 것은 클러스터가 아니라 Git에 PR로 반영하고, 되돌릴 때도 rollout undo가 아니라 git revert를 쓴다. 이미지를 레지스트리에 올리는 것만으로는 Git이 바뀌지 않으므로, deployment.yaml의 이미지 태그를 바꾸는 커밋이 있어야 배포가 일어난다.

새 버전을 내보내는 방법에는 정답이 없고 상황에 맞게 고른다. 전부 내렸다 올리는 Recreate, 하나씩 바꾸는 Rolling, 새 환경을 다 띄워 두고 한 번에 전환하는 Blue/Green, 일부 사용자에게 먼저 보내 보는 Canary가 있고, A/B 테스트는 배포 방식이 아니라 어느 쪽이 더 나은지 보는 실험이다.

배포가 끝나도 운영이 남는다. 메트릭은 무엇이 이상한지, 로그는 왜 이상한지, 트레이스는 요청이 어디서 오래 걸렸는지를 알려 준다. Prometheus가 숫자를 모으고 Grafana가 보여 주며, 사람이 꼭 움직여야 할 때만 알림이 오게 기준을 정한다.

## 주의!
- argocd-application.yaml은 저장소 루트에 (guestbook/k8s 안 X). targetRevision은 master
- 부하 테스트 load Pod는 꼭 kubectl delete pod load
