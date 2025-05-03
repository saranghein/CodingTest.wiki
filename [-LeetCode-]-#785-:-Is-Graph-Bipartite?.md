:link: [Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/description/)

## 문제 설명

n개의 노드로 이루어진 무방향 그래프가 있습니다. 각 노드는 `0`부터 `n - 1`까지 번호가 매겨져 있습니다. 
이 그래프는 2차원 배열 graph로 주어지며, `graph[u]`는 노드 `u`와 인접한 노드들의 배열입니다. 
`graph[u]`에 있는 각 노드 `v`에 대해, 노드 `u`와 노드 `v` 사이에 무방향 간선이 존재합니다.

그래프는 다음과 같은 특성을 가집니다:
- **자기 자신과 연결된 간선(self-edge)** 은 없습니다. (`graph[u]`에는 `u`가 포함되지 않습니다.)

- 중복 간선은 없습니다. (`graph[u]`에는 중복된 값이 없습니다.)

- 만약 `v`가 `graph[u]`에 있다면, `u`도 `graph[v]`에 반드시 포함되어 있습니다. (즉, 무방향 그래프입니다.)

- 그래프는 연결되어 있지 않을 수 있습니다. 즉, 어떤 두 노드 `u`와 `v` 사이에 경로가 존재하지 않을 수도 있습니다.

- 그래프가 **이분 그래프(bipartite)** 란, 노드들을 두 개의 독립적인 집합 A와 B로 나눌 수 있어서, 모든 간선은 A에 속한 노드와 B에 속한 노드를 연결할 때를 말합니다.

- 이 그래프가 이분 그래프라면 true를, 아니라면 false를 반환하세요.
<br>

**Example 1:**

![17462586363371220873718181673628](https://github.com/user-attachments/assets/08e5bcb9-1e1f-4323-93c9-bff3621af219)

- Input: graph = `[[1,2,3],[0,2],[0,1,3],[0,2]]`
- Output: false

<br>

**Example 2:**

![17462586611436516712418021295143](https://github.com/user-attachments/assets/e3e61bad-5bbb-450f-8044-d1afdb9e35c4)

- Input: graph = `[[1,3],[0,2],[1,3],[0,2]]`
- Output: true

## 문제 풀이
- `color[i]` = 0 → 아직 색칠 안 함

- `color[i]` = 1 → 색 A

- `color[i]` = -1 → 색 B

1. 하나의 노드에 색을 칠하면, 인접 노드는 반대 색으로 칠함

2. 만약 인접한 두 노드가 같은 색이라면 → 이분 그래프 아님 → false 리턴

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    
    public boolean isBipartite(int[][] graph) {
        // biparite graph :  노드를 두 집합 A와 B로 나눠서 모든 간선이 A와 B 사이에만 존재하도록 해야 함
        // 예제1, 노드 1에 색A 칠함, 인접한 2,3노드에 색B 칠함, 인접한 4 노드에 색A 칠함
        // graph : i 번들 노드가 인접해 있는 노드

        int n = graph.length;
        int[] color = new int[n];  // 0: 미방문, 1: A, -1: B

        for (int i = 0; i < n; i++) {
            if (color[i] != 0) continue;  // 이미 색칠됨

            Deque<Integer> queue = new ArrayDeque<>();
            queue.offer(i);
            color[i] = 1;  // 시작 노드에 색 1을 칠함

            while (!queue.isEmpty()) {
                int node = queue.poll();
                for (int neighbor : graph[node]) {
                    // 이웃노드에 방문하지 않았다면 
                    if (color[neighbor] == 0) {
                        // 이웃 노드에 반대 색 칠함
                        color[neighbor] = -color[node];
                        queue.offer(neighbor);
                    } 
                    // 이웃 노드가 같은 색이라면 → 이분 그래프 아님
                    else if (color[neighbor] == color[node]) {
                        return false;
                    }
                }
            }
        }
        return true;
    }
}
```

![Screenshot_20250503_165522_Whale](https://github.com/user-attachments/assets/506c74f8-f077-4208-aa09-e002dfbf6615)


