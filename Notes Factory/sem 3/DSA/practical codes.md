## stack
```c
#include<stdio.h>
#include<conio.h>

int stack[10], top = -1;

void peep(){
if(top ==-1){printf("empty stack");}
else{printf("top element is %d",stack[top]);}
}


void pop(){
if(top ==-1){printf("empty stack");}
else{printf("element removed is %d",stack[top]); top--;}
}

void push(int value){
top++; stack[top] = value; peep();
}

void display(){
if(top ==-1){printf("empty stack");}
else{printf("elements of stack are:"); for(int i = top; i >= 0; i--) { printf("%d\n",stack[i]);}}
}

void main(){
int choice, value;
while(1){
printf("1=push,2=pop,3=display,4=exit");
scanf("%d",&choice);

switch(choice){
case 1: printf("enter element to be pushed:"); scanf("%d",&value); push(value); break;
case 2: pop(); break;
case 3: display(); break;
case 4: printf("exit"); getch(); return;
default: printf("invalid");
}
}
}

```
***

## queue (basic)

```c
#include<stdio.h>
#include<conio.h>

int q[10], front = -1, rear = -1, value , choice, i , n;

void deletei(){
 if(front == -1)
 {
   printf("empty q");
 }
  else{
    printf("element to be deleted is %d",q[front]);
    front++;
    if(front > rear)
    {
      front = -1; rear = -1;
    }
  }
}

void insert()
{
  if(rear >= n -1){
    printf("overrflow");
  }
  else{
    printf("enter element to be added");
    scanf("%d",&value);
    rear++;
    q[rear]=value;
    if(front == -1)
    { front = 0;}
  }
}

void display(){
  if(front == -1){
    printf("underflow");
  }else{
    printf("element in q are:");
    for(int i = front; i <= rear; i++){
      printf("%d\n",q[i]);
    }
  }
}

void main(){
  printf("size of q is (max 10)");
  scanf("%d",&n);
  while(1){
    printf("1=enqueue,2=dequeue,3=display,4=exit");
    scanf("%d",&choice);
    switch(choice){
      case 1: insert(); break;
      case 2: deletei(); break;
      case 3: display(); break;
      case 4: printf("exit"); getch(); return;
      default: printf("invalid");
    }
  }
}
```
***

## dequeue


***

```c
#include<stdio.h>
#include<conio.h>

#define MAX 10
int deque[MAX];
int left = -1, right = -1;
void insert_left()
{
  int x;
  if(left == (right + 1) % MAX){
    printf("overflow"); return;
  }
  printf("enter element to be inserted:");
  scanf("%d",&x);
  if(left == -1){
    left = right = 0;
  }else{
    left--;
    if(left < 0){
      left = MAX -1;
    }
  } deque[left] = x;
} 

void insert_right()
{
  int x;
  if(left == (right + 1) % MAX){
    printf("overflow"); return;
  }
  printf("enter element to be inserted:");
  scanf("%d",&x);
  if(left == -1){
    left = right = 0;
  }else{
    right++;
    if(right == MAX){
      right = 0;
    }
  } deque[right] = x;
} 

void delete_left()
{
  if(left ==-1){
    printf("underflow"); return;
  }
printf("deleted element is %d",deque[left]);
  if(left == right){
    left = right = -1;
  }else{
    left++;
    if(left == MAX){
      left = 0;
    }
  } 
} 

void delete_right()
{
  if(left == -1){
    printf("underflow"); return;
  }
printf("deleted element is %d",deque[right]);
  if(left == right){
    left = right = -1;
  }else{
    right--;
    if(right < 0){
      right = MAX -1;
    }
  } 
} 


void display(){
int i;
  if(left == -1){
    printf("underflow"); return;
  }
  i = left;
  while(i != right){
  printf("%d",deque[i]);
    i++;
    if(i == MAX)
    {
      i = 0;
    }
  }
  printf("%d",deque[right]);
}


int main()
{
  int choice,option;
  printf("1=input restrict,2= output restricted");
  scanf("%d",&choice);

  while(1){
    printf("insert right 1");
    if(choice == 2){ printf("insert left 2");}
    printf("delete left 3");
    if(choice == 1){printf("delete right 4");}
    printf("5=display,6=exit");
    printf("enter option:"); scanf("%d",&option);

    if(option == 1){insert_right();}
    else if(option == 2 && choice == 2){insert_left();}
    else if(option==3){delete_left();}
    else if(option==4 && choice == 1){delete_right();}
    else if(option == 5){display();}
    else if(option == 6){printf("exited"); return 0;}
    else {printf("invalid");}
  } 
}
```
***
## binary search

