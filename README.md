# 실습 3 - Docker 이미지와 컨테이너 실행·격리·버전 변경 실습

## 1. 프로젝트 개요

웹서비스설계 교과목의 실습3 내용을 담은 레포지토리이다.  
Docker 이미지와 컨테이너 실행, 격리, 버전 변경을 실습하였다.

## 2. 파일 구조

```text
.
├── .dockerignore
├── .gitignore
├── Dockerfile
├── README.md
└── index.html
```


| 파일명 | 설명 |
|---|---|
| `.gitignore` | Git 추적 대상에서 제외할 파일 및 디렉터리 지정 |
| `.dockerignore` | Docker 빌드 컨텍스트에서 제외할 파일 및 디렉터리 지정 |
| `Dockerfile` | Docker 이미지 빌드 명세 |
| `index.html` | 이미지 빌드 시 Nginx의 웹 루트 디렉터리로 복사되는 HTML 파일 |
| `README.md` | 프로젝트 설명, 실행 방법 및 버전별 변경 사항 |

## 3. 실행 준비

GitHub 저장소를 로컬 환경에 clone 한다.

```bash
git clone https://github.com/kimjeoo/wsd-p-3.git
```

복제한 프로젝트 디렉터리에서 터미널을 열어 다음 명령어를 실행해 준비 상태를 확인한다.

```bash
docker version
```

Client와 Server가 모두 표시되는지 확인한다.

## 4. 실행 방법

### 4.1. 기본 이미지 다운로드

Docker Hub에서 Nginx 기본 이미지를 다운로드한다.

```bash
docker pull nginx:1.28-alpine
```

### 4.2. v1 이미지 빌드

현재 저장소의 index.html은 v2로 수정된 상태이다.
v1 이미지를 빌드하려면 index.html의 h1 태그 내용을
다음과 같이 변경한 후 저장한다.

```html
<h1>Release v1 is online.</h1>
```

Dockerfile을 기반으로 v1 이미지를 빌드한다.

```bash
docker build -t wsd13ko:v1 .
docker image ls wsd13ko
```

### 4.3. 컨테이너 A 실행

```bash
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```

브라우저에서 다음 주소로 접속한다.

- 접속 주소: http://127.0.0.1:18381
- 표시 문구: `Release v1 is online.`

### 4.4. 컨테이너 B 실행

동일한 v1 이미지를 사용하여 컨테이너 B를 생성한다.

```bash
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
```

- 접속 주소: http://127.0.0.1:18382
- 표시 문구: `Release v1 is online.`

### 4.5. v2 이미지 빌드 및 컨테이너 실행

index.html의 h1 태그 내용을 다음과 같이 수정한다.

```html
<h1>Release v2 is online.</h1>
```

수정된 index.html을 포함하는 v2 이미지를 빌드하고,
새로운 컨테이너를 생성한다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

- 접속 주소: http://127.0.0.1:18383
- 표시 문구: `Release v2 is online.`

### 4.6. 이미지 및 컨테이너 확인

```bash
docker image ls wsd13ko
docker ps --filter name=wsd13ko-
```

각 컨테이너의 접속 주소와 포트는 다음과 같다.

| 컨테이너 | 이미지 | 호스트 포트 | 내부 포트 | 접속 주소 |
|---|---|---:|---:|---|
| wsd13ko-a | wsd13ko:v1 | 18381 | 80 | http://127.0.0.1:18381 |
| wsd13ko-b | wsd13ko:v1 | 18382 | 80 | http://127.0.0.1:18382 |
| wsd13ko-v2 | wsd13ko:v2 | 18383 | 80 | http://127.0.0.1:18383 |

## 5. v1과 v2의 변경 사항

### 5.1. 소스 코드 변경

index.html의 h1 태그 내 제목 문구를 수정하였다.  
현재 레포지토리에 저장된 파일은 v2 버전의 index.html이다.

```diff
- <h1>Release v1 is online.</h1>
+ <h1>Release v2 is online.</h1>
```

Dockerfile과 .dockerignore는 변경하지 않았다.

### 5.2. 버전별 비교

| 항목 | v1 | v2 |
|---|---|---|
| 이미지 태그 | wsd13ko:v1 | wsd13ko:v2 |
| 기본 이미지 | nginx:1.28-alpine | nginx:1.28-alpine |
| 표시 문구 | Release v1 is online. | Release v2 is online. |
| 비교 대상 컨테이너 | wsd13ko-a | wsd13ko-v2 |
| 호스트 포트 | 18381 | 18383 |
| 컨테이너 포트 | 80 | 80 |

## 6. 실습 자원 정리

실습이 완료되면 생성한 컨테이너를 중지하고 삭제한다.

```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
```

실습에서 생성한 이미지 태그를 삭제한다.

```bash
docker image rm wsd13ko:v1 wsd13ko:v2
```

정리 결과를 확인한다.

```bash
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

위 명령은 실습에서 생성한 컨테이너와 이미지를 정리하며,
로컬 프로젝트 파일과 Nginx 기본 이미지는 삭제하지 않는다.
