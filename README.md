# 코로나 이후 문화생활은 어디까지 회복했을까?

2026-2 산업데이터시각화 개인 프로젝트 · Streamlit 대시보드

- 질문: 코로나 직전(2019년)과 비교해 관람·영화·독서·궁능원 방문은 어디까지 돌아왔는가
- 배포 URL: https://culture-recovery.streamlit.app
- 데이터: e-나라지표 통계표 7개(국가데이터처 사회조사, 영화진흥위원회, 한국문화예술위원회, 문화체육관광부, 궁능원 관람통계)
- 출처·집계 기준·주의할 점: [data/SOURCES.md](data/SOURCES.md)

## 파일
| 파일 | 내용 |
|---|---|
| `app.py` | 대시보드(차트 5개, 입력 위젯 6개) |
| `requirements.txt` | 서버가 설치할 패키지 |
| `data/culture_recovery.csv` | 앱이 읽는 정리된 데이터(30개 지표, 1,173행) |
| `data/raw/` | 내려받은 원자료 표(HTML 원본과 같은 내용의 CSV) |
| `build_data.py` | 원자료를 CSV로 정리하는 스크립트 |

## 내 컴퓨터에서 실행
```
pip install -r requirements.txt
streamlit run app.py
```
