 Postfix Expression
Evaluation using
Stack
Calculator Operation
Expression: 23+5*
(Postfix form of (2+3)*5)
PROGRAM
#include <stdio.h>
#include <ctype.h>
Int stack[20];
Int top = -1;
Void push(int x){
Stack[++top] = x;
}
Int pop(){
Return stack[top--];
}
Int main(){
Char exp[] = “23+5*”;
Int I,a,b;
For(i=0; exp[i]!=’\0’; i++){
If(isdigit(exp[i])){
Push(exp[i]-‘0’);
}
Else{
B = pop();
A = pop();
If(exp[i]==’+’)
push(a+b);
If(exp[i]==’*’)
push(a*b);
}
}
Printf(“Postfix Expression:
23+5*\n”);
Printf(“Result = %d”,
pop());
Return 0;
}
OUTPUT
Postfix Expression: 23+5*
Result = 25
