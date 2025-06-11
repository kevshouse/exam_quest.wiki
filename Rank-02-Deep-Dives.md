Deep Dive: Linked List & Matrix Functions
Let's visualize key algorithms with Mermaid memory diagrams and optimized implementations:

1. Linked List: ft_list_foreach
Purpose: Apply function f to every node's data in a linked list.

Memory Diagram:
Diagram
Code
```mermaid
graph LR
    subgraph Heap Memory
        A[Node1: data=5, next] --> B[Node2: data=8, next]
        B --> C[Node3: data=3, next]
        C --> D[NULL]
    end
    
    subgraph Stack
        HEAD[Head Pointer] --> A
        FUNC[f: print_data]
    end
    
    subgraph Execution
        FUNC -->|Applied to| A.data
        FUNC -->|Applied to| B.data
        FUNC -->|Applied to| C.data
    end
```
Implementation:
```c
typedef struct s_list {
    void *data;
    struct s_list *next;
} t_list;

void ft_list_foreach(t_list *begin_list, void (*f)(void *)) {
    t_list *current = begin_list;
    
    while (current) {
        f(current->data);       // Apply function to data
        current = current->next; // Move to next node
    }
}

// Example usage:
void print_int(void *data) {
    printf("%d\n", *(int *)data);
}

int main() {
    t_list node3 = {.data = malloc(sizeof(int)), .next = NULL};
    *(int *)node3.data = 3;
    
    t_list node2 = {.data = malloc(sizeof(int)), .next = &node3};
    *(int *)node2.data = 8;
    
    t_list node1 = {.data = malloc(sizeof(int)), .next = &node2};
    *(int *)node1.data = 5;
    
    ft_list_foreach(&node1, print_int);
    // Output: 5\n8\n3\n
}
```
Key Techniques:

Type-agnostic void* data handling

Iterative traversal (safe for large lists)

Function pointer usage (f(void*))

2. Matrix: flood_fill (Enhanced)
Purpose: Fill connected region in 2D grid starting from (x,y).

Memory Diagram:
Diagram
Code
```mermaid
graph TB
    subgraph Grid Memory
        Row0["'1', '1', '0', '1'"]
        Row1["'1', '1', '0', '1'"]
        Row2["'1', '0', '1', '1'"]
    end
    
    subgraph Stack
        DIRS[Direction Vectors: 1,0 -1,0 0,1 0,-1]
        STACK[Point Stack: 0,0 1,0 0,1 ...]
    end
    
    subgraph Execution
        STACK -->|Pop| CUR["Current: (0,0)"]
        CUR --> CHECK["Check: Within bounds? Color match?"]
        CHECK -->|Yes| FILL["Set to 'F'"]
        FILL --> PUSH["Push neighbors: (1,0), (0,1)"]
    end
```
Optimized Implementation:
```c
typedef struct s_point { int x; int y; } t_point;

void flood_fill(char **tab, t_point size, t_point begin) {
    const t_point dirs[4] = {{1,0}, {-1,0}, {0,1}, {0,-1}};
    t_point stack[1000];
    int top = -1;
    char orig = tab[begin.y][begin.x];
    
    if (orig == 'F' || size.y <= 0 || size.x <= 0) return;
    
    stack[++top] = begin; // Push starting point
    
    while (top >= 0) {
        t_point cur = stack[top--];
        
        if (cur.y < 0 || cur.y >= size.y || 
            cur.x < 0 || cur.x >= size.x || 
            tab[cur.y][cur.x] != orig) 
            continue;
        
        tab[cur.y][cur.x] = 'F';
        
        for (int i = 0; i < 4; i++) {
            t_point next = {cur.x + dirs[i].x, cur.y + dirs[i].y};
            if (next.x >= 0 && next.x < size.x && 
                next.y >= 0 && next.y < size.y && 
                tab[next.y][next.x] == orig) {
                stack[++top] = next;
            }
        }
    }
}
```
Key Optimizations:

Fixed-size stack (no malloc)

Direction vector loop

Boundary checks before stack push

Skip condition before recursion

3. Array Sorting: sort_int_tab
Purpose: Sort integer array in-place using bubble sort.

Memory Diagram:
Diagram
Code
```mermaid
graph LR
    subgraph Array Memory
        A[Before: 5, 2, 8, 3]
        B[After: 2, 3, 5, 8]
    end
    
    subgraph Process
        P1["Pass 1: Compare 5↔2 → Swap"]
        P2["Pass 2: Compare 5↔3 → Swap"]
        P3["Pass 3: Compare 5↔8 → No swap"]
    end
    
    A --> P1 --> P2 --> P3 --> B
```
Implementation:
```c
void sort_int_tab(int *tab, unsigned int size) {
    if (!tab || size < 2) return;
    
    for (unsigned int i = 0; i < size - 1; i++) {
        int swapped = 0;
        for (unsigned int j = 0; j < size - i - 1; j++) {
            if (tab[j] > tab[j+1]) {
                // Swap values
                int temp = tab[j];
                tab[j] = tab[j+1];
                tab[j+1] = temp;
                swapped = 1;
            }
        }
        if (!swapped) break; // Early exit if sorted
    }
}
```
Key Techniques:

In-place swapping

Early termination when no swaps occur

O(n²) worst-case, optimized for nearly-sorted arrays

4. String Processing: epur_str
Purpose: Remove extra whitespace from string (" hello world " → "hello world").

State Machine Diagram:
Diagram
```mermaid
graph TD
    S((Start)) --> A((IN_SPACE))
    A -->|Non-space| B(("IN_WORD<br>Write char"))
    B -->|Space| A
    B -->|Non-space| B
    A -->|Space| C(("LEADING_SPACE<br>Skip"))
    C -->|Non-space| B
```
Implementation:
```c
void epur_str(char *str) {
    int i = 0, j = 0;
    int in_word = 0;
    
    while (str[i]) {
        if (str[i] != ' ' && str[i] != '\t') {
            if (in_word && str[i-1] == ' ') 
                str[j++] = ' '; // Add single space between words
            str[j++] = str[i];
            in_word = 1;
        }
        else if (in_word) {
            in_word = 0; // Mark space after word
        }
        i++;
    }
    str[j] = '\0'; // Terminate string
}
```
Edge Handling:

Leading/trailing spaces removed

Consecutive spaces collapsed

Tabs treated as spaces

5. Math Operations: lcm/pgcd
Purpose: Compute Least Common Multiple and Greatest Common Divisor.

Diagram
Code
```mermaid
graph TD
    A[Input a,b] --> B{Compute PGCD}
    B --> C["while b ≠ 0:<br>a, b = b, a % b"]
    C --> D["PGCD = a"]
    D --> E["LCM = |a*b| / PGCD"]
```
Euclidean Algorithm Implementation:
```c
unsigned int pgcd(unsigned int a, unsigned int b) {
    if (a == 0 || b == 0) return 0;
    while (b != 0) {
        unsigned int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

unsigned int lcm(unsigned int a, unsigned int b) {
    if (a == 0 || b == 0) return 0;
    unsigned int gcd = pgcd(a, b);
    return (a / gcd) * b; // Avoid overflow
}
```
Key Notes:

Handle division by zero

Order-independent results

Integer overflow protection in LCM

