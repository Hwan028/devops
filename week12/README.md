# 12주차 깃허브 액션

> 푸시하면 깃허브가 알아서 검사(린트) → 테스트 → 빌드 → ghcr.io 푸시. 일부러 빨간X 만들고 초록✓로 고치기 + 브랜치 보호로 깨진 코드 main에 못 들어오게

## 왜?
지금까지 배포 : 코드 수정 → docker build → docker push → kubectl set image
하루에 10번이면 4단계 × 10번. 팀원이 문법 오류 있는 코드 합쳤는데 아무도 몰랐으면 그대로 배포 → 장애
→ 로봇한테 맡기기

## CI / CD
- CI (Continuous Integration, 지속적 통합) : 코드 합칠 때마다 자동으로 검사, 빌드 → 문제를 일찍 발견
- CD
  - Continuous Delivery : 언제든 배포할 수 있는 상태 유지 (운영 반영은 승인 받을 수도)
  - Continuous Deployment : 검증 통과하면 운영까지 자동 반영

```
코드 푸시 → [CI] 소스 받기 → 검사·테스트 → 이미지 빌드 → ghcr.io 푸시 → [CD] 쿠버네티스 배포
```
중간에 하나라도 실패하면 뒤로 안 넘어감

## 워크플로 구조
```yaml
name: Build and Push Image   # 이름
on:                          # 언제 (트리거)
  push:
    branches: [master]
jobs:                        # 할 일
  build:
    runs-on: ubuntu-latest   # 어디서 (깃허브가 빌려주는 리눅스 서버)
    steps:                   # 순서대로
      - uses: actions/checkout@v7       # 남이 만든 액션 가져다 쓰기
      - run: ruff check . --select=E9,F # 직접 명령 실행
```
읽는 순서 : 언제(on) → 어디서(runs-on) → 무엇을(steps)

