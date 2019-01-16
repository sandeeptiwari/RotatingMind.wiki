### Java ExecutorService :
 
In java it is quite challenging to handling thread in efficient manner. Let's see a basic scenario for creating and handling thread in Java.

### Problem Statement : 
Let's say we have to do 100 independent task. Surely you will think about thread. And will start something like this:


public class TaskRunner {
    ThreadLocal<Integer> threadLocalValue = new ThreadLocal<>();
    public static void main(String... args) {

       new TaskRunner().createTask();

    }

    public  void createTask(){
        for (int i = 0; i < 100; i++) {

            Thread thread = new Thread(()->{

                System.out.println("Task Done By "+Thread.currentThread().getName());
            });
            thread.start();
        }
    }
}



