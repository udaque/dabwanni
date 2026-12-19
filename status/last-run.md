## 다봤니 데이터 갱신 결과

전체 17.4분

| 단계 | 결과 | 새로 받음 | 빈 결과 | 실패 | 최신이라 건너뜀 | 시간(분) |
|---|---|---|---|---|---|---|
| catalog | ⏭ 건너뜀 |  |  |  |  |  |
| wikidata | ⏭ 건너뜀 |  |  |  |  |  |
| syoboi | ⏭ 건너뜀 |  |  |  |  |  |
| jawiki | ✅ 성공 | 0 | 1 | 0 | 2735 | 0.0 |
| animethemes | ⏭ 건너뜀 |  |  |  |  |  |
| tmdb | ✅ 성공 | 10 | 38 | 0 | 6954 | 0.5 |
| anilist | ✅ 성공 | 63 | 1 | 0 | 19125 | 10.5 |
| anilist_people | ✅ 성공 | 0 | 0 | 0 | 0 | 0.0 |
| music | ❌ 실패 | 1 | 17 | 1 | 15162 | 3.5 |
| anitabi | ⏭ 건너뜀 |  |  |  |  |  |
| laftel | ⏭ 건너뜀 |  |  |  |  |  |
| namu_live | ⏭ 건너뜀 |  |  |  |  |  |
| youtube | ⏭ 건너뜀 | 0 | 0 | 0 | 0 | 0.0 |
| kowiki | ✅ 성공 | 0 | 0 | 0 | 3593 | 0.0 |
| thumbhash | ✅ 성공 | 0 | 0 | 0 | 256 | 0.0 |
| namu | ⏭ 건너뜀 |  |  |  |  |  |
| build | ✅ 성공 | 24424 | 0 | 0 | 0 |  |

### 자세한 내용
- **catalog** (⏭ 건너뜀): 1일 주기, 최근 성공 2026-12-18
- **wikidata** (⏭ 건너뜀): 7일 주기, 최근 성공 2026-12-17
- **syoboi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **animethemes** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **music** (❌ 실패): 출처 오류: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22The%20North%20Face%20Japan%3A%20AiryString%22%20AND%20secondarytype%3Asoundtrack 반복 실패: 503 {"error": "The MusicBrainz web server is currently busy. Please try again later."}

  - `an_the-north-face-japan-airystring: SourceDown: https://musicbrainz.org/ws/2/release-group?fmt=json&limit=25&query=releasegroup%3A%22The%20North%20Face%20Japan%3A%20AiryString%22%20AND%20secondarytype%3Asound`
- **anitabi** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **laftel** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **namu_live** (⏭ 건너뜀): 집 PC에서 따로 실행 (home_syoboi.sh)
- **youtube** (⏭ 건너뜀): YOUTUBE_API_KEY가 설정되지 않음 (PV는 키 없이 AniList 예고편으로 나옴)
- **namu** (⏭ 건너뜀): 25일 주기, 최근 성공 2026-12-16

전체 로그는 이 실행의 첨부 파일(logs)에 있습니다. 출처별 오류 상세는 `<단계>.jsonl`, 출력 전체는 `<단계>.out`을 보세요.
