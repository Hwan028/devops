# 9주차 쿠버네티스

> minikube로 노트북 안에 클러스터 만들고, Pod → Deployment(자가 치유) → 내 방명록 이미지까지 쿠버네티스에서 띄우기

## 왜 쿠버네티스?
compose는 컴퓨터 1대 안에서만 됨. 서버 여러 대에 나눠 띄우기, 서버 고장 나면 옮기기, 무중단 업데이트 → 다 직접 만들어야 함

- docker run : 컨테이너 하나씩
- docker compose : 여러 개, 컴퓨터 1대 안에서
- kubernetes : 수백 개, 컴퓨터 수십 대에 걸쳐, 자동으로

k8s = K와 s 사이 글자가 8개. 그리스어로 조타수(배 조종하는 사람)

## 설치 (맥)
```bash
brew install kubectl        # 리모컨
brew install minikube       # 노트북 안의 작은 클러스터 (TV)
kubectl version --client

minikube start --driver=docker   # Docker Desktop 먼저 켜야 됨
minikube status
kubectl get nodes                # STATUS Ready 나오면 성공 (NotReady면 1~2분 뒤 다시)
```
- kubectl만 있으면 리모컨만 있고 TV가 없는 것 → connection refused
- `--driver=docker` : 도커 컨테이너 하나를 서버 1대처럼 씀. `docker ps` 하면 minikube 컨테이너가 보임 = 이게 노드
- 컨테이너 안에 클러스터, 그 안에 또 컨테이너

## 명령형 vs 선언형
- 명령형 : "nginx 띄워" 3번. 죽으면 내가 다시 run
- 선언형 : `replicas: 3` "항상 3개 있어야 해" → 쿠버네티스가 알아서 유지
- 에어컨 26도 맞춰줘 / 내비에 목적지만 / 택시에 "인하공전 가주세요" (우회전, 좌회전 일일이 안 함)

조정 루프 (reconciliation)
```
관찰 : 지금 Pod 몇 개? 2개
비교 : 원하는 건 3개 → 1개 부족
조치 : 1개 더 만들기 → 다시 관찰
```
restart: always도 다시 켜주긴 하는데, 쿠버네티스는 원하는 개수를 계속 세면서 맞춤

## 구조
```
Control Plane (두뇌)
 ├─ API Server : kubectl이 말 거는 창구
 ├─ Scheduler  : 이 Pod를 어느 노드에 둘까?
 ├─ Controller : 원하는 상태랑 다르면 고치기
 └─ etcd       : 모든 상태 저장하는 DB (장부)
Node (실제 서버)
 ├─ kubelet    : 노드 관리자 (지점장)
 └─ Pod        : 컨테이너 감싼 최소 단위 (직원)
```
`kubectl run` 한 줄이 Pod가 되는 순서
kubectl → API Server → etcd에 기록 → Scheduler가 노드 정함 → kubelet이 이미지 받고 실행 → Running 보고
→ kubectl은 직접 컨테이너를 안 띄움. 원하는 걸 등록만 함

- Pod 안 컨테이너끼리는 IP, 포트 공유. 보통 Pod 1개 = 컨테이너 1개
- 네임스페이스 = 클러스터 안 칸막이. default가 우리 구역, kube-system이 쿠버네티스 구역

## 실습 1 - Pod
```bash
kubectl config current-context    # 지금 어느 클러스터 보고 있는지 (minikube)
kubectl get pods -A                # 쿠버네티스 자기 자신도 Pod로 돌아감

kubectl run mynginx --image=nginx
kubectl get pods -w                # Pending → ContainerCreating → Running (Ctrl+C로 종료)
kubectl describe pod mynginx       # 문제 생기면 여기. 맨 아래 Events부터 읽기
kubectl logs mynginx
kubectl exec -it mynginx -- bash   # -- 뒤는 컨테이너 안에서 실행할 명령
kubectl port-forward mynginx 8080:80   # 이거 해야 localhost:8080 접속됨 (터미널 점유)
```
문장 구조 : `kubectl [동사] [종류] [이름] [옵션]`
- 동사 : get / describe / logs / exec / run, create / delete
- 종류 줄임말 : pods → po, deployments → deploy, namespaces → ns
- 옵션 : -o wide, -w(실시간), -A(모든 구역), -n(구역 지정), -l(레이블)

get pods 읽기 : READY(준비된 수/전체), STATUS, RESTARTS(자꾸 오르면 이상 신호), AGE