- workflow : .github/workflows/*.yml 파일 하나
- trigger(on) : push, pull_request, schedule, 수동(workflow_dispatch)
- job : 작업 단위. 매번 깨끗한 새 서버에서 시작, 여러 개면 기본 병렬 (needs로 순서)
- step : job 안의 한 단계 (uses 또는 run)
- runner : 실제로 도는 서버. public 저장소면 무료

### 초록✓ 빨간X는 종료 코드로 판단
```bash
ruff check . --select=E9,F ; echo $?    # 0 → 성공 → 다음 단계 (초록✓)
curl -f http://localhost:5000/nope ; echo $?   # 22 → 실패 → 멈춤 (빨간X)
```
화면에 뭐가 찍히든 상관없고 0이냐 아니냐만 봄
→ CI에 넣는 도구는 실패하면 0이 아닌 값을 내야 함 (ruff, unittest, curl -f)

`${{ }}` 문법
- `${{ github.actor }}` 실행한 사람 / `${{ github.repository_owner }}` 저장소 주인
- `${{ secrets.GITHUB_TOKEN }}` 깃허브가 실행마다 새로 주는 임시 토큰 (끝나면 만료)
- compose는 `${REDIS_PASSWORD}`, k8s는 `$(REDIS_PASSWORD)`, 액션은 `${{ secrets.… }}` 헷갈림

`uses: actions/checkout@v7` = 만든 곳 / 액션 이름 @ 주 버전
남의 코드가 내 저장소 권한으로 도는 거라 믿을 만한 것만 (actions/, docker/)

## 검사 3종류
- 문법 검사 (compileall) : 파이썬이 읽을 수 있나? → `def broken(:`
- 린트 (ruff) : 읽히긴 하는데 버그 가능성 있나? 실행 안 하고 잡음 → `print(APP_TITL)` 오타
- 테스트 (unittest) : 실제로 실행해서 의도대로 되나? → /healthz가 500

`ruff check . --select=E9,F` : E9 문법 오류 / F 정의 안 된 변수, 안 쓰는 import 등
빠르고 싼 것부터 앞에 → 실패를 일찍 발견

## 테스트 코드 - guestbook/tests/test_app.py
```python
import unittest
import app as guestbook

class GuestbookTest(unittest.TestCase):
    def setUp(self):                          # 테스트마다 먼저 실행
        guestbook.app.config.update(TESTING=True)
        guestbook._memory_entries.clear()     # 메모리 방명록 비우기 (테스트끼리 영향 X)
        self.client = guestbook.app.test_client()   # 서버 안 켜고 요청 보내는 가짜 브라우저

    def test_health(self):
        response = self.client.get('/healthz')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.get_json()['status'], 'ok')

    def test_add_and_read(self):
        response = self.client.post('/add', data={'name': 'student', 'message': 'hello'})
        self.assertEqual(response.status_code, 302)   # 글 쓰면 첫 화면으로 redirect
        entries = self.client.get('/api/entries').get_json()
        self.assertEqual(entries['count'], 1)
        self.assertEqual(entries['entries'][0]['message'], 'hello')
```
- 파일 이름, 함수 이름이 test로 시작해야 테스트로 인식
- assertEqual(실제, 기대) 다르면 실패 → 종료 코드 1 → 빨간X

푸시 전에 내 컴퓨터에서 확인 (컨테이너로)
```bash
cd ~/devops_github/guestbook
docker run --rm -v "$PWD":/app -w /app -e PYTHONDONTWRITEBYTECODE=1 python:3.12-slim \
  sh -c "pip install -q ruff -r requirements.txt && ruff check . --select=E9,F --no-cache \
  && python -m unittest discover -s tests -v"
```
test_app.py = 시험 문제와 정답 / build.yml = 그 시험을 언제, 어디서, 어떤 순서로 볼지 정한 지시서

## .github/workflows/build.yml
저장소 **루트** 아래에 둬야 함 (guestbook 안 X)
```yaml
name: Build and Push Image
on:
  push:
    branches: [master]            # 내 레포 기본 브랜치는 master
    paths:                        # 앱이 바뀐 경우에만
      - 'guestbook/**'
      - '.github/workflows/build.yml'
  pull_request:
    branches: [master]            # PR 검사
  workflow_dispatch:              # Actions 탭에서 수동 실행

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository_owner }}/guestbook

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read              # 코드 읽기만
      packages: write             # ghcr.io에 이미지 올리기
    defaults:
      run:
        working-directory: guestbook   # run 명령은 guestbook 폴더에서 (uses에는 적용 X)
    steps:
      - name: 소스 코드 가져오기
        uses: actions/checkout@v7
      - name: Python 준비
        uses: actions/setup-python@v7
        with:
          python-version: '3.12'
      - name: 코드 검사 (Lint)
        run: |
          pip install ruff
          ruff check . --select=E9,F
      - name: 앱 동작 테스트
        env:
          REDIS_HOST: ''          # 빈 값 = 메모리 모드
        run: |
          python -m pip install -r requirements.txt
          python -m unittest discover -s tests -v
      - name: QEMU 준비            # 다른 CPU 아키텍처 에뮬레이션
        uses: docker/setup-qemu-action@v4
      - name: Buildx 준비          # 멀티플랫폼 빌드
        uses: docker/setup-buildx-action@v4
      - name: ghcr.io 로그인
        if: github.event_name != 'pull_request' && github.ref == 'refs/heads/master'
        uses: docker/login-action@v4
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # 따로 시크릿 안 만들어도 됨
      - name: 이미지 태그 결정
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=,format=short
            type=raw,value=latest,enable={{is_default_branch}}
      - name: 빌드 & 푸시
        uses: docker/build-push-action@v7
        with:
          context: ./guestbook    # 루트 말고 앱 폴더가 빌드 재료
          push: ${{ github.event_name != 'pull_request' && github.ref == 'refs/heads/master' }}
          tags: ${{ steps.meta.outputs.tags }}
          platforms: linux/amd64,linux/arm64
```
- `branches:` 를 `branch:`로 쓰면 워크플로가 무효
- PR에서는 빌드만 하고 푸시는 안 함 (아직 합쳐지지 않은 코드니까). master에 들어온 다음에 푸시

### 태그 전략
- latest는 계속 덮어써짐. 어제 latest랑 오늘 latest가 다른 이미지 → 롤백하려 해도 어제 게 뭔지 모름
- 커밋 해시(7글자)로 태그 → "이 이미지는 이 커밋으로 만들어졌다" 추적 가능

## 실습 1 - 첫 워크플로
```bash
git switch master && git pull --ff-only && git switch -c feature/ci-setup
mkdir -p guestbook/tests .github/workflows
# test_app.py, build.yml 작성
git add .github guestbook/tests guestbook/templates
git commit -m "CI 파이프라인 추가"
git push -u origin feature/ci-setup
gh pr create --fill
gh pr checks --watch           # 조금 기다렸다가
gh pr merge --squash --delete-branch
git switch master && git pull --ff-only
```
- Actions 탭에서 초록✓, step 누르면 로그 보임
- github.com/Hwan028?tab=packages 에서 커밋 해시 태그 붙은 이미지 확인
- 나는 docker build, push 안 했음. git push, PR, 머지만 함
- 403 나면 : 예전에 CLI로 만든 guestbook 패키지가 이 저장소랑 연결 안 돼 있어서 → Package settings > Manage Actions access > 저장소 추가, Role Write

```bash
gh run list --limit 5
gh run view --log-failed       # 실패한 단계 로그만
gh run rerun --failed
gh workflow run build.yml --ref master   # 수동 실행

kubectl set image deployment/guestbook web=ghcr.io/hwan028/guestbook:<커밋태그>
```
이 마지막 set image를 자동으로 하면 CD

## 실습 2 - 빨간X → 초록✓
```bash
git switch -c feature/ci-errors
echo "def broken(:" >> guestbook/app.py     # 문법 오류
git commit -am "문법 오류 확인" && git push -u origin feature/ci-errors
gh pr create --fill                         # 빨간X
gh run view --log-failed                    # exit code 1
sed -i '' '$ d' guestbook/app.py            # 마지막 줄 삭제 (맥은 -i '')
git commit -am "문법 오류 수정" && git push  # 초록✓
```
- `-am` : 추적 중인 파일 변경을 add + commit 한 번에 (새 파일은 X)
- `print(APP_TITL)` 넣으면 compileall은 0(통과)인데 ruff가 F821 Undefined name으로 잡음
- healthz를 500으로 바꾸면 린트는 통과, 테스트에서 `AssertionError: 500 != 200`
  → 그대로 배포됐으면 liveness가 계속 실패해서 재시작 반복했을 것
- 되돌릴 땐 `git revert HEAD --no-edit`

로그는 **아래에서 위로** : 결과(exit code 1) → 어디서(app.py:95:11) → 원인(F821 Undefined name)

테스트 통과 = 버그 없음이 아님. 테스트한 부분만 보장. 기능 추가할 때 테스트도 같이 늘리기

## 브랜치 보호
CI가 실패해도 머지 버튼은 눌림. 실패 검사와 머지 차단은 다른 기능
Settings > Rules > Rulesets > New branch ruleset
- Active, Target : Include default branch
- Require a pull request before merging
- Require status checks to pass → build 추가
(또는 Settings > Branches 클래식 규칙 : Require approvals는 끄기. 혼자라 승인해 줄 사람이 없음)

```bash
gh api "repos/Hwan028/devops/rules/branches/master" --jq '.[].type'   # pull_request, required_status_checks 나오면 OK
```
- master에 직접 push → `push declined due to repository rule violations`
- 깨진 코드로 PR 올리면 머지 버튼 비활성화 → 고치면 다시 검사 → 초록✓ 뒤에 활성화
- CI의 진짜 가치는 빌드보다 main(master)을 지키는 것

README 올리는 법도 바뀜 : 브랜치 → PR → 머지. 태그는 머지 끝난 master에 (squash merge는 커밋을 새로 만들어서)
```bash
git switch -c week12-report
git add week12 && git commit -m "week12: 깃허브 액션"
git push -u origin week12-report
gh pr create --fill && gh pr checks --watch
gh pr merge --squash --delete-branch
git switch master && git pull --ff-only
git tag week12 && git push origin week12
```

## 정리
CI는 여러 사람의 코드를 합칠 때마다 자동으로 검사하고 빌드해서 문제를 일찍 발견하는 것이고, CD는 검증된 결과물을 언제든 배포할 수 있게 하거나 운영까지 자동으로 반영하는 것이다. 사람이 build, push, set image를 반복하는 대신 깃허브 액션 같은 도구에 맡긴다.

워크플로는 .github/workflows 아래 YAML 파일 하나이고, on으로 언제 실행할지, runs-on으로 어디서 실행할지, steps로 무엇을 할지 정한다. 각 job은 깨끗한 새 서버에서 시작하며, 각 단계의 성공과 실패는 화면 출력이 아니라 명령의 종료 코드로 판단한다. 0이면 다음 단계로 가고, 아니면 거기서 멈춘다.

검사는 비용이 적은 순서로 배치한다. 문법 검사는 코드를 읽을 수 있는지, 린트는 실행하지 않고 버그 가능성을, 테스트는 실제로 실행해서 의도대로 동작하는지를 본다. 앞 단계에서 실패하면 이미지 빌드와 푸시까지 가지 않아서 오류 있는 이미지가 만들어지지 않는다.

이미지 태그는 덮어써지는 latest 대신 커밋 해시를 써야 어떤 코드로 만든 이미지인지 추적하고 되돌릴 수 있다. ghcr.io에 올릴 때는 깃허브가 실행마다 발급하는 GITHUB_TOKEN을 쓰므로 따로 비밀번호를 등록하지 않아도 된다.

CI가 실패를 알려 줘도 머지 자체는 막지 않는다. 브랜치 보호 규칙으로 검사를 통과해야만 머지할 수 있게 해야, 깨진 코드가 기본 브랜치에 합쳐지는 것을 막을 수 있다.

## 주의!
- 내 레포 기본 브랜치는 master라서 워크플로의 main은 전부 master로
- 워크플로 파일은 저장소 루트의 .github/workflows/ 에. 맥 sed는 `sed -i ''`
