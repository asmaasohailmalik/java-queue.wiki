/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */



_**Name asma sohail**_
_**Roll no 06**_
***


package lerningjava;

/**
 *
 * @author Malik
 */
public class queue {
  int []q=new int[10];
 
 int front;
  int rare;
   
 
 // constracter
public queue()
{
   this.front= -1;
   this.rare= -1;
}
//mathod
 public void enQueue (int e){
    if(front == -1)
        front = 0;
    if (rare == 10-1)
    
        System.out.println("overflow");
    
        else
        {
        rare++;
        this.q[rare] = e;
    }
}

public int deque (){
    int num = 0;
    if(front == -1)
    {
    
        System.out.println("queu is empty");
    }
        else
    {
           
                    num = q [front];
                    front++;
                           
                   System.out.println("de queu num is"+num+"\n'");
    }
    
      
           return num ;
                
    }

  
     void display(){
         if(this.front == -1)
             
              System.out.println("queue is empty");
         
       else
    for(int i= front; i < rare ; i++)
        System.out.println(q[i]+"");
        
        
    
     }
     public static void main(String[] args){
         
         queue obj = new queue();
         obj.enQueue(10);
          obj.enQueue(20);
         obj.enQueue(50);
         obj.display();
         obj.deque();
         obj.display();
         
         
         
         
     }
}
