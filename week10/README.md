# 10주차 쿠버네티스 배포와 서비스

> 원하는 상태를 YAML 파일로 적고 apply. Service로 고정 주소 만들고, 스케일링 → 롤링 업데이트 → 롤백까지 + 이 도구들을 왜 굳이 쓰는지

## 왜 파일로?
명령(kubectl create)은 내 머릿속, 터미널 기록에만 남음
파일(kubectl apply -f)은 Git에 올라감 → 팀원은 pull, 바뀐 건 git diff, 다른 클러스터도 apply 한 번
compose.yaml이 docker run 여러 줄을 파일 하나로 정리한 것과 같은 결

## 3층 구조
```
Deployment  "guestbook 2개 유지, 이미지는 v1"   ← 내가 쓰는 것 (사장)
 └ ReplicaSet "개수 2개로 맞추기"               ← 자동 생성 (매니저)
    └ Pod Pod                                  ← 실제 실행 (직원)
```
`kubectl get all` 하면 이름이 이어져 있음 : guestbook > guestbook-6f7df987d5 > guestbook-6f7df987d5-6xlld

## guestbook/k8s/deployment.yaml
```yaml
apiVersion: apps/v1          # Deployment는 apps/v1
kind: Deployment             # 무엇을 만들까
metadata:
  name: guestbook            # 이름표
spec:                        # 원하는 상태
  replicas: 2
  selector:
    matchLabels:
      app: guestbook         # 이 레이블 붙은 Pod를 관리
  template:                  # Pod 찍어낼 틀 (붕어빵 틀)
    metadata:
      labels:
        app: guestbook       # 찍어낸 Pod에 붙일 레이블 = 위 matchLabels랑 같아야 됨!!
    spec:
      containers:
        - name: web
          image: ghcr.io/hwan028/guestbook:v1
          ports:
            - containerPort: 5000   # Dockerfile의 EXPOSE 같은 것
```
YAML 기억할 4가지 : apiVersion / kind / metadata / spec

```bash
cd ~/devops_github/guestbook
mkdir -p k8s
kubectl apply -f k8s/deployment.yaml --dry-run=server   # 리허설. 실제로는 안 만듦
kubectl apply -f k8s/deployment.yaml
kubectl get deploy,rs,pods
```

### apply는 몇 번 해도 됨 (멱등성)
- 바뀐 게 없으면 `unchanged`, replicas 2 → 3 고치고 다시 하면 `configured`
- create는 "새로 만들어라" (있으면 AlreadyExists 에러) / apply는 "이 상태가 되게 해라" (차이만 반영)

## 레이블과 셀렉터
이름이나 IP 몰라도 레이블로 찾음
```bash
kubectl get pods --show-labels
kubectl get pods -l app=guestbook
kubectl delete pods -l app=guestbook   # 이름 몰라도 레이블로 지우기 → 다시 2개 생김
```
레이블 세 곳이 이어져 있음 : Deployment selector.matchLabels / template.labels / Service selector
- Deployment 쪽이 틀리면 apply 자체가 안 됨
- Service 쪽이 틀리면 에러는 없는데 접속이 안 됨

## Service - 대표 번호
Pod는 죽었다 살아나면 IP가 바뀜 → 고정된 이름, IP가 필요
compose 때는 nginx 컨테이너 직접 붙이고 nginx.conf(resolver, proxy_pass)까지 썼는데, 여기선 selector + ports 몇 줄

### guestbook/k8s/service.yaml
```yaml
apiVersion: v1               # Service는 그냥 v1 (Deployment랑 다름)
kind: Service
metadata:
  name: guestbook            # 클러스터 안 주소가 됨 (http://guestbook)
spec:
  type: NodePort             # 안 쓰면 ClusterIP (내부 전용)
  selector:
    app: guestbook           # 여기는 matchLabels 없이 바로
  ports:
    - port: 80               # 서비스의 문
      targetPort: 5000       # 컨테이너의 문
      nodePort: 30080        # 바깥 문 (30000~32767)
```
포트 세 개 : 브라우저 → nodePort 30080(노드) → port 80(서비스) → targetPort 5000(Pod)

타입
- ClusterIP : 클러스터 안에서만 (기본값). DB 같은 것
- NodePort : 노드 포트로 바깥에 노출. 수업, 개발용
- LoadBalancer : 클라우드 로드밸런서 (실무)

```bash
kubectl apply -f k8s/service.yaml
kubectl get svc                 # 80:30080/TCP
kubectl describe svc guestbook  # Endpoints에 Pod IP 2개. 비어 있으면 레이블 확인
minikube service guestbook      # 브라우저 열림. 주소는 127.0.0.1:랜덤포트 (터미널 닫으면 끊김)
```
- localhost:8080으로는 안 됨. 실행한 명령에 따라 접속 주소가 다름
- 저장소 Memory라 새로고침하면 글이 보였다 안 보였다 함 (Pod마다 메모리가 따로라서)
- 서비스 이름 = DNS. 같은 네임스페이스면 `guestbook`만, 전체는 `guestbook.default.svc.cluster.local`

## 스케일링 + 로드밸런싱
```bash
kubectl scale deployment guestbook --replicas=4
minikube service guestbook     # 새로고침할 때마다 Pod/Host가 바뀜
kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8 9 10; do wget -q -T 3 -O- http://guestbook/healthz; echo; done'
```
- 로드밸런서 설정 안 했는데 Service가 selector로 찾은 Pod들한테 알아서 나눠줌 = 오케스트레이션
- `--rm` 끝나면 Pod 삭제, `--restart=Never` 끝나면 다시 안 띄움, busybox = wget, sh 들어 있는 작은 이미지

