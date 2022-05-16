## UseCase

Dashboard Server 제공 기능 요약

1.  일반 조회용 API

    - 메인 화면에서 보여 줄 데이터 반환 (history data)
    - ES로부터 history 데이터 조회
    - 페이징만 제공

2.  키워드 목록 조회용 API

    - 키워드 목록 데이터 반환 (history data + solution / resolved status)
    - ES 및 MySQL DB로부터 데이터 조회
    - 정렬: 시간 순, 사전 순, url 갯수 순
    - 필터: resolved 처리 여부
    - 페이징: O

3.  키워드 별 URL 목록 조회용 API (url data)

    - 키워드에 해당되는 URL 목록 데이터 반환
    - ES로부터 특정 keyword URL 데이터 조회
    - 정렬: 자동 최신 순
    - 페이징: O

    아래 API 들은 키워드 목록 페이지에서 depth 추가

    3-1 Solution URL API

        - 특정 URL을 선택해서 solution URL 처리
        - 자동으로 resolved 처리까지 수행
        - MySQL DB에 resolved keyword 정보 저장
        - MySQL DB에 solution URL 정보 저장

    3-2. Resolved Keyword API

        - 특정 키워드를 resolved 처리
        - MySQL DB에 resolved keyword 정보 저장
