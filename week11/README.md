# 11주차 쿠버네티스 설정과 상태 점검

> 이미지는 그대로 두고 설정은 바깥(ConfigMap, Secret)에. Redis 붙여서 글 안 사라지게 하고, probe로 "살아있니? 준비됐니?" 검사 + 트러블슈팅 3단 루틴

## 왜 설정을 분리?
DB 비밀번호를 YAML에 적고 깃헙에 올리면 → 봇이 24시간 깃헙 뒤지고 있음. 클라우드 키 올렸다가 요금 폭탄 나는 사고가 실제로 있음

같은 앱인데 개발 / 테스트 / 운영 환경마다 DB, 제목, 로그 수준이 다름 → 이미지를 3개 만들 건가? X
Build once, run anywhere. 이미지는 하나, 설정만 바꾸기 (12-factor app 3번 Config : 설정은 환경 변수에)

설정 넣는 방법이 점점 바깥으로 나옴
```
코드 기본값 (app.py)      → 코드 작성할 때
Dockerfile ENV            → 이미지 빌드할 때
docker run -e             → 컨테이너 실행할 때
compose environment, .env → compose up 할 때
ConfigMap / Secret        → Pod 시작할 때
```

무상태(stateless) : Pod는 언제든 죽고 다시 태어나니까 Pod 안에 아무것도 안 둠
설정은 ConfigMap/Secret, 데이터는 DB(Redis), 로그는 표준 출력 → 여러 Pod로 늘려도 똑같이 동작
→ "메모리 모드라서 글이 보였다 안 보였다" 하던 게 해결됨

## ConfigMap, Secret
```bash
cd ~/devops_github/guestbook
```
k8s/configmap.yaml
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: guestbook-config
data:                          # spec 아니고 data!
  APP_TITLE: "방명록 (k8s)"
  THEME_COLOR: "#16a34a"       # 따옴표 없으면 # 뒤가 주석이 돼서 값이 사라짐
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"           # 따옴표 없으면 숫자로 읽혀서 에러 (값은 전부 문자열)
```
k8s/secret.yaml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: guestbook-secret
type: Opaque                   # 내용을 해석 안 하는 일반 비밀
stringData:
  REDIS_PASSWORD: "devops1234" # 수업용 더미 비밀번호
```
```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl get cm,secret
```

### Secret 까보기
```bash
kubectl get secret guestbook-secret -o yaml      # REDIS_PASSWORD: ZGV2b3BzMTIzNA==
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
# devops1234 그대로 나옴
```
Secret은 암호화가 아니라 **base64 인코딩**. 누구나 되돌릴 수 있음
```bash
echo -n devops1234 | base64      # ZGV2b3BzMTIzNA==
echo ZGV2b3BzMTIzNA== | base64 -d
echo devops1234 | base64         # ZGV2b3BzMTIzNAo= ← -n 빠지면 줄바꿈까지 들어가서 달라짐
```
- 인코딩 : 표기만 바꿈, 누구나 해석 (base64)
- 암호화 : 열쇠로 잠금, 열쇠 있어야 해석 (HTTPS)
- 해시 : 지문, 되돌리기 불가 비교만 (Git 커밋 ID, 비밀번호 저장)

그래도 Secret 쓰는 이유 : get 화면에 바로 안 뜸, 설정이랑 비밀을 나눠서 관리
진짜 보안은 접근 권한 관리, 저장 시 암호화, 외부 비밀 관리 도구까지 같이 씀. "안전하지 않다"는 걸 알고 쓰기

## Redis 붙이기 - k8s/redis.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          args: ["redis-server", "--requirepass", "$(REDIS_PASSWORD)"]   # k8s는 $( )
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:          # Secret에서 하나만 골라서
                  name: guestbook-secret
                  key: REDIS_PASSWORD
          ports:
            - containerPort: 6379
