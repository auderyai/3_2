# 3-2 트러블슈팅 보고서

## 문제 1: SSH 접속이 시간 초과됨

### 증상

컴퓨터를 종료한 뒤 CloudShell에서 다음과 같은 메시지가 나왔다.

```text
ssh: connect to host 3.38.190.53 port 22: Connection timed out
```

`ssh`는 원격 컴퓨터에 접속하는 명령이고, `port 22`는 SSH가 사용하는 문입니다. `Connection timed out`은 정해진 시간 동안 상대방이 연결을 허락하지 않았다는 뜻입니다.

### 원인

Security Group에서 SSH 포트 22를 이전 CloudShell IP인 `13.236.136.60/32`만 허용하고 있었다. 컴퓨터를 다시 켜면서 새 CloudShell의 외부 IP가 `3.104.55.219`로 바뀌었고, 새 IP는 허용 목록에 없었다.

### 확인 명령

```bash
CURRENT_IP=$(curl -s https://checkip.amazonaws.com)
echo "$CURRENT_IP"
```

- `curl`: 인터넷 주소에 요청을 보내는 프로그램이다.
- `-s`: 불필요한 진행 표시를 숨긴다.
- `CURRENT_IP=$(...)`: 명령 결과를 변수에 저장한다.
- `echo`: 저장된 값을 화면에 출력한다.

결과는 다음과 같았다.

```text
3.104.55.219
```

### 해결 명령

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0728c434cd2c7d7d8 \
  --protocol tcp \
  --port 22 \
  --cidr 3.104.55.219/32 \
  --region ap-northeast-2
```

- `authorize-security-group-ingress`: 들어오는 통신 규칙을 추가한다.
- `--group-id`: 어느 Security Group을 수정할지 지정한다.
- `--protocol tcp`: SSH가 사용하는 TCP 통신을 지정한다.
- `--port 22`: SSH 포트만 지정한다.
- `--cidr .../32`: 정확히 한 개의 IP만 허용한다.
- `--region`: 서울 리전의 규칙을 수정한다.

이후 SSH 접속이 성공했다.

## 문제 2: `<내공인IP>`를 그대로 입력함

### 증상

```text
bash: 내공인IP: No such file or directory
```

### 원인

`<내공인IP>`는 실제 입력값이 아니라 설명용 자리표시자였다. Bash에서 `<`와 `>`는 파일 입출력에 사용하는 특수문자라서, Bash가 파일 이름으로 해석했다.

### 해결

자리표시자를 실제 IP로 바꾸었다.

```bash
--cidr 3.104.55.219/32
```

## 문제 3: 호스트 Nginx와 Docker가 같은 포트를 사용함

### 원인

컴퓨터 한 대의 같은 포트는 보통 한 프로그램만 사용할 수 있다. 호스트 Nginx가 이미 80번 포트를 사용하고 있는데 Docker 컨테이너도 80번 포트를 사용하려 하므로 충돌할 수 있다.

### 해결

```bash
sudo systemctl disable --now nginx
```

- `sudo`: 관리자 권한으로 실행한다.
- `systemctl`: Linux 서비스의 시작·중지 상태를 관리한다.
- `disable`: 다음 부팅 때 자동 실행하지 않게 한다.
- `--now`: 지금 즉시 중지한다.

그 후 Docker에 `-p 80:80`을 사용해 EC2의 80번 포트와 컨테이너의 80번 포트를 연결했다.

## 문제 4: HTTP 주소가 HTTPS 주소로 이동함

### 결과

HTTP 요청은 `301 Moved Permanently`를 반환하고, `Location`에 HTTPS 주소가 표시되었다. 이것은 실패가 아니라 보안상 HTTP를 HTTPS로 바꾸는 정상적인 동작이다.

```text
HTTP 301 → HTTPS
HTTPS 200 → 정상 포트폴리오
```

