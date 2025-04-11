```java
import java.util.LinkedList;
import java.util.Queue;
public class Java15 {
    public static void main(String[] args) {
        solution(5,2);
    }
    public static void solution(int N, int K) {
        Queue<Integer>queue = new LinkedList<Integer>();
        for(int i=1;i<=N;i++) {
            queue.add(i);
        }
        while(queue.size()!=1) {
            for(int j=0;j<K-1;j++) {
                queue.add(queue.poll());
            }
            queue.poll();
        }
        System.out.println(queue.poll());
    }
}
```