---                                    # 파일 하나에 오브젝트 여러 개 넣을 때 구분자
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  type: ClusterIP                      # 밖에 안 열고 클러스터 안에서만
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
```
```bash
kubectl apply -f k8s/redis.yaml
kubectl get pods,svc
```

## deployment.yaml에 주입
containers 아래에 추가
```yaml
          envFrom:                 # 통째로 전부 환경 변수로
            - configMapRef:
                name: guestbook-config
            - secretRef:
                name: guestbook-secret
          resources:
            requests:              # 이만큼 필요해요 (스케줄러가 노드 고를 때 봄)
              memory: "64Mi"
              cpu: "100m"
            limits:                # 이 이상은 못 씀
              memory: "128Mi"
              cpu: "500m"
```
- envFrom : data 전부, 키 이름 그대로 / env.valueFrom : 하나만 골라서, 이름 새로 정할 수 있음
- 메모리 limits 넘으면 OOM kill(죽음), CPU limits 넘으면 throttling(느려짐)
- 100m = 0.1코어 (1000m = 1코어), 64Mi = 메비바이트 (2진법, 1Mi = 1024×1024)
- 제한 없으면 앱 하나가 노드 메모리 다 먹고 다른 앱까지 죽일 수 있음 (cgroup)

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/guestbook
kubectl logs -l app=guestbook | grep Redis           # [INFO] Redis 연결 성공: redis:6379
kubectl exec deploy/guestbook -- printenv APP_TITLE THEME_COLOR REDIS_HOST
kubectl scale deployment guestbook --replicas=4      # 늘려도 글 안 사라짐 (전부 같은 Redis)
```

## 설정만 바꾸기
```bash
kubectl edit configmap guestbook-config      # APP_TITLE, THEME_COLOR 수정 (i 수정, esc → :wq)
kubectl rollout restart deployment guestbook
kubectl rollout status deployment guestbook
```
- 이미지 다시 빌드 X, 코드 수정 X, 글도 그대로인데 제목이랑 색만 바뀜
- restart 해야 되는 이유 : 환경 변수는 프로세스가 시작할 때 정해짐. 이미 떠 있는 Pod는 모름 (터미널에서 export 바꿔도 실행 중인 프로그램은 옛 값 쓰는 것처럼)
- edit은 Git이나 로컬 YAML에 반영 안 됨 → 팀 프로젝트는 파일 수정 + apply + Git

## 헬스체크 - probe
프로세스는 살아 있는데 응답을 못 하는 경우가 많음 (무한 루프, DB 끊김, 메모리 누수)
쿠버네티스는 살아 있으니 정상이라고 생각함 → 주기적으로 "괜찮니?" 물어보기
우리 앱엔 이미 /healthz(항상 200), /readyz(Redis 안 되면 503)가 있음

- livenessProbe "살아있니?" → 실패하면 컨테이너 재시작 (심장 안 뛰면 응급실)
- readinessProbe "손님 받을 준비 됐니?" → 실패하면 서비스에서 트래픽만 끊음, 재시작 X (재료 없는 식당은 없애지 말고 손님만 안 받으면 됨)

```yaml
          livenessProbe:
            httpGet:
              path: /healthz
              port: 5000
            initialDelaySeconds: 5   # 켜지고 5초는 검사 안 함
            periodSeconds: 10        # 10초마다
            failureThreshold: 3      # 3번 연속 실패하면 실패
          readinessProbe:
            httpGet:
              path: /readyz
              port: 5000
            initialDelaySeconds: 3
            periodSeconds: 5
```
응답 코드 200~399면 성공. 간격을 너무 짧게 잡으면 잠깐 바쁜 앱도 죽여버림

compose healthcheck는 unhealthy 표시하고 depends_on 기다리는 정도였는데, 쿠버네티스는 결과 보고 재시작하거나 트래픽을 끊음

### readiness 실패 실험
```bash
kubectl get pods -w                           # 관찰
kubectl scale deployment redis --replicas=0   # Redis 죽이기
# guestbook Pod : STATUS Running인데 READY 0/1
kubectl scale deployment redis --replicas=1   # 되살리면 자동으로 1/1
```
앱은 살아 있는데 준비가 안 된 상태 → 서비스가 이 Pod를 명단에서 빼버림

