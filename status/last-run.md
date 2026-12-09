## 다봤니 데이터 갱신 결과

전체 66.1분

| 단계 | 결과 | 새로 받음 | 빈 결과 | 실패 | 최신이라 건너뜀 | 시간(분) |
|---|---|---|---|---|---|---|
| catalog | ⏭ 건너뜀 |  |  |  |  |  |
| wikidata | ❌ 실패 | 1 | 0 | 1 | 0 | 0.6 |
| syoboi | ⏭ 건너뜀 |  |  |  |  |  |
| jawiki | ✅ 성공 | 15 | 8 | 0 | 2713 | 0.4 |
| animethemes | ⏭ 건너뜀 |  |  |  |  |  |
| tmdb | ✅ 성공 | 1980 | 38 | 0 | 4973 | 35.8 |
| anilist | ✅ 성공 | 4 | 1 | 0 | 19173 | 0.4 |
| anilist_people | ✅ 성공 | 1 | 0 | 0 | 0 | 0.0 |
| music | ⏸ 일부 (다음에 이어 받음) | 55 | 298 | 0 | 14453 | 25.6 |
| anitabi | ⏭ 건너뜀 |  |  |  |  |  |
| laftel | ⏭ 건너뜀 |  |  |  |  |  |
| namu_live | ⏭ 건너뜀 |  |  |  |  |  |
| youtube | ⏭ 건너뜀 | 0 | 0 | 0 | 0 | 0.0 |
| kowiki | ✅ 성공 | 0 | 2 | 0 | 3577 | 0.0 |
| thumbhash | ✅ 성공 | 0 | 0 | 0 | 256 | 0.0 |
| namu | ⏭ 건너뜀 |  |  |  |  |  |
| build | ✅ 성공 | 24267 | 0 | 0 | 0 |  |

### 자세한 내용
- **catalog** (⏭ 건너뜀): 1일 주기, 최근 성공 2026-12-08
- **wikidata** (❌ 실패): 출처 오류: JSON이 아닌 응답: https://query.wikidata.org/sparql?format=json&query=SELECT%20%3Fmalp%20%3Fko%20%3Fja%20%3Fen%20%3Fbirth%20%3Fagko%20%3Fagja%20WHERE%20%7B%20%3Fi%20wdt%3AP4084%20%3Fmalp%20.%0A%20OPTIONAL%7B%3Fi%20rdfs%3Alabel%20%3Fko%20FILTER%28lang%28%3Fko%29%3D%22ko%22%29%7D%20OPTIONAL%7B%3Fi%20rdfs%3Alabel%20%3Fja%20FILTER%28lang%28%3Fja%29%3D%22ja%22%29%7D%0A%20OPTIONAL%7B%3Fi%20rdfs%3Alabel%20%3Fen%20FILTER%28lang%28%3Fen%29%3D%22en%22%29%7D%20OPTIONAL%7B%3Fi%20wdt%3AP569%20%3Fbirth%7D%0A%20OPTIONAL%7B%3Fi%20wdt%3AP1416%20%3Fag%20.%20OPTIONAL%7B%3Fag%20rdfs%3Alabel%20%3Fagko%20FILTER%28lang%28%3Fagko%29%3D%22ko%22%29%7D%20OPTIONAL%7B%3Fag%20rdfs%3Alabel%20%3Fagja%20FILTER%28lang%28%3Fagja%29%3D%22ja%22%29%7D%7D%20%7D%20LIMIT%2020000%20OFFSET%200 b'{\n  "head" : {\n    "vars" : [ "malp", "ko", "ja", "en", "birth", "agko", "agja" ]\n  },\n  "results" : {\n    "bindings" : '
  - `people: SchemaError: JSON이 아닌 응답: https://query.wikidata.org/sparql?format=json&query=SELECT%20%3Fmalp%20%3Fko%20%3Fja%20%3Fen%20%3Fbirth%20%3Fagko%20%3Fagja%20WHERE%20%7B%20%3Fi%20`
- **syoboi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **animethemes** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **music** (⏸ 일부 (다음에 이어 받음)): 시간 예산 소진, 다음 실행에서 이어 받음
- **anitabi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **laftel** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **namu_live** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **youtube** (⏭ 건너뜀): YOUTUBE_API_KEY가 설정되지 않음 (PV는 키 없이 AniList 예고편으로 나옴)
- **namu** (⏭ 건너뜀): 25일 주기, 최근 성공 2026-11-21

전체 로그는 이 실행의 첨부 파일(logs)에 있습니다. 출처별 오류 상세는 `<단계>.jsonl`, 출력 전체는 `<단계>.out`을 보세요.
