# 웹서비스설계 13주차 Docker 실습

작은 HTML 페이지를 Nginx 이미지에 넣어 컨테이너로 실행하는 실습입니다.

## 파일 구성

- `Dockerfile` : `nginx:1.28-alpine`을 기본 이미지로 하고 `index.html`을 이미지 안에 복사합니다.
- `.dockerignore` : `Dockerfile`과 `index.html`만 빌드에 포함합니다.
- `index.html` : 서비스할 웹페이지 (현재 v2)
- `README.txt` : 수업에서 제공된 시작 코드 안내문

## 실행 방법

Docker Desktop을 실행한 뒤 이 폴더에서 아래 명령을 실행합니다.

```
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 을 열면 "Release v2 is online."이 보입니다.

- `-p 127.0.0.1:18383:80` : 내 PC의 18383번 포트를 컨테이너의 80번 포트(Nginx)에 연결합니다.
- 18383번이 이미 사용 중이면 앞쪽 숫자(호스트 포트)만 바꿉니다.

실행 상태와 로그는 아래 명령으로 확인합니다.

```
docker ps --filter name=wsd13ko-
docker logs --tail 30 wsd13ko-v2
docker port wsd13ko-v2
```

## 정리

```
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1 → v2 변경 내용

- `index.html`의 제목 문구를 `Release v1 is online.`에서 `Release v2 is online.`으로 바꿨습니다.
- 편집기의 자동 정렬 때문에 파일 전체의 줄 모양도 바뀌었지만, 내용 변경은 위의 한 곳입니다.
- v1 상태는 첫 번째 커밋(`v1: 시작 코드`), v2 상태는 두 번째 커밋에서 확인할 수 있습니다.

로컬 파일을 고치는 것만으로는 실행 중인 컨테이너가 바뀌지 않습니다. 바뀐 파일로 이미지를 다시 빌드하고, 그 이미지로 새 컨테이너를 실행해야 v2 페이지가 서비스됩니다.

## 실습에서 사용한 이름과 포트

| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| wsd13ko-a | wsd13ko:v1 | 18381 → 80 |
| wsd13ko-b | wsd13ko:v1 | 18382 → 80 |
| wsd13ko-v2 | wsd13ko:v2 | 18383 → 80 |
