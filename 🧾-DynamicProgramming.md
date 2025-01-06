- DP 문제가 성립할 조건
    1. 최적 부분 구조(Optimal Substructure)
        - 상위 문제를 하위 문제로 나눌 수 있으며 하위 문제의 답을 모아서 상위 문제를 해결할 수 있다.
    2. 중복되는 부분 문제(Overlapping Subproblem)
        - 동일한 작은 문제를 반복적으로 해결해야 한다.
- 이미 계산된 결과(하위 문제)는 별도의 메모리 영역에 저장하여 다시 계산하지 않도록 설계함
- Top down, Bottom up 방식

### Top down(하향식)

- **상위 문제**를 해결하기 위해서 하위 문제를 재귀적으로 호출하여  하위 문제를 해결함으로써 상위 문제를 해결하는 방식
- 하위 문제를 저장해 놓기 위해 **Memoization**이 사용
    - 한 번 계산한 결과를 메모리 공간에 메모하는 기법
    - 모든 부분 문제가 한 번씩만 계산된다고 보장할 수 있기 때문에 함수 호출 횟수가 엄청나게 감소함

```java
public class Topdown {
	static int[] dp;
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		int n = sc.nextInt();
		dp  = new int[n+1];
		System.out.println(fibo(n));
		
	}
	
    // Top-down
	static int fibo(int x) {
		if( x ==1 || x==2) return 1;
		if(dp[x] != 0) return dp[x];
		dp[x] = fibo(x-1) + fibo(x-2);
		return dp[x];
	}
}
```

### Bottom Up(상향식)

- **하위에서부터** 문제를 해결해나가면서 먼저 계산했던 문제들의 값을 활용해서 상위 문제를 해결해나가는 방식
- DP의 전형적인 형태는 Bottom-up
- 문제 결과 값 저장용 리스트는 DP 테이블
- 반복문을 사용해서 구현

```java
public class Bottomup {

	static int[] dp;
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		int n = sc.nextInt();
		dp  = new int[n+1];
		
		System.out.println(fibo(n));
	}
	
    // Bottom-up
	static int fibo(int x) {
		dp[1] =1;
		dp[2] =1;
		for(int i=3; i<x+1; i++) {
			dp[i] = dp[i-1] + dp[i-2];
		}
		return dp[x];
	}
}
```

### Dynamic Programming(동적계획법) vs **Divide and Conquer(분할정복)**

- 공통점
    - 최적부분구조를 가질때
    - 작은 부분으로 나누어 해결
- 차이점
    - 하위 문제가 독립적이지 않고 **중복**이 되는 경우에는 **DP의 방식**이 분할정복보다는 더 나은 시간복잡도
    - 분할정복에서는 동일한 하위 문제는 각각 독립적으로 구성되어 있기 때문에 반복적으로 계산이 되지 않기 때문

![https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbPMnE0%2FbtrhVtyolJi%2FEdU4PSE8KnLs0m8BDuHfq0%2Fimg.png](https://github.com/user-attachments/assets/6cb3bbab-d663-4d14-a59a-0bc244a6e920)

* [[ [ 프로그래머스 ] #12900 : 2 x n 타일링 |[ 프로그래머스 ] #12900 : 2 x n 타일링 ]]<br>
* [[ [ 프로그래머스 ] #12902 : 3 x n 타일링 |[ 프로그래머스 ] #12902 : 3 x n 타일링 ]]<br>
* [[ [ 프로그래머스 ] #12905 : 가장 큰 정사각형 찾기 |[ 프로그래머스 ] #12905 : 가장 큰 정사각형 찾기 ]]<br>
- [N으로 표현](https://school.programmers.co.kr/learn/courses/30/lessons/42895)
* [[ [ 프로그래머스 ] #42898 : 등굣길 |[ 프로그래머스 ] #42898 : 등굣길 ]]<br>
- [정수삼각형](https://school.programmers.co.kr/learn/courses/30/lessons/43105)