```c
#include<stdio.h>
#include<conio.h>

void main()
{
    int arr[100], n, i, key;
    int low, high, mid;

    printf("enter number of elements:");
    scanf("%d",&n);

    printf("enter elements in ascending order:");
    for(i = 0; i < n; i++)
    {
        scanf("%d",&arr[i]);
    }

    printf("enter element to search:");
    scanf("%d",&key);

    low = 0;
    high = n-1;

    while(low <= high)
    {
        mid = (low + high)/2;

        if(arr[mid] == key)
        {
            printf("element found at position %d",mid+1);
            return;
        }
        else if(key < arr[mid])
        {
            high = mid-1;
        }
        else
        {
            low = mid+1;
        }
    }

    printf("element not found");
    getch();
}
```

***
## bubble sort
```c
#include<stdio.h>
#include<conio.h>

void main()
{
    int arr[100], n, i, j, temp;

    printf("enter number of elements:");
    scanf("%d",&n);

    printf("enter array elements:");
    for(i=0; i<n; i++)
    {
        scanf("%d",&arr[i]);
    }

    for(i=0; i<n-1; i++)
    {
        for(j=0; j<n-i-1; j++)
        {
            if(arr[j] > arr[j+1])
            {
                temp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = temp;
            }
        }
    }

    printf("sorted array:");
    for(i=0; i<n; i++)
    {
        printf("%d ",arr[i]);
    }

    getch();
}


```

## selection sort
```c
#include<stdio.h>
#include<conio.h>

void main()
{
    int arr[100], n, i, j, min, temp;

    printf("enter number of elements:");
    scanf("%d",&n);

    printf("enter array elements:");
    for(i=0; i<n; i++)
    {
        scanf("%d",&arr[i]);
    }

    for(i=0; i<n-1; i++)
    {
        min = i;

        for(j=i+1; j<n; j++)
        {
            if(arr[j] < arr[min])
            {
                min = j;
            }
        }

        temp = arr[i];
        arr[i] = arr[min];
        arr[min] = temp;
    }

    printf("sorted array:");
    for(i=0; i<n; i++)
    {
        printf("%d ",arr[i]);
    }

    getch();
}


```

***

# PROGRAMS I AM SKIPPING

### singly linked list
```c
#include<stdio.h>
#include<stdlib.h>

struct node{
    int data;
    struct node *next;
};

struct node *head = NULL;

void insert_beginning(){
    struct node *newnode;
    newnode = (struct node*)malloc(sizeof(struct node));

    printf("enter value:");
    scanf("%d",&newnode->data);

    newnode->next = head;
    head = newnode;
}

void insert_end(){
    struct node *newnode, *temp;
    newnode = (struct node*)malloc(sizeof(struct node));

    printf("enter value:");
    scanf("%d",&newnode->data);

    newnode->next = NULL;

    if(head == NULL){
        head = newnode;
    }
    else{
        temp = head;
        while(temp->next != NULL){
            temp = temp->next;
        }
        temp->next = newnode;
    }
}

void insert_middle(){
    struct node *newnode, *temp;
    int pos, i;

    newnode = (struct node*)malloc(sizeof(struct node));

    printf("enter position:");
    scanf("%d",&pos);

    printf("enter value:");
    scanf("%d",&newnode->data);

    temp = head;

    for(i = 1; i < pos-1 && temp != NULL; i++){
        temp = temp->next;
    }

    if(temp == NULL){
        printf("invalid position");
        free(newnode);
        return;
    }

    newnode->next = temp->next;
    temp->next = newnode;
}

void display(){
    struct node *temp;

    if(head == NULL){
        printf("list is empty");
        return;
    }

    temp = head;

    while(temp != NULL){
        printf("%d -> ",temp->data);
        temp = temp->next;
    }

    printf("NULL");
}

int main(){
    int choice;

    while(1){
        printf("\n1. insert beginning");
        printf("\n2. insert middle");
        printf("\n3. insert end");
        printf("\n4. display");
        printf("\n5. exit");

        printf("\nenter choice:");
        scanf("%d",&choice);

        switch(choice){
            case 1: insert_beginning(); break;
            case 2: insert_middle(); break;
            case 3: insert_end(); break;
            case 4: display(); break;
            case 5: return 0;
            default: printf("invalid choice");
        }
    }
}


```

## insertion sort
```c
#include<stdio.h>
#include<conio.h>

void main()
{
    int arr[100], n, i, j, key;

    printf("enter number of elements:");
    scanf("%d",&n);

    printf("enter array elements:");
    for(i=0; i<n; i++)
    {
        scanf("%d",&arr[i]);
    }

    for(i=1; i<n; i++)
    {
        key = arr[i];
        j = i-1;

        while(j>=0 && arr[j]>key)
        {
            arr[j+1] = arr[j];
            j--;
        }

        arr[j+1] = key;
    }

    printf("sorted array:");
    for(i=0; i<n; i++)
    {
        printf("%d ",arr[i]);
    }

    getch();
}


```