### liveness 실패 실험
```bash
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":
[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},
"periodSeconds":5,"failureThreshold":2}}]}}}}'
kubectl get pods -w                 # RESTARTS 계속 올라감
kubectl describe pod <이름>         # Liveness probe failed: ... statuscode: 404
kubectl apply -f k8s/deployment.yaml   # 원복
```
probe 경로 잘못 쓰면 멀쩡한 앱도 계속 재시작함 → CrashLoopBackOff까지 갈 수 있음

probe 넣고 롤링 업데이트 하면 새 Pod가 Running 0/1 → /readyz 통과해야 1/1 → 그다음에 옛 Pod 내림
준비 안 된 Pod로 요청이 안 가서 무중단이 더 안정적

## 트러블슈팅 3단 루틴
```bash
kubectl get pods                    # 1. 상태 (STATUS, READY, RESTARTS)
kubectl describe pod <이름>         # 2. 맨 아래 Events (대부분 답이 여기)
kubectl logs <이름>                 # 3. 앱 자체 에러
kubectl logs <이름> --previous      # CrashLoop일 때 죽기 전 로그
kubectl get events --sort-by=.lastTimestamp
kubectl exec -it <이름> -- getent hosts redis   # DNS 되나?
```
- Pending → 자원 부족 / ImagePullBackOff → 이미지 오타, private / CrashLoopBackOff → logs --previous
- CreateContainerConfigError → ConfigMap, Secret 이름 오타 / Running 0/1 → readiness 실패 / RESTARTS 증가 → liveness, OOM
- 시작도 못 한 거면 logs까지 갈 필요 없음. Events는 "계속 죽는다"까지만 알려주고, 왜 죽는지는 logs에 있음

AI한테 물어보는 건 괜찮은데, 뭘 붙여 넣을지는 알아야 함. Secret 값, 토큰은 지우고, printenv 결과를 통째로 붙이지 않기. 답이 맞는지는 다시 get pods로 확인

## Git에 올릴 때
secret.yaml은 올리면 안 됨
```bash
git ls-files guestbook/k8s/secret.yaml          # 추적 중이면 git rm --cached
cp guestbook/k8s/secret.yaml guestbook/k8s/secret.yaml.example   # 비밀번호 CHANGE_ME로
echo "guestbook/k8s/secret.yaml" >> .gitignore
```

## 정리
같은 이미지를 개발, 테스트, 운영 환경에서 그대로 쓰려면 설정을 이미지 밖으로 빼야 한다. 쿠버네티스에서는 일반 설정은 ConfigMap, 비밀번호 같은 민감한 값은 Secret에 담아 Pod를 시작할 때 환경 변수로 넣는다. envFrom은 전부를 한 번에, env.valueFrom은 필요한 값 하나만 넣는다.

Secret은 이름과 달리 암호화가 아니라 base64 인코딩이라 누구나 디코딩할 수 있다. 화면에 바로 노출되지 않게 하고 설정과 비밀을 나눠 관리하는 의미일 뿐이므로, 실제 비밀번호는 Git에 올리지 않고 접근 권한이나 별도 도구로 보호해야 한다.

Pod 안에는 설정도 데이터도 두지 않는 무상태로 만들고 데이터는 Redis 같은 공유 저장소에 저장하면, Pod를 여러 개로 늘려도 같은 결과를 준다. 환경 변수는 프로세스가 시작할 때 정해지기 때문에 ConfigMap을 바꾼 뒤에는 rollout restart로 Pod를 새로 띄워야 반영된다. requests와 limits로 컨테이너가 쓸 자원을 정해 두면 한 앱이 노드 자원을 독차지하는 것을 막을 수 있다.

프로세스가 살아 있다고 서비스가 정상인 것은 아니다. livenessProbe가 실패하면 컨테이너를 재시작하고, readinessProbe가 실패하면 재시작 없이 그 Pod로 가는 트래픽만 끊는다. 그래서 Running인데 READY가 0/1이면 readiness 실패를 의심한다.

문제가 생기면 get으로 상태를 보고, describe의 Events로 쿠버네티스가 겪은 일을 보고, logs로 앱의 에러를 보는 순서로 원인을 좁혀 간다.

## 주의!
- ConfigMap 값에 숫자나 # 들어가면 따옴표로 감싸기
- secret.yaml은 .gitignore. 올리는 건 secret.yaml.example만
