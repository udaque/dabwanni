## 다봤니 데이터 갱신 결과

전체 11.2분

| 단계 | 결과 | 새로 받음 | 빈 결과 | 실패 | 최신이라 건너뜀 | 시간(분) |
|---|---|---|---|---|---|---|
| catalog | ⏭ 건너뜀 |  |  |  |  |  |
| wikidata | ✅ 성공 | 3 | 0 | 0 | 0 | 0.4 |
| syoboi | ⏭ 건너뜀 |  |  |  |  |  |
| jawiki | ✅ 성공 | 9 | 18 | 0 | 2717 | 0.5 |
| animethemes | ⏭ 건너뜀 |  |  |  |  |  |
| tmdb | ✅ 성공 | 251 | 38 | 0 | 6714 | 5.1 |
| anilist | ✅ 성공 | 0 | 1 | 0 | 19194 | 0.2 |
| anilist_people | ✅ 성공 | 0 | 0 | 0 | 0 | 0.0 |
| music | ❌ 실패 | 0 | 6 | 1 | 12 | 1.4 |
| anitabi | ⏭ 건너뜀 |  |  |  |  |  |
| laftel | ⏭ 건너뜀 |  |  |  |  |  |
| namu_live | ⏭ 건너뜀 |  |  |  |  |  |
| youtube | ⏭ 건너뜀 | 0 | 0 | 0 | 0 | 0.0 |
| kowiki | ✅ 성공 | 0 | 0 | 0 | 3600 | 0.0 |
| thumbhash | ✅ 성공 | 0 | 0 | 0 | 256 | 0.0 |
| namu | ⏭ 건너뜀 |  |  |  |  |  |
| build | ✅ 성공 | 24430 | 0 | 0 | 0 |  |

### 자세한 내용
- **catalog** (⏭ 건너뜀): 1일 주기, 최근 성공 2026-12-23
- **syoboi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **animethemes** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **music** (❌ 실패): 출처 오류: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22%23%E7%A5%9E%E5%A5%88%E5%B7%9D%E3%81%AB%E4%BD%8F%E3%82%93%E3%81%A7%E3%82%8B%E3%82%A8%E3%83%AB%E3%83%95%22%20AND%20%28%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E3%82%BD%E3%83%B3%E3%82%B0%20OR%20%22character%20song%22%20OR%20%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%BD%E3%83%B3%29 반복 실패: 503 {"error": "The MusicBrainz web server is currently busy. Please try again later."}

  - `a199005: SourceDown: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22%23%E7%A5%9E%E5%A5%88%E5%B7%9D%E3%81%AB%E4%BD%8F%E3%82%93%E3%81%A7%E3%82%8B`
- **anitabi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **laftel** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **namu_live** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **youtube** (⏭ 건너뜀): YOUTUBE_API_KEY가 설정되지 않음 (PV는 키 없이 AniList 예고편으로 나옴)
- **namu** (⏭ 건너뜀): 25일 주기, 최근 성공 2026-12-16

전체 로그는 이 실행의 첨부 파일(logs)에 있습니다. 출처별 오류 상세는 `<단계>.jsonl`, 출력 전체는 `<단계>.out`을 보세요.
