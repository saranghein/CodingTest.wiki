```mysql
WITH RECURSIVE cte_count 
AS ( 
    -- [Non-Recursive 문장]
    -- 첫번째 루프에서만 실행, 반드시 필요
    SELECT 1 AS n
    UNION ALL -- 반드시 UNION 사용

    -- [Recursive 문장]
    -- 읽어 올 때마다 행의 위치가 기억됨, 다음 반복에 다음 행으로 이동
    SELECT n + 1 AS num 
    FROM cte_count -- 바깥의 가상의 테이블의 참조가 반드시 필요

    WHERE n < 3 -- 반드시 종료 조건 필요
)

SELECT * FROM test;
```

```
// 결과
n
1
2
3
```
* [[ [ 프로그래머스 ] #59413 : 입양 시각 구하기(2) | [ 프로그래머스 ] #59413: 입양 시각 구하기(2) ]]<br>
