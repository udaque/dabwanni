## 다봤니 데이터 갱신 결과

전체 183.2분

| 단계 | 결과 | 새로 받음 | 빈 결과 | 실패 | 최신이라 건너뜀 | 시간(분) |
|---|---|---|---|---|---|---|
| catalog | ✅ 성공 |  |  |  |  |  |
| wikidata | ⏭ 건너뜀 |  |  |  |  |  |
| syoboi | ⏭ 건너뜀 |  |  |  |  |  |
| jawiki | ✅ 성공 | 0 | 1 | 0 | 2734 | 0.0 |
| animethemes | ⏭ 건너뜀 |  |  |  |  |  |
| tmdb | ✅ 성공 | 18 | 38 | 0 | 6939 | 0.5 |
| anilist | ✅ 성공 | 1726 | 1 | 0 | 17459 | 156.8 |
| anilist_people | ✅ 성공 | 1 | 0 | 0 | 0 | 0.0 |
| music | ❌ 실패 | 16 | 72 | 1 | 9380 | 19.6 |
| anitabi | ⏭ 건너뜀 |  |  |  |  |  |
| laftel | ⏭ 건너뜀 |  |  |  |  |  |
| namu_live | ⏭ 건너뜀 |  |  |  |  |  |
| youtube | ⏭ 건너뜀 | 0 | 0 | 0 | 0 | 0.0 |
| kowiki | ✅ 성공 | 0 | 1 | 0 | 3588 | 0.0 |
| thumbhash | ✅ 성공 | 1 | 0 | 0 | 255 | 0.0 |
| namu | ⏭ 건너뜀 |  |  |  |  |  |
| build | ✅ 성공 | 24293 | 0 | 0 | 0 |  |
| anilist_season | ✅ 성공 | 12 | 0 | 0 | 0 | 1.1 |

### 자세한 내용
- **wikidata** (⏭ 건너뜀): 7일 주기, 최근 성공 2026-12-10
- **syoboi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **animethemes** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **music** (❌ 실패): 출처 오류: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22%E3%83%A1%E3%83%80%E3%83%AA%E3%82%B9%E3%83%88%22%20AND%20%28%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%82%BD%E3%83%B3%E3%82%B0%20OR%20%22character%20song%22%20OR%20%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%BD%E3%83%B3%29 반복 실패: 503 {"error": "The MusicBrainz web server is currently busy. Please try again later."}

  - `a189275: SourceDown: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22%E3%83%A1%E3%83%80%E3%83%AA%E3%82%B9%E3%83%88%22%20AND%20%28%E3%82%AD%E3%83`
- **anitabi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **laftel** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **namu_live** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **youtube** (⏭ 건너뜀): YOUTUBE_API_KEY가 설정되지 않음 (PV는 키 없이 AniList 예고편으로 나옴)
- **namu** (⏭ 건너뜀): 25일 주기, 최근 성공 2026-11-21

전체 로그는 이 실행의 첨부 파일(logs)에 있습니다. 출처별 오류 상세는 `<단계>.jsonl`, 출력 전체는 `<단계>.out`을 보세요.
