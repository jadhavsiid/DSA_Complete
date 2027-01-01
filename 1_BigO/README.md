# Big O notation Complete Notes

**What is Big O notation ??**
- Big O notation is a way of comparing two sets of code.
- If two sets of code are accomplishing the  same result, then Big O notation compares them mathematically how efficiently they ran.
---

**Time Complexity**
- Suppose we have 2 code, in which one of the code takes 15 seconds to execute while the other takes up the whole minute, based on this will you say that the code beforehand is faster than the subsequent ?
- The answer will be **No**, as time complexity is not calculated in seconds or based on how much time the code takes to finish.
- **Definition :** Time complexity is a measure of how the number of operations an algorithm performs grows as the size of its input increases.
- Instead of measuring runtime in actual seconds, **it counts the steps your code takes relative to the input size**.
---

**Space Complexity**
- **Definition :** Space complexity is a measure of **how much extra memory an algorithm needs as the size of its input increases**.
- Space complexity looks at how memory usage scales relative to the input size (n).
---

**Big O - Worst Case**
- Big O - Wost Case **measures the maximum number of operations or memory** an algorithm will ever need for an input of size n.
- It gives a **guaranteed upper bound**- meaning your code will never perform worse than this limit, no matter how unfavorable the input data is.
---

**O(n)**
- **Definition :** O(n) **(Linear Complexity)** means the number of operations grows in direct proportion to the size of the input(n).
- Suppose, we try to run the following code.

       const logItems = (n) =>{
          for (let i = 0; i < 10; i++) {
              console.log(i);
          }
        }
        logItems(10)
it will produce following output -
        
        0
        1
        2
        3
        4
        5
        6
        7
        8
        9         
- The graphical representation will be as follows:

![O(n)_graph](O(n)_graph.png)

---

**Note:** **Dropping constants** means ignoring fixed mutiplier numbers (like turning O(2n) into O(n))because Big O only cares about the overa;; growth rate as the input (n) gets massive.
Whether an algoritm takes 2n steps or 100n stepsm the growth curve is still a **straight line** - so both simlipy to O(n).

---

**O(n<sup>2</sup>)**
- **Definition :** O(n) **(Quadratic Time)** means the number of operations grows proportionally to the square of the input size (n).
- If the input doubles, the work becomes 4 times longer (2²); if the input increases 10 times, the work becomes 100 times longer (10²).
- Suppose, we try to run the following code.

         const logItems = (n) =>{
               for (let i = 0; i < n; i++) {
                  for (let j = 0; j < n; j++) {

                            console.log(i,j);
                   }
             
           }
        }
        logItems(10)
it will produce following output -
0 0
0 1
0 2
0 3
0 4
0 5
0 6
0 7
0 8
0 9
1 0
1 1
1 2
1 3
1 4
1 5
1 6
1 7
1 8
1 9
2 0
2 1
2 2
2 3
2 4
2 5
2 6
2 7
2 8
2 9
3 0
3 1
3 2
3 3
3 4
3 5
3 6
3 7
3 8
3 9
4 0
4 1
4 2
4 3
4 4
4 5
4 6
4 7
4 8
4 9
5 0
5 1
5 2
5 3
5 4
5 5
5 6
5 7
5 8
5 9
6 0
6 1
6 2
6 3
6 4
6 5
6 6
6 7
6 8
6 9
7 0
7 1
7 2
7 3
7 4
7 5
7 6
7 7
7 8
7 9
8 0
8 1
8 2
8 3
8 4
8 5
8 6
8 7
8 8
8 9
9 0
9 1
9 2
9 3
9 4
9 5
9 6
9 7
9 8
9 9
- The graphical representation will be as follows:

![O(n^2)_graph](O(n^2)_graph.png)

---

**Note:** **Dropping non-dominant** terms means **keeping only the fastest-growing term in a Big O expression** **(like turning \(O(n<sup>2</sup> + n)\) into O(n²))** because smaller terms become insignificant as the input (n) grows massive.

When an algorithm does multiple phases of work, the slowest, **heaviest phase eventually dominates the total runtime**.

---

**O(1)**
- **Definition :** O(1) **(Constant Time)** means an **algorithm takes the exact same number of operations regardless of how large the input (n) gets**.
- Whether your input has 10 items or 10 billion items, the execution time stays completely flat.
- The graphical representation will be as follows:

![O(1)_graph.](O(1)_graph.png)

- **O(1) is the most efficient Big O.**
---

**O(log n)**
- **Definition :** O(log n) **(Logarithmic Time)** means the **number of operations grows by just one step** every time the input size (n) doubles.
- Instead of checking every item, the algorithm **cuts the remaining problem in half on every single step**—making it nearly as fast as O(1) even on massive datasets.
- Let's look at the following steps:

![O(log n) (1)](<O(log n) (1).png>)

![O(log n) (2)](<O(log n) (2).png>)

![O(log n) (3)](<O(log n) (3).png>)

![O(log n) (4)](<O(log n) (4).png>)

This is called as **Divide and conquer**.

- The graphical representation will be as follows:

![O(log n)_graph](<O(log n)_graph.png>)

---

**Differet Inputs (Interview Trap)**
- When an algorithm takes two separate inputs of different sizes—like an array a and an array b—you must use distinct variables (a and b) instead of combining them both into n.
- Look at the following code:

        const logItems = (a,b) =>{
          for (let i = 0; i < a; i++) {
              console.log(i);
          }
          for (let j = 0; j < b; j++) {
              console.log(j);
          }
        }

The Big O Notation in above case will be **O(a + b)**.

- Similarly, Look at the following code:

        const logItems = (a,b) =>{
          for (let i = 0; i < a; i++) {
            for (let j = 0; j < b; j++) {
               console.log(i,j);
            }
          }
        }

The Big O Notation in above case will be **O(a * b)**.