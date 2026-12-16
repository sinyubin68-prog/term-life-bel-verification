# 정기보험 BEL 모형의 독립 검증 자동화

한 계약의 BEL(최선추정부채)을 **파이썬, 엑셀 수식, 후방 재귀식** 세 방식으로 다시 계산해 일치하는지 확인하고, 계약을 10,000건까지 늘려 입력 오류·계산 오류를 찾아내는 검증 도구를 만든 프로젝트입니다. 가정(사망률·해지율)이 바뀔 때 BEL이 얼마나 움직이는지도 공개 자료로 근거를 보강해 측정했습니다.

> **가상 계약 기반 실습입니다.** 실제 결산이나 감사 업무가 아니고 IFRS17 BEL 전체 산출도 아닙니다(단순화한 연 단위 모형). **구현이 서로 일치함을 확인한 것**이며 "BEL이 맞다"는 뜻이 아닙니다. 쓸 수 있는 말과 없는 말은 [CLAIMS.md](verification/CLAIMS.md)에 있습니다.
> 구현·실험은 AI 도구(Claude Code)의 도움을 받아 진행했습니다.

## 한눈에 보기
| 단계 | 한 일 | 결과 |
|---|---|---|
| 1. 기준 고정 | 기존 모형의 입력·코드·결과를 원본 그대로 보존(기준선 v1) | 재현 성공 |
| 2. Excel 재산출 | 같은 계약을 엑셀 수식으로 다시 계산 | 일치, 일부러 넣은 오류 탐지 |
| 3. 대량 계약 | 가상 계약 100건·10,000건 입력 대사, 계약별·집계 검증 | 삽입 오류 100건 4/4, 10,000건 40/40 탐지, 정상 데이터 경고 0 |
| 4. 가정 변경 | 사망률·해지율·할인율·사업비 민감도, 1년 BEL 변동 분해, 근거 보강 | 미설명 차이 계약별 최대 약 5e-09원 |
| 5. 검증조서 | 한 번에 실행해 실행 번호별 조서를 남김 | 3개 기준선 31건 전부 통과 |

기준선은 셋입니다. 가정의 근거를 단계적으로 바꿔 가며 같은 검증을 모두 통과시켰습니다.
| 기준선 | 사망률 | 해지율 | 대표 계약 보험료 |
|---|---|---|---|
| v1 | 전 국민 완전생명표 | 임의 5% | 264,173원 |
| v2 | 전 국민 완전생명표 | 생보협회 공시 환산(1~7년차 11.3, 14.0, 14.9, 13.9, 13.3, 9.1, 8.1%) | 233,243원 |
| v3 | 보험개발원 제9회 경험생명표 | v2와 같음 | 124,046원 |

v3가 v2보다 현실적이라는 근거는 없습니다(시장 보험료와 비교하지 않았습니다). 사망률 표를 바꾸면 보험료가 절반이 된다는 사실만 확인했습니다.

## 가장 먼저 읽을 문서
1. [verification/CLAIMS.md](verification/CLAIMS.md) — 이 프로젝트가 말할 수 있는 것과 없는 것, 해소하지 못한 한계
2. [verification/PORTFOLIO.md](verification/PORTFOLIO.md) — 실행한 건수·검출한 오류·수정 전후 금액
3. [verification/workpaper/발견사항.csv](verification/workpaper/발견사항.csv) — 프로젝트 중에 찾은 문제 9건(제 실수 포함)과 수정 전후
4. [verification/REPRODUCE.md](verification/REPRODUCE.md) — 재실행 안내서
5. [verification/README_step3.md](verification/README_step3.md), [README_step4.md](verification/README_step4.md) — 3·4단계 상세

## 직접 실행해 보기
```bash
pip install -r requirements.txt
python verification/workpaper/run_workpaper.py --baselines v3     # 기준선 v3 검증 10건, 약 1~2분
```
`verification/workpaper/runs/RUN_날짜시각_커밋/`에 `검증조서.csv`, 실행 정보(커밋·입력 해시), 로그, 체크리스트가 남습니다. 이전 실행 폴더는 보존됩니다.

## 폴더
| 위치 | 내용 |
|---|---|
| `baseline/` | 기준선 v1(원본 보존)·v2·v3와 재생성 스크립트 |
| `verification/` | 검증 도구, 문서, 단계별 결과 |
| `verification/workpaper/` | 검증조서 생성기와 실행 기록, 발견사항 |
| `verification/public_*` | 공개 자료(생보협회 공시 환산, 보험개발원 경험생명표·INCOS 보험계약성적표) 입력과 추출 스크립트 |
| `docs/README_원본프로젝트.md` | 확장 전 원본 프로젝트(해지율·할인율 민감도, 월간 자동 갱신) 설명 |
| `term_life_bel_sensitivity.ipynb`, `run_pipeline.py` | 원본 프로젝트의 노트북과 파이프라인 |
