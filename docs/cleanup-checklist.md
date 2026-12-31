# 3-2 AWS 자원 정리 체크리스트

> 아래 명령은 실제 AWS 자원을 종료하거나 삭제합니다. 모든 스크린샷과 보고서를 저장한 뒤 실행합니다.

## 실행 중 자원

- [x] EC2 인스턴스 ID 기록: `i-011f15cf41d9a3d37`
- [x] 공인 IP 기록: `3.38.190.53`
- [x] VPC ID 기록: `vpc-0edb56f4fe6cf7867`
- [x] Security Group ID 기록: `sg-0728c434cd2c7d7d8`
- [x] Docker 컨테이너 이름 기록: `portfolio-3-2`
- [x] 인증서 도메인 기록: `3-38-190-53.nip.io`

## 삭제 전 증빙

- [ ] 브라우저 HTTP/HTTPS 화면 저장
- [ ] `docker ps`에서 `Up` 화면 저장
- [ ] 외부 `/health`의 `200 OK` 화면 저장
- [ ] 아키텍처 다이어그램 저장
- [ ] 트러블슈팅 보고서 저장
- [ ] 이 체크리스트를 저장

## EC2와 Docker 종료

EC2에 SSH로 접속한 뒤 Docker 컨테이너를 중지하고 삭제한다.

```bash
sudo docker rm -f portfolio-3-2
exit
```

- `docker rm`: 컨테이너를 삭제한다.
- `-f`: 실행 중인 컨테이너도 강제로 중지한 뒤 삭제한다.
- `exit`: SSH 세션에서 나온다.

## EC2 종료

CloudShell에서 실행한다.

```bash
aws ec2 terminate-instances \
  --instance-ids i-011f15cf41d9a3d37 \
  --region ap-northeast-2
```

- `terminate-instances`: EC2를 영구 종료한다.
- `--instance-ids`: 종료할 인스턴스 ID를 지정한다.
- `--region`: 서울 리전의 인스턴스를 대상으로 한다.

종료가 끝날 때까지 기다린다.

```bash
aws ec2 wait instance-terminated \
  --instance-ids i-011f15cf41d9a3d37 \
  --region ap-northeast-2
```

`wait`는 AWS가 `terminated` 상태가 될 때까지 기다리는 명령이다.

## 남은 EBS 확인

```bash
aws ec2 describe-volumes \
  --region ap-northeast-2 \
  --filters Name=status,Values=available \
  --query 'Volumes[].{VolumeId:VolumeId,Size:Size,State:State}' \
  --output table
```

`available` 행이 있으면 EC2와 연결되지 않은 EBS가 남아 있다는 뜻이다. 사용하지 않는 볼륨은 ID를 확인한 뒤 삭제한다.

## 기타 확인

- [ ] Elastic IP를 사용했다면 Release
- [ ] NAT Gateway가 있다면 삭제
- [ ] Load Balancer가 있다면 삭제
- [ ] 사용하지 않는 EBS 삭제
- [ ] Security Group 확인
- [ ] Billing Dashboard에서 남은 비용 확인
- [ ] CloudTrail 이벤트 확인

## 정리 결과

- 정리 실행일: ____________________
- EC2 상태: ____________________
- 남은 EBS: ____________________
- Elastic IP 상태: ____________________
- Billing 확인 결과: ____________________