scale로 4개 만들고 나서 apply 하면? → 다시 2개. 파일이랑 다르면 apply는 파일 기준으로 맞춤
→ 실습은 scale, 팀 프로젝트는 파일 고치고 커밋 ("왜 4개?"를 Git 기록이 답해줌)

## 롤링 업데이트
점검 시간 없이 새 버전으로
```bash
sed -i '' 's/{{ title }}/{{ title }} v2/' templates/index.html   # 맥은 -i ''
docker build -t ghcr.io/hwan028/guestbook:v2 .
docker push ghcr.io/hwan028/guestbook:v2

kubectl get pods -w        # 다른 터미널에서 관찰
kubectl set image deployment/guestbook web=ghcr.io/hwan028/guestbook:v2
kubectl rollout status deployment/guestbook
kubectl get rs             # 새 ReplicaSet 2개, 옛 ReplicaSet 0개
```
- 틀(template)이 바뀌면 새 ReplicaSet이 생김 → 새 Pod 하나 띄우고, 준비되면 옛 Pod 하나 내리기 반복
- Pod 이름 가운데 해시가 바뀜 (v1 6f7df987d5 → v2 5c79ff4684)
- 요청 받는 Pod가 계속 있어서 서비스가 (거의) 안 멈춤
- `web=`은 YAML의 `- name: web` (컨테이너 이름)

## 롤백
```bash
kubectl rollout history deployment/guestbook
kubectl rollout undo deployment/guestbook               # 바로 전 버전
kubectl rollout undo deployment/guestbook --to-revision=1
kubectl get rs                                           # 옛 ReplicaSet이 다시 2개
```
- 코드 되돌리고 다시 빌드할 필요 없음. 옛 ReplicaSet을 0개로 남겨뒀다가 살린 것 (무제한 보관은 아님)
- 되돌리면 새 번호가 붙음 1(v1) 2(v2) → 3(v1). git revert처럼 기록이 쌓임

CHANGE-CAUSE가 `<none>`이라 뭐가 바뀐 건지 모름 → 메모 남기기
```bash
kubectl annotate deployment/guestbook kubernetes.io/change-cause="v1: 롤백 완료"
```

이미지 바꾸는 방법 2가지
- set image : 빠름. 근데 파일엔 아직 v1이라 나중에 누가 apply 하면 옛 버전으로 돌아감
- deployment.yaml의 image 고치고 apply : 실무는 이쪽 + Git

git revert vs reset
- revert : 기록은 그대로 두고 "취소했다"는 커밋을 새로 남김
- reset --soft / --hard : 기준점을 과거로 옮김 (--hard는 작업 파일까지)

## 왜 굳이 이 도구들을?
- 배포 = 내가 만든 프로그램을 다른 사람도 쓸 수 있게 하는 것 (Docker로 실행하는 게 배포가 아님)
- 도커 없이도 배포는 됨. 근데 서버랑 파이썬 버전 다르고, 패키지 하나 빼먹고, 서버 3대면 3번 설정
- 도커 : 실행 환경을 이미지로 묶어서 어디서든 똑같이 (단 OS, CPU는 고려)
- WSL과 우분투는 다른 것 : WSL은 윈도우에서 리눅스 돌리는 환경, 우분투는 리눅스 배포판 (나는 맥 터미널)
- Git은 이력 관리 도구, GitHub은 그걸 온라인에 올려서 공유하는 서비스
- CLI : 반복 자동화, 화면 없는 원격 서버, 스크립트·AI 에이전트와 연동
- 쿠버네티스 : 복제본 수 유지, 장애 시 재생성. 단 Pod 복제 ≠ 무조건 무중단
- 작은 프로젝트는 쿠버네티스 안 쓰는 게 더 합리적일 수도 있음

## 정리
Deployment, ReplicaSet, Pod는 3층 구조이다. 내가 작성하는 것은 Deployment뿐이고, Deployment가 ReplicaSet을 만들고 ReplicaSet이 Pod 개수를 유지한다. 이 연결은 레이블과 셀렉터로 이루어지는데, Deployment의 matchLabels와 template의 labels, Service의 selector가 같은 레이블을 가리켜야 한다.

원하는 상태를 YAML 파일로 적고 apply하면 몇 번을 실행해도 같은 결과가 나온다(멱등성). 파일과 클러스터가 다르면 apply는 파일 쪽으로 맞추기 때문에, 파일을 Git으로 관리하면 변경 이유와 이력이 남는다.

Pod는 교체될 때마다 IP가 바뀌므로 Service가 고정된 이름과 주소를 제공하고, 셀렉터로 찾은 Pod들에게 요청을 나눠 준다. 서비스 이름은 클러스터 안에서 DNS 주소로 쓰인다.

이미지를 바꾸면 새 ReplicaSet이 생기고 새 Pod를 하나씩 준비시키며 옛 Pod를 줄이는 롤링 업데이트가 일어나서, 서비스를 거의 멈추지 않고 버전을 바꿀 수 있다. 문제가 생기면 옛 ReplicaSet을 다시 늘리는 rollout undo로 다시 빌드하지 않고 되돌릴 수 있다.

도구는 외우는 것보다 각각 어떤 문제를 해결하는지가 중요하다. Git은 코드 기록과 공유, 도커는 실행 환경 재현, 컴포즈는 한 서버에서 여러 서비스 관리, 쿠버네티스는 여러 복제본과 장애 복구 관리를 맡는다. 문제와 규모에 따라 쓰지 않는 게 나은 경우도 있다.

## 주의!
- selector.matchLabels랑 template.labels 다르면 apply 안 됨. Service selector 틀리면 Endpoints가 비어서 접속만 안 됨
- set image로만 바꾸면 파일엔 옛 버전이 남아 있음
