# tesla-lte-forensics

테슬라 차량의 LTE 연구에서 공개된 패킷을 바탕으로, 연결 이상이 발생했을 때 패킷 기록만으로 확인할 수 있는 범위를 조사한다.

## 분석 결과

데이터면의 마지막 차량 발신은 #5693이다. 이후 캡처에 남은 75개 패킷(TCP 52개, QUIC 16개, ICMP 7개)은 전부 차량 방향이었다. 제어면 파일에서는 인증 전 식별자 교환과 시험망의 암호 선택, 등록 수락 후 반복된 해제 요청을 확인했다. 두 파일의 기록 시간은 겹치지 않는다.

| 보고서 | 내용 |
| --- | --- |
| [전체 사례와 논문 대조](all-cases.md) | 데이터면 5,768개·제어면 35개 프레임에서 확인한 사실, 논문의 6개 평가 항목별 증거와 한계 |
| [전체 연결 목록](connections.md) | TCP 33개, UDP 19개, 재전송 54개 프레임, DNS 질의·응답 25쌍 |
| [LTE 등록·보안·해제 타임라인](control-plane.md) | USER 2 링크 디코딩, 식별·인증 순서, 광고한 기능과 시험망이 실제로 선택한 알고리즘 |
| [TCP 스트림 6 상세 분석](analysis.md) | 동일한 24바이트 재전송과 차량 ACK가 관측되지 않은 95.474초 |

## 첫 번째 사례

[차량 ACK가 보이지 않은 95.474초 — TCP 스트림 6 분석](analysis.md)

차량과 서버가 양방향으로 통신하던 연결에서, 서버가 보낸 24바이트를 차량이 확인했다는 TCP ACK가 이후 기록에서 보이지 않았다. 서버는 동일한 24바이트를 여덟 번 재전송했다. 보고서에는 정상 교환부터 스트림의 마지막 패킷까지의 프레임 번호와 Wireshark 필터를 담았다.

## 자료

Evangelos Bitsikas, Jason Veara, Aanjhan Ranganathan이 공개한 `data-plane.pcapng`와 `control-plane-attach-example.pcap`를 사용했다. 아래 Zenodo 페이지에서 같은 파일을 받아 보고서의 필터를 적용할 수 있다. 공개 자료의 라이선스는 CC BY 4.0이다.

- [연구진의 원본 데이터 · Zenodo v1](https://zenodo.org/records/19699793)
- [Security Analysis of LTE Connectivity in Connected Cars · USENIX WOOT 2026](https://www.usenix.org/conference/woot26/presentation/bitsikas)
