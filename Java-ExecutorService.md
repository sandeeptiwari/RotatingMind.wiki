### Java ExecutorService :
 
In java it is quite challenging to handling thread in efficient manner. Let's see a basic scenario for creating and handling thread in Java.

### Problem Statement : 
Let's say we have to run 100 independent task. Surely you will think about thread. And will start something like this:

    public class TaskRunner {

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
    }}

Yah! that's ok but think waht's going on here, you have created 100 new thread for each task, In java each java thread corresponds to individual OS's thread.

Suppose your requirement is to run 1000 asynchronous task, We have to create 1000 new thread. oops...
Since creating new thread in java is quite expensive task. So what happen in our case. Performance will go down.That's not ok.

