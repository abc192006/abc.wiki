2. Develop a stack class to hold a maximum of 10 integers with suitable methods. Develop a JAVA
main method to illustrate Stack operations.
class Stack {
int[] stck = new int[10];
int tos;
// Initialize top-of-stack
Stack() {
tos = -1;
}
// Push an item onto the stack
void push(int item) {
if (tos == 9)
System.out.println(&quot;Stack is full.&quot;);
else
stck[++tos] = item;
}
int pop() {
if (tos &lt; 0) {
System.out.println(&quot;Stack underflow.&quot;);
return 0;
} else
return stck[tos--];
}
}
class Demo
{
public static void main(String[] args)
{
Stack st=new Stack();
for(int i=0;i&lt;10;i++)
{
st.push(i);
}
for(int i=0;i&lt;10;i++)
{
int x=st.pop();
System.out.println(x);
}
}
}