docker랑 거의 같음
```
docker ps               ↔  kubectl get pods
docker inspect web      ↔  kubectl describe pod web   (Events가 핵심)
docker logs -f web      ↔  kubectl logs -f web
docker exec -it web sh  ↔  kubectl exec -it web -- sh  (-- 주의)
docker run -p 8080:80   ↔  kubectl port-forward web 8080:80  (확인용, 완전히 같진 않음)
docker rm -f web        ↔  kubectl delete pod web
```
도커는 내 노트북에, kubectl은 클러스터에 말을 거는 것

## 실습 2 - 자가 치유
```bash
kubectl delete pod mynginx
kubectl get pods            # No resources found → 안 살아남
```
run은 "Pod 하나만 만들어" 명령이라 지켜보는 주체가 없음

```bash
kubectl create deployment mynginx --image=nginx --replicas=3
kubectl get pods
kubectl delete pod <Pod이름>   # 다른 터미널에서 kubectl get pods -w 로 관찰
kubectl delete pods --all       # 다 지워도 다시 3개
kubectl get deploy,rs,pods
```
- 살리라는 명령은 안 했음. "3개 있어야 해"라고 선언만 함
- 새 Pod 이름 끝이 다름 : `mynginx-668c4f948b-cltbz` = Deployment이름 - ReplicaSet 해시 - 랜덤
- 되살린 게 아니라 **새로 만든 것** → Pod 안에 저장한 데이터는 사라짐
- Deployment(개수, 업데이트 방식) → ReplicaSet(개수 유지) → Pod

```bash
kubectl scale deployment mynginx --replicas=5
kubectl scale deployment mynginx --replicas=2
```
--scale web=3이랑 비슷한데 이건 이 숫자를 계속 유지함
근데 명령으로만 바꾸면 나중에 왜 2개인지 아무도 모름 → 파일로 관리해야 함

## 실습 3 - 내 이미지 띄우기
```bash
kubectl delete deployment mynginx
kubectl create deployment guestbook --image=ghcr.io/hwan028/guestbook:v1
kubectl get pods -w
kubectl logs -l app=guestbook           # app=guestbook 레이블은 create deployment가 자동으로 붙임
kubectl port-forward deployment/guestbook 8080:5000   # 앱이 5000에서 기다림
```
- 화면 : InhaTC DevOps 방명록 (Dockerfile ENV), 저장소 Memory
- Pod 지우면 새 Pod는 생기는데 port-forward는 끊기고 글도 사라짐
  → Deployment는 Pod 개수만 지켜줌. 고정 주소는 Service가 해야 됨
- ImagePullBackOff = 이미지 못 받아서 재시도 중 → 이름, 태그 오타, 패키지 private 확인

```bash
kubectl delete deployment guestbook
minikube stop      # 중지 (다음에 start). delete는 클러스터 통째로 삭제
```

## 정리
컴포즈는 컴퓨터 한 대 안에서 여러 컨테이너를 관리하는 도구라서, 서버가 여러 대이거나 서버 자체가 고장 나는 상황은 직접 해결해야 한다. 쿠버네티스는 여러 서버의 컨테이너를 자동으로 배치하고 관리하는 오케스트레이션 도구이다.

핵심은 선언형이다. 무엇을 하라고 명령하는 대신 "Pod 3개가 있어야 한다"는 원하는 상태를 적어 두면, 컨트롤러가 현재 상태를 계속 관찰하고 비교해서 차이를 없애는 방향으로 조치한다. 이걸 조정 루프라고 한다.

클러스터는 두뇌 역할의 Control Plane(API Server, Scheduler, Controller, etcd)과 실제로 컨테이너가 도는 노드로 나뉜다. kubectl은 API Server에 원하는 것을 등록할 뿐이고, 실제 실행은 노드의 kubelet이 한다. 쿠버네티스가 다루는 가장 작은 단위는 컨테이너를 감싼 Pod이다.

`kubectl run`으로 만든 Pod는 지우면 그대로 사라지지만, Deployment로 만들면 ReplicaSet이 개수를 유지하기 때문에 지워도 새 Pod가 생긴다. 다만 되살리는 게 아니라 새로 만드는 것이라 Pod 안의 데이터는 남지 않고, 접속 경로도 Pod가 바뀌면 끊긴다. 고정된 접속 경로는 Service가 맡는다.

## 주의!
- 명령 전에 `kubectl config current-context`로 어느 클러스터인지 확인하기
- 막히면 get pods → describe(맨 아래 Events) → logs 순서
