# Lukas-HAN1608

## 소개

이 프로젝트는 암호화폐 시장에서 자동으로 매매를 수행하는 자동 거래 시스템입니다.

기술적 지표 분석, 리스크 관리, 주문 자동화 기능을 활용하여 사용자의 개입을 최소화하면서 거래를 수행하도록 설계되었습니다.

## 주요 기능

* 실시간 암호화폐 시세 조회
* 자동 매수 및 매도 주문 실행
* 기술적 지표 기반 매매 전략 적용
* 손절 및 익절을 포함한 리스크 관리
* 거래 내역 저장 및 관리
* 알림 기능을 통한 거래 상태 확인
* 설정값 기반 자동 운용

## 사용 기술

* Python
* Binance API
* Pandas
* NumPy
* SQLite

## 프로젝트 구조

```text
├── bot.py
├── trader.py
├── strategy.py
├── indicators.py
├── exchange.py
├── risk_manager.py
├── notifier.py
├── database.py
├── dashboard.py
└── config.py
```

## 사용 방법

### 1. 저장소 다운로드

```bash
git clone https://github.com/사용자명/Lukas-HAN1608.git
cd Lukas-HAN1608
```

### 2. 패키지 설치

```bash
pip install -r requirements.txt
```

### 3. 환경 설정

`config.py` 파일에 API 키 및 거래 설정을 입력합니다.

### 4. 실행

```bash
python bot.py
```

## 주의사항

본 프로젝트는 학습 및 연구 목적으로 제작되었습니다.

실제 투자에 사용할 경우 발생하는 손실에 대한 책임은 사용자 본인에게 있습니다.

## 라이선스

MIT License
