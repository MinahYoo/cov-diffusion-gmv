# Diffusion and Bayesian Covariance Estimation for GMV Portfolios

확산 모델로 공분산을 추정하면 최소분산(GMV) 포트폴리오의 변동성이 실제로 줄어드는지 확인한 프로젝트.
미국 주식(CRSP 일별 데이터)으로 표본 공분산, Ledoit-Wolf, 베이지안 Inverse-Wishart 추정과 비교했다.

## Results

Test period: Jan 2021 – Dec 2024 (47 rebalances, 987 trading days)

| Method | Vol. | Return | Sharpe | MDD | Turnover | Net return (10 bps) |
|---|---:|---:|---:|---:|---:|---:|
| Bayesian IW | 12.62% | 11.32% | 0.91 | -17.7% | 1.09 | 9.88% |
| Sample covariance | 12.69% | 10.49% | 0.85 | -19.0% | 0.42 | 9.93% |
| Diffusion (SDEdit) | 12.72% | 10.56% | 0.85 | -19.1% | 0.42 | 10.00% |
| Ledoit-Wolf | 13.07% | 10.61% | 0.84 | -19.6% | 0.37 | 10.11% |
| Equal weight | 17.38% | 10.20% | 0.65 | -25.8% | 0.15 | 10.00% |

전체 지표는 [`comparison_performance_summary.csv`](results/comparison/comparison_performance_summary.csv)에 있다.

확산 모델은 표본 공분산과 거의 차이가 없었다. 변동성은 베이지안 추정이 가장 낮았지만 회전율이 2.5배 정도 높아서, 거래비용을 빼면 수익률이 표본 공분산보다 조금 낮다. GMV 방법끼리의 차이는 작고 유의성 검정은 하지 않았다.

## Method

- Universe: 리밸런싱 시점마다 시가총액 상위 500개 보통주
- Sleeve: 같은 산업(SIC 두 자리)의 10개 종목씩, 겹치지 않게 구성
- Covariance: 직전 126거래일 수익률로 추정
- Portfolio: sleeve별 long-only GMV, sleeve 간 동일 비중, 21거래일 보유
- Split: train 2000–2013 / validation 2014–2020 / test 2021–2024

**Diffusion (SDEdit).** 표본 공분산을 matrix-log 벡터(55차원)로 바꿔 노이즈를 조금 섞은 뒤, unconditional DDPM으로 복원한 20개를 평균한다 (quadratic schedule, T=50, ρ=0.1).

**Bayesian IW.** 126일 표본 공분산을 prior scale로, 최근 21일 수익률을 likelihood로 둔 posterior mean을 쓴다.

## Usage

```bash
pip install -r requirements.txt
pytest tests/
```

CRSP는 WRDS 구독 데이터라 원본과 종목별 중간 파일(`data/`)은 올리지 않았다. [`note.ipynb`](note.ipynb)의 쿼리로 받아 `data/raw/crsp_daily.parquet`에 두면 된다.

```bash
python scripts/01_clean_crsp_data.py
python scripts/02_build_universe_and_groups.py
python scripts/03_build_covariance_datasets.py
python scripts/08_run_bayesian_test.py
python scripts/09_compare_diffusion_vs_bayesian.py
```

`09`는 학습된 SDEdit 모델과 scaler(`artifacts/brhie/`)가 있어야 돌아간다. 이 파일은 저장소에 없다.
`04`–`07`은 다음 달 공분산을 예측하는 conditional DDPM 코드이고, 위 표에는 포함되지 않는다.

## Notes

- Bayesian prior scale에 자유도를 곱하지 않아 최근 21일의 영향이 크다. 회전율이 높은 것도 이 때문일 수 있다.
- 설정 파일의 test 종료일은 2025년이지만 받은 데이터는 2024-12-31까지다.
- 설계를 바꾼 내역: [`reports/implementation_notes.md`](reports/implementation_notes.md)

## Authors

Brian Rhie, Minah Yoo
