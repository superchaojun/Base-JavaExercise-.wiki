Java中打印输出数组内容的三种方式：
错误示范：System.out.println(array[i]);
一维数组：int[]=array{1,2,3,4,5}
1. 方式一：for循环；
2. 方式二：for-each循环；
3. 方式三：Arrays类中的toString方法。使用以前要导入包：import java.util.Arrays
          System.out.println(Arrays.toString(array));