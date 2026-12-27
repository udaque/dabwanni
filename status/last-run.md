## 다봤니 데이터 갱신 결과

전체 60.4분

| 단계 | 결과 | 새로 받음 | 빈 결과 | 실패 | 최신이라 건너뜀 | 시간(분) |
|---|---|---|---|---|---|---|
| catalog | ✅ 성공 |  |  |  |  |  |
| wikidata | ⏭ 건너뜀 |  |  |  |  |  |
| syoboi | ⏭ 건너뜀 |  |  |  |  |  |
| jawiki | ✅ 성공 | 40 | 70 | 0 | 2635 | 1.8 |
| animethemes | ⏭ 건너뜀 |  |  |  |  |  |
| tmdb | ⏸ 일부 (다음에 이어 받음) | 3322 | 16 | 0 | 477 | 38.4 |
| anilist | ✅ 성공 | 6 | 1 | 0 | 19194 | 0.5 |
| anilist_people | ✅ 성공 | 1 | 0 | 0 | 0 | 0.0 |
| music | ❌ 실패 | 0 | 7 | 1 | 88 | 1.6 |
| anitabi | ⏭ 건너뜀 |  |  |  |  |  |
| laftel | ⏭ 건너뜀 |  |  |  |  |  |
| namu_live | ⏭ 건너뜀 |  |  |  |  |  |
| youtube | ⏭ 건너뜀 | 0 | 0 | 0 | 0 | 0.0 |
| kowiki | ✅ 성공 | 0 | 1291 | 0 | 2317 | 12.8 |
| thumbhash | ✅ 성공 | 1 | 0 | 0 | 255 | 0.0 |
| namu | ⏭ 건너뜀 |  |  |  |  |  |
| build | ✅ 성공 | 24436 | 0 | 0 | 0 |  |
| anilist_season | ✅ 성공 | 12 | 0 | 0 | 0 | 1.2 |

### 자세한 내용
- **wikidata** (⏭ 건너뜀): 7일 주기, 최근 성공 2026-12-24
- **syoboi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **animethemes** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **tmdb** (⏸ 일부 (다음에 이어 받음)): 시간 예산 소진, 다음 실행에서 이어 받음
- **music** (❌ 실패): 출처 오류: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%2229%E6%AD%B3%E7%8B%AC%E8%BA%AB%E4%B8%AD%E5%A0%85%E5%86%92%E9%99%BA%E8%80%85%E3%81%AE%E6%97%A5%E5%B8%B8%22%20AND%20secondarytype%3Asoundtrack 반복 실패: 503 {"error": "The MusicBrainz web server is currently busy. Please try again later."}

  - `a192261: SourceDown: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%2229%E6%AD%B3%E7%8B%AC%E8%BA%AB%E4%B8%AD%E5%A0%85%E5%86%92%E9%99%BA%E8%80%85%`
- **anitabi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **laftel** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **namu_live** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **youtube** (⏭ 건너뜀): YOUTUBE_API_KEY가 설정되지 않음 (PV는 키 없이 AniList 예고편으로 나옴)
- **namu** (⏭ 건너뜀): 25일 주기, 최근 성공 2026-12-16

전체 로그는 이 실행의 첨부 파일(logs)에 있습니다. 출처별 오류 상세는 `<단계>.jsonl`, 출력 전체는 `<단계>.out`을 보세요.
