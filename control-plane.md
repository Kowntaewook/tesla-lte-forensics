# LTE 제어면 · 등록 요청부터 연결 해제까지

`control-plane-attach-example.pcap`에는 40.366초 동안 35개 프레임이 기록됐다. 단말은 인증 전에 가입자 식별 요청에 응답했고, 인증 및 보안 모드 교환을 거쳐 망으로부터 Attach Accept를 받았다. 이후 단말 발신 Detach Request가 세 번 보인다. 이 파일에서 Attach Complete, Detach Accept, 해제 후 재등록까지 확인되지는 않는다.

## 프레임 타임라인

시간은 이 파일 첫 프레임 이후 경과 초다. 프레임 번호는 데이터면 파일과 독립적이다.

| 프레임 | 상대 초 | 관찰 내용 | 판정 |
| --- | ---: | --- | --- |
| #1–#4 | 0.000–0.046 | Random Access Response, RRC 연결 요청·설정·설정 완료. #4에 NAS Attach Request와 PDN Connectivity Request가 함께 실림 | 무선 연결 설정과 데이터망 연결 요청이 보인다. #4의 EPS 식별자 유형은 GUTI다. |
| #5–#8 | 0.047–0.067 | #6 망의 Identity Request, #7 단말의 Identity Response. 요청·응답의 유형은 IMSI. #5·#8은 RLC 확인 | 이 시험망에서는 #9 인증 요청 전에 영구 가입자 식별자 유형이 전송됐다. 실제 번호는 분석에 필요하지 않다. |
| #9–#12 | 0.068–0.187 | #9 Authentication Request, #11 Authentication Response. #10·#12는 RLC 확인 | 식별 절차와 이후 인증 절차의 순서를 구분할 수 있다. |
| #13–#18 | 0.189–0.227 | #13 NAS Security Mode Command, #14 Complete. #16·#17 ESM 정보 요청·응답. #15·#18은 RLC 확인 | 이 교환에서 망이 NAS 보안 알고리즘을 지정하고 단말이 완료 메시지를 보냈다. |
| #19–#22 | 0.230–0.286 | #19 RRC SecurityModeCommand, #20 Complete, #21 UE Capability Enquiry, #22 RLC 확인 | 무선 구간의 보안 설정과 단말 기능 조회가 이어진다. |
| #23–#27 | 0.306–0.323 | #23–#24 단말 기능 정보 전송·재조립. #25 RLC 확인. #26 RRC 재설정에 Attach Accept와 기본 EPS 베어러 활성화 요청이 실림. #27은 MAC 제어 정보 | #26은 망이 수락 메시지를 보낸 증거다. 이후 단말이 등록 완료 메시지를 보냈는지는 따로 확인해야 한다. |
| #28–#33 | 0.346–30.367 | #28·#30·#32 단말의 Combined EPS/IMSI Detach Request. 사이 간격 15.020초와 15.000초. #29·#31·#33에는 하위 계층 확인 | RLC ACK는 수신한 링크 데이터에 대한 확인이다. NAS 계층의 Detach Accept로 해석할 수 없다. |
| #34–#35 | 40.347–40.366 | 망이 RRCConnectionRelease를 보냄. 원인 필드는 `other`. 마지막 #35는 단말의 RLC 확인 | 이 기록에서 관측한 마지막 연결 상태다. 이후 다른 망의 선택이나 복구 시각은 기록 범위 밖이다. |

## 암호와 인증에서 실제로 확인한 값

| 질문 | 관측한 필드 | 해석 |
| --- | --- | --- |
| 단말은 어떤 암호를 **지원한다고 알렸나**? | #4에서 LTE 암호 EEA0 및 128-EEA1/2/3 지원, 무결성 EIA0 미지원 및 128-EIA1/2/3 지원. GSM A5/1·A5/3과 GPRS GEA/2·GEA/3 지원. 구형 신호 경로의 수신 SMS 지원 비트도 설정 | 단말이 시험망에 광고한 기능 목록이다. 이 비트들로 실제 2G 접속이나 SMS 수신을 입증할 수 없다. |
| 이 접속에서 망이 **선택한 값**은? | #13 NAS 명령은 EEA0와 128-EIA1, #19 RRC 명령은 eea0와 eia2. 각각 #14·#20에 Complete | EEA0은 암호화를 하지 않는 선택이다. 두 계층의 명령에서 무결성 알고리즘도 지정됐다. 이 값은 해당 실험 연결에서 관측한 설정이다. |
| 앱 트래픽에도 같은 값을 적용할 수 있나? | 제어면 파일에 앱 서버와의 TLS 교환은 없다. 별도 데이터면 캡처의 #118에는 TLS 1.3 ServerHello가 있다. | LTE와 TLS는 보호하는 구간이 다르다. 두 파일은 기록 시간도 달라서 동일 세션의 암호 상태로 합칠 수 없다. |

## 같은 디코딩으로 확인하기

이 PCAP의 링크 형식은 USER 2(DLT 149)다. TShark 4.6.8의 기본 프로필에서는 PKTAP으로 잘못 해석되어 일부 프레임에 Malformed가 표시됐다. 다음 명령은 해당 파일의 사용자 링크를 UDP로 매핑하고, UDP 안의 MAC-LTE를 인식시킨다. 두 번 읽는 옵션은 분할된 무선 메시지 재조립에 사용한다.

```sh
tshark -n -2 -r control-plane-attach-example.pcap \
  -o 'uat:user_dlts:"User 2 (DLT=149)","udp","0","","0",""' \
  --enable-heuristic mac_lte_udp \
  -T fields -e frame.number -e frame.time_relative \
  -e mac-lte.direction -e _ws.col.Info
```

Wireshark에서는 **Preferences → Protocols → DLT_USER**에서 User 2의 Payload protocol을 `udp`로 지정하고 **Analyze → Enabled Protocols**에서 `MAC-LTE over UDP`를 활성화한다. 그런 다음 `frame.number in {4,7,13,19,26,28,30,32,34}`를 적용하면 핵심 프레임을 볼 수 있다. #13·#19에서는 디코더의 기본 설정이 아니라 실제 Security Mode Command 내부의 선택 필드를 펼쳐 확인한다.

[전체 분석](all-cases.md) · [연구진의 캡처 설명](https://github.com/Signal-Intelligence-Laboratory/Tesla-security/blob/main/artifact/artifact-description.pdf)
