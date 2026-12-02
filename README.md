# tesla-lte-forensics

테슬라 차량의 LTE 연구에서 공개된 패킷을 바탕으로, 연결 이상이 발생했을 때 패킷 기록만으로 확인할 수 있는 범위를 조사한다.

## 첫 번째 사례

[차량 ACK가 보이지 않은 95.474초 — TCP 스트림 6 분석](analysis.md)

차량과 서버가 양방향으로 통신하던 연결에서, 서버가 보낸 24바이트를 차량이 확인했다는 TCP ACK가 이후 기록에서 보이지 않았다. 서버는 동일한 24바이트를 여덟 번 재전송했다. 보고서에는 정상 교환부터 스트림의 마지막 패킷까지의 프레임 번호와 Wireshark 필터를 담았다.

## 자료

Evangelos Bitsikas, Jason Veara, Aanjhan Ranganathan이 공개한 `data-plane.pcapng`를 사용했다. 아래 Zenodo 페이지에서 같은 파일을 받아 보고서의 필터를 적용할 수 있다. 공개 자료의 라이선스는 CC BY 4.0이다.

- [연구진의 원본 데이터 · Zenodo v1](https://zenodo.org/records/19699793)
- [Security Analysis of LTE Connectivity in Connected Cars · USENIX WOOT 2026](https://www.usenix.org/conference/woot26/presentation/bitsikas)
