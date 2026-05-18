# public_data

반도체 설비/공정 관련 **공개 데이터셋 4종** 의 로딩, 캐싱, 시계열 시각화 sample 노트북 모음.
사내 FDC / EES 분석 흐름을 공개 데이터로 연습하기 위한 reference 코드입니다.

## 폴더 구조

```
public_data/
├── README.md
├── README.ipynb                          # README 와 동일 내용 (markdown 셀)
├── sample_01_zenodo_equipment.ipynb      # Zenodo 반도체 frontend 장비 센서
├── sample_02_uci_secom.ipynb             # UCI SECOM (반도체 제조 공정 591 features)
├── sample_03_nasa_phm2018.ipynb          # NASA DASHlink PHM 2018 (ion mill etch tool)
├── sample_04_uci_ai4i.ipynb              # UCI AI4I 2020 (predictive maintenance)
└── public_semiconductor_data/            # (.gitignore — 데이터는 노트북 실행 시 자동 다운로드)
    ├── zenodo/
    │   ├── EquipmentData.zip
    │   ├── equipment1.csv
    │   ├── equipment2.csv
    │   └── response.csv
    ├── secom/
    │   └── secom.parquet
    ├── phm2018/
    │   └── 01_M02_DC_test.csv
    └── ai4i/
        └── ai4i.parquet
```

> `public_semiconductor_data/` 는 약 134 MB 라서 git 에 포함하지 않습니다. 노트북을
> 처음 실행하면 자동으로 다운로드/캐시됩니다 (두 번째부터는 로컬 캐시 사용).

## 노트북 요약

| 노트북 | 데이터셋 | 출처 | 데이터 양 | 시간 축 | 플롯 |
|---|---|---|---|---|---|
| sample_01 | Zenodo Equipment | [zenodo:4282611](https://zenodo.org/records/4282611) | equipment1 24 sensor / equipment2 32 sensor × 176 timestamp × 다수 wafer | `date` (timestamp 의 숫자만 추출) | 6 sensor × 한 lot 의 모든 wafer overlay |
| sample_02 | UCI SECOM | [UCI id=179](https://archive.ics.uci.edu/dataset/179/secom) | 1,567 × 592 (전체) | `timestamp` (datetime) | 6 Attribute, fail 빨간 점 |
| sample_03 | NASA PHM 2018 | NASA DASHlink | 41 MB CSV 한 파일 전체 (약 200k rows) | `time` (int) | 3 sensor 별 subplot |
| sample_04 | UCI AI4I 2020 | [UCI id=601](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) | 10,000 × 14 (전체) | `UID` (1~10000, 순차 proxy) | 5 sensor, machine failure 빨간 점 |

## 환경 / 의존성

- Python 3.10+ (테스트 환경: anaconda3 의 Python 3.12)
- pandas, numpy, matplotlib, scikit-learn
- requests
- ucimlrepo (`pip install ucimlrepo`)
- pyarrow 또는 fastparquet (parquet 캐시용)
- matplotlib 한글 표시를 위한 NanumGothic / Malgun Gothic 등 (자동 탐색)

```bash
pip install pandas numpy matplotlib scikit-learn requests ucimlrepo pyarrow
```

## 데이터 캐시 동작

각 sample 노트북의 로드 셀은 다음 패턴으로 동작합니다.

1. 캐시 파일이 있으면 → 디스크에서 즉시 읽기 (네트워크 호출 없음)
2. 캐시 파일이 없으면 → 원본에서 다운로드 → 캐시 저장

예) sample_02:
```python
SECOM_CACHE = SECOM_DIR / "secom.parquet"
if SECOM_CACHE.exists():
    secom_df = pd.read_parquet(SECOM_CACHE)
else:
    secom = fetch_ucirepo(id=179)
    secom_df = secom.data.original.copy()
    secom_df.to_parquet(SECOM_CACHE)
```

PHM 2018 (sample_03) 은 stream 다운로드(`requests.get(stream=True, chunk_size=1MB)`) 로
한 번에 41 MB CSV 를 받고, 그 다음부터는 로컬 CSV 를 바로 읽습니다.

## 한글 폰트

matplotlib 가 한글 라벨을 깨지 않게 표시하기 위해 각 노트북 plot 셀은
`setup_korean_font()` 를 호출합니다. WSL 환경의 NanumGothic
(`/usr/share/fonts/truetype/nanum/NanumGothic.ttf`) 또는 Windows 의
Malgun Gothic (`/mnt/c/Windows/Fonts/malgun.ttf`) 을 자동 탐색해 등록합니다.

## 관련 연구 (Zenodo 4282611 데이터셋)

- Jebril, Pleschberger et al. (2022), [IEEE Access 9695957](https://ieeexplore.ieee.org/document/9695957/) — Autoencoder-Based Multi-Stage Fault Detection
- Choi & Kim (2024), [IEEE Access 10464314](https://ieeexplore.ieee.org/document/10464314/) — Multi-Stage Process Diagnosis Networks
- Alamin et al. (2022), [SMART-IC IEEE 9937011](https://ieeexplore.ieee.org/document/9937011/)
