
# Conditional Probability :
conditional probability asks: "What is the chance of X happening, **given** that Y has already happened?"

Definition If A and B are any two events in a sample space S and P(A) ̸= 0, the conditional probability of B given A is P(B|A) = P(A ∩ B) P(A)

Theorem If A and B are any two events in a sample space S and P(A) ̸= 0, then: P(A ∩ B) = P(A) · P(B|A)

Alternatively, if P(B) ̸= 0, we have: P(A ∩ B) = P(B) · P(A|B)

Note: The multiplication rule can be derived by interchanging A and B and using the fact that A ∩ B = B ∩ A.

### 2. Step 1: The First Pick

When you reach into the shipment for the first time, the math is straightforward:  

```
Probability (1st is defective)=Number of DefectivesTotal / number of TVs = 15 / 240​
```

### 3. Step 2: The Second Pick (The Conditional Part)

This is the most important part of the slide. The slide specifies **"sampling without replacement."** This means once you take the first TV out, you do **not** put it back.

Because the first TV was defective, the "universe" has changed for the second pick:

- **The Total count drops:** There are now only **239** TVs left in the shipment.
    
- **The Defective count drops:** Since you already took one defective TV, there are now only **14** defectives left.
    

So, the probability of the second one being defective, **given** the first one was defective, is:  

```
P(2nd defective∣1st defective) = 14 / 239​
```

### 4. Step 3: The Final Calculation (The Multiplication Rule)

To find the probability of two events happening in a row (Event A AND Event B), you multiply the probability of the first event by the conditional probability of the second.

**The Formula:**  

```
P(Both Defective) = P(1st Defective) × P(2nd Defective∣1st Defective)
```

**The Math:**  

```
(15 / 240) × (14 / 239) = 210 / 57,360​
```

When you simplify that fraction, you get the final answer on the slide:  

```
7 / 1912
```

---

### 💡 Key Takeaway: Why this matters

If the problem had said **"with replacement"** (meaning you put the first TV back before picking the second), the numbers would not have changed. The calculation would have simply been:  

```
(15 / 240) × (15 / 240)
```

**Whenever you see "without replacement" or "succession," always remember to subtract 1 from both the numerator and the denominator for the second pick!**

### 1. What does "Independent" actually mean?

In plain English, two events are independent if **the occurrence of one does not change the probability of the other.**

Imagine you flip a coin and roll a die at the same time.

- Does getting a "Head" on the coin make it more likely that you'll roll a "6" on the die? **No.**
    
- Does rolling a "1" on the die change the odds of the coin being "Tails"? **No.**
    

Because the outcome of the coin does not affect the outcome of the die, these two events are **independent**.

---

### 2. The Mathematical Definition (The Formula)

The slide provides the "test" used to prove independence mathematically:

```
P(A∩B)=P(A)⋅P(B)
```

**How to use this formula:**  
If you are given three probabilities—the probability of A , the probability of B , and the probability of them both happening ( A∩B )—you can check for independence like this:

1. Multiply P(A) by P(B).
    
2. Compare that result to the actual P(A∩B).
    
3. **If they are equal**, the events are **Independent**.
    
4. **If they are NOT equal**, the events are **Dependent**.
    

---

### 3. Independence vs. Conditional Probability

To really understand this slide, you have to connect it to the "Conditional Probability" you learned in slides 36–37.

Recall the formula: P(B∣A)=P(A∩B)P(A)​ .  
If events are **independent**, then P(B∣A) is simply P(B) . In other words: "The probability of B, given that A happened, is still just the probability of B."

**Example comparison:**

- **Dependent:** Picking two defective TVs without replacement (Slide 40). The first pick changes the odds for the second pick. ( P(2nd)≠P(2nd∣1st)P(2nd) ).
    
- **Independent:** Picking two defective TVs **with replacement**. You put the first TV back, so the odds for the second pick stay exactly the same. ( P(2nd)=P(2nd∣1st) ).

### Summary Table:

|                 |                                     |                        |
| --------------- | ----------------------------------- | ---------------------- |
| Relationship    | Meaning                             | Math Test              |
| **Independent** | ```A``` doesn't care about ```B```  | ```P(A∩B)=P(A)×P(B)``` |
| **Dependent**   | ```A``` affects the odds of ```B``` | ```P(A∩B)≠P(A)×P(B)``` |

###  Summary for your Exam:

Whenever you see a problem with a **balanced coin**, a **balanced die**, or **"sampling with replacement,"** follow these steps:

1. **Find the probability of one single event** (e.g., 1/2 for a coin, 1/6​ for a die).
    
2. **Identify how many times** that event needs to happen.
    
3. **Multiply** the probabilities together for every step of the sequence.
    

**Common Mistake to Avoid:** Do not add the probabilities! Adding is for "OR" (Union); Multiplying is for "AND" (Intersection/Sequences).

###  Summary Cheat Sheet for "Total Probability" Problems:

When you see a problem that says "The probability of X is [this] if Y happens, and [that] if Y doesn't happen," follow these steps:

1. **Identify the "Conditions"** (e.g., Strike vs. No Strike).
    
2. **Find the probability of each condition** (e.g., 0.60 and 0.40).
    
3. **Find the conditional probability for each** (e.g., 0.35 and 0.85).
    
4. **Multiply** across each path, then **Add** the results together.


### Slide 53: The Illustration (The "Visual")

This slide turns the scary math from Slide 52 into a simple picture.

- **The Big Rectangle (** **`S`** **):** This is the entire Sample Space (the whole "cake").
    
- **The Vertical Colored Strips (** **`B1,B2…Bk​`** **):** These are the **Partition**. Notice they are side-by-side with no overlaps and no gaps. They represent your different scenarios (e.g., Rental Agency A, Agency B, Agency C).
    
- **The Blue Oval (**  **`A`** **):** This is the event you are trying to find the total probability for.
    
**The Logic of the Picture:**  
The blue oval A is made up of several smaller "slices."

- One slice is where A overlaps with B1.
    
- One slice is where A overlaps with B2.
    
- ...and so on.
    
To find the **Total Area of** **`A`** , you simply add up all those little slices. This is exactly what the ∑ (summation) symbol in the formula is doing.

---

### 💡 Summary: How to use this in an exam

When you see a problem with **multiple categories** (like the rental car agencies in Slide 54), don't let the formula scare you. Just follow the "Slices" logic:

1. **Identify the "Slices" (The Partition):** What are the different scenarios? (e.g., Agency A, B, and C).
    
2. **Find the weight of each slice:** What is the probability of each scenario? (P(B1),P(B2),…)
    
3. **Find the "Hit Rate" for each slice:** What is the probability of the event A happening inside that specific slice? (P(A∣B1),P(A∣B2),…)
    
4. **Multiply and Add:** (Weight × Hit Rate) for each slice, then add them all together.


### 1. The "Local" vs. "Global" Problem

- **`P(O∣A)=0.09P(O∣A)=0.09`**
    
    is a **local** probability. It only tells you what happens inside Agency A. It doesn't care about the rest of the world.
    
- **`P(A∩O)=P(A)⋅P(O∣A)P(A∩O)=P(A)⋅P(O∣A)`**
    
    is a **global** probability. It tells you the chance that a car is both from Agency A AND needs an oil change, relative to the **entire fleet of cars**.
    

**Analogy:**  
Imagine two classrooms:

- **Class A (100 students):** 10% are wearing red hats → (10 students)
    
- **Class B (10 students):** 90% are wearing red hats → (9 students)
    
If you just sum the percentages: 10%+90%=100%. Does that mean everyone in the whole school is wearing a red hat? **No.**  
You have to weight the percentages by the size of the class : **(100/110×0.10)+(10/110×0.90)=Total % of red hats in school.**

---

### 2. The "Impossible Total" (Logical Proof)

If we just summed conditional probabilities, the math would break the most basic rule of probability (Rule 1 from slide 23: (P(A)≤1).

Imagine you have 10 different rental agencies, and each one has a **20%** oil change rate.  
If you just summed them:  **0.20+0.20+0.20+0.20+0.20+0.20+0.20+0.20+0.20+0.20=2.0 (or 200%)**

**It is impossible for the probability of an oil change to be 200%.** The total probability must be between 0 and 1. By multiplying by P(A),P(B) , etc., you ensure the final answer stays within the logical limit of 100%.

---

### 3. What is actually happening in the math?

When you do P(A)⋅P(O∣A) , you are finding the **Intersection** (The "AND").

- **Agency A's contribution:** 0.60×0.09=0.054.
    
    - This means: "There is a 5.4% chance that a randomly picked car is from Agency A AND needs an oil change."
        
- **Agency B's contribution:** 0.30×0.20=0.060.
    
    - This means: "There is a 6% chance that a randomly picked car is from Agency B AND needs an oil change."
        
- **Agency C's contribution:** 0.10×0.06=0.006.
    
    - This means: "There is a 0.6% chance that a randomly picked car is from Agency C AND needs an oil change."
        

**Now that these are all "global" percentages, you can safely add them together:**  0.054+0.060+0.006=0.12

### Summary Table

|               |                                |            |                                                    |
| ------------- | ------------------------------ | ---------- | -------------------------------------------------- |
| Method        | Calculation                    | Result     | Meaning                                            |
| **Wrong Way** | ```∑P(O∣Agency)```             | ```0.35``` | Adding "local" rates (makes no sense).             |
| **Right Way** | ```∑[P(Agency)⋅P(O∣Agency)]``` | ```0.12``` | Adding "global" contributions (Total Probability). |


### **1. Set Operations (Foundations for Probability)**

- **Union ($A \cup B$):** All elements that are in set A, set B, or both.
    
      
    
- **Intersection ($A \cap B$):** Elements common to both set A and set B.
    
      
    
- **Complement ($A^c$):** All elements in the sample space $S$ that are not in set A.
    
      
    
- **Mutually Exclusive Events:** Two events are mutually exclusive if they have no elements in common:
    
      
    
    $$A \cap B = \emptyset$$
    

### **2. Basic Probability Rules**

- **Rule 1 (Range of Probability):** The probability of any event $A$ must be a non-negative real number less than or equal to 1.
    
      
    
    $$0 \le P(A) \le 1$$
    
- **Rule 2 (Probability of Sample Space):** The probability of the entire sample space is always 1.
    
      
    
    $$P(S) = 1$$
    
- **Rule 3 (Additivity):** If events $A_1, A_2, A_3, \dots$ are mutually exclusive, the probability of any one of them occurring is the sum of their individual probabilities:
    
      
    
    $$P(A_1 \cup A_2 \cup A_3 \cup \dots) = P(A_1) + P(A_2) + P(A_3) + \dots$$
    
- **Rule 4 (Complement Rule):** The probability that an event does not occur is 1 minus the probability that it does occur.
    
      
    
    $$P(A^c) = 1 - P(A)$$
    
- **Rule 5 (Subset Rule):** If event $A$ is a subset of event $B$ ($A \subseteq B$), then:
    
      
    
    $$P(A) \le P(B)$$
    
- **Rule 6 (General Addition Rule):** For any two events $A$ and $B$ in a sample space $S$:
    
      
    
    $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
    

### **3. Conditional Probability & Multiplication**

- **Conditional Probability Formula:** The probability of event $B$ occurring given that event $A$ has already occurred (where $P(A) \neq 0$):
    
      
    
    $$P(B\vert{}A) = \frac{P(A \cap B)}{P(A)}$$
    
- **Multiplication Rule (Theorem):** The probability that both $A$ and $B$ occur is the product of the probability of $A$ and the conditional probability of $B$ given $A$.
    
      
    
    $$P(A \cap B) = P(A) \cdot P(B\vert{}A)$$
    
    _(Alternatively, if $P(B) \neq 0$: $P(A \cap B) = P(B) \cdot P(A\vert{}B)$)_
    
      
    

### **4. Independence**

- **Definition of Independent Events:** Two events $A$ and $B$ are independent if and only if:
    
      
    
    $$P(A \cap B) = P(A) \cdot P(B)$$
    

### **5. Rule of Total Probability**

- **Simple Case (Binary Partition):**
    
      
    
    $$P(A) = P(B) \cdot P(A\vert{}B) + P(B') \cdot P(A\vert{}B')$$
    
- **General Theorem:** If events $B_1, B_2, \dots, B_k$ constitute a partition of the sample space $S$ and $P(B_i) \neq 0$:
    
      
    
    $$P(A) = \sum_{i=1}^{k} P(A \cap B_i) = \sum_{i=1}^{k} P(B_i) \cdot P(A\vert{}B_i)$$
    

### **6. Bayes' Theorem**

- **Theorem:** Used to find the "inverse" conditional probability. If $B_1, \dots, B_k$ is a partition of $S$ and $P(A) \neq 0$:
    
      
    
    $$P(B_r\vert{}A) = \frac{P(B_r \cap A)}{P(A)} = \frac{P(B_r) \cdot P(A\vert{}B_r)}{\sum_{i=1}^{k} P(B_i) \cdot P(A\vert{}B_i)}$$
    
    _(for $r = 1, 2, \dots, k$)_


### **1. Is $P(A \text{ AND } B) = P(B \text{ AND } A)$?**

- **Yes.** In mathematics, "AND" (the intersection $\cap$) is commutative. This means the order doesn't matter. Whether you say "the probability that it is raining AND cold" or "the probability that it is cold AND raining," you are describing the exact same event.
    
    $$P(A \cap B) = P(B \cap A)$$
    

### **2. Can we use either formula?**

- **Yes**, you can use either approach to find the answer. However, the notation in the original prompt had a slight error:
    
    - **Wrong:** $P(A) \times P(A\vert{}B)$ _(This doesn't make sense because you are multiplying the probability of $A$ by the probability of $A$ again)._
        
    - **Correct:** $P(B) \times P(A\vert{}B)$
        

The two correct ways to calculate the intersection are:

- **Option 1:** $P(A) \cdot P(B\vert{}A)$ $\rightarrow$ (Prob. of $A$ happening, then prob. of $B$ happening given $A$)
    
- **Option 2:** $P(B) \cdot P(A\vert{}B)$ $\rightarrow$ (Prob. of $B$ happening, then prob. of $A$ happening given $B$)
    

Because $P(A \cap B) = P(B \cap A)$, these two formulas will always give you the exact same result.

### **💡 Practical Example: Drawing Cards**

Imagine a standard deck of 52 cards:

- **Event A:** Drawing a King
    
- **Event B:** Drawing a Red card
    

We want to find the probability of drawing a card that is both a King AND Red.

- **Using Option 1 ($P(A) \cdot P(B\vert{}A)$):**
    
    - $P(A)$ [Prob. it's a King]: $\frac{4}{52}$
        
    - $P(B\vert{}A)$ [Prob. it's Red, given we know it's a King]: $\frac{2}{4}$ _(There are 4 kings, 2 are red)_
        
    - **Calculation:** $\frac{4}{52} \cdot \frac{2}{4} = \frac{8}{208} = \frac{1}{26}$
        
- **Using Option 2 ($P(B) \cdot P(A\vert{}B)$):**
    
    - $P(B)$ [Prob. it's Red]: $\frac{26}{52}$
        
    - $P(A\vert{}B)$ [Prob. it's a King, given we know it's Red]: $\frac{2}{26}$ _(There are 26 red cards, 2 are kings)_
        
    - **Calculation:** $\frac{26}{52} \cdot \frac{2}{26} = \frac{52}{1352} = \frac{1}{26}$
        

### **Summary: Which one should you use?**

In a test or a real-world problem, you choose based on what information you are given:

- If the problem tells you $P(A)$ and $P(B\vert{}A)$, use **Option 1**.
    
- If the problem tells you $P(B)$ and $P(A\vert{}B)$, use **Option 2**.


# CH1 :
## **Document 1: Formulas and R Code**

Here are **all formulas and R code** from the file.

  

> **Note:** The PDF OCR shows `teacher.dataS GPA` / `teacher.dataSScore`; in R you must use `$`, e.g., `teacher.data$GPA`.
> 
>   

## **1. Exercise 1 — Create teacher data frame**

R

```
t.name   <- c("Sara", "John", "Jane", "Stacy")
t.gender <- c("F", "M", "F", "F")
degree   <- c("PhD", "Bachelor", "Master", "Bachelor")
GPA      <- c(3.22, 3.54, 3.00, 2.87)
Exp.Y    <- c(3, 12, 6, 8)

teacher.data <- data.frame(t.name, t.gender, degree, GPA, Exp.Y)
teacher.data
```

## **2. Print the GPA column**

R

```
print(teacher.data$GPA)
print(teacher.data[["GPA"]])
print(teacher.data[, 4])
```

## **3. Add a new column `Score`**

R

```
teacher.data$Score <- c("95%", "93%", "97%", "90%")
print(teacher.data)
```

## **4. Remove the `Years of experience` / `Exp.Y` column**

R

```
teacher.data$Exp.Y <- NULL
print(teacher.data)
```

## **5. Statistical measurements — R commands**

The file lists these R commands for a numeric vector `x`:

  

R

```
summary(x)   # summary / can be used for mean
mean(x)      # mean
median(x)    # median
IQR(x)       # interquartile range
var(x)       # variance
sd(x)        # standard deviation
```

If you need the data vector implied by the summary table in the PDF:

  

R

```
x <- c(10, 16, 16, 19, 21, 24, 39, 46, 77,
       80, 86, 108, 144, 154, 157, 250, 408)
```

Then you can use:

  

R

```
summary(x)
mean(x)
median(x)
IQR(x)
var(x)
sd(x)
```

## **6. Formulas from the file**

### **Mean**

$$\bar{X}=\frac{\sum x_i}{n}$$

Given in the file:

  

$$\sum x_i = 1655,\qquad \sum x_i^2 = 335081$$

### **Median**

For sorted data, the median is the middle value. Standard formula:

  

$$\text{If } n \text{ is odd: } \text{Median}=x_{(n+1)/2}$$

$$\text{If } n \text{ is even: } \text{Median}=\frac{x_{n/2}+x_{n/2+1}}{2}$$

The file says: “The position of the median is …” but does not print the completed formula.

  

### **Interquartile Range**

$$\mathrm{IQR}=Q_3-Q_1$$

In R:

  

R

```
IQR(x)
```

### **Variance**

$$s^2=\frac{\sum X_i^2-n(\bar{X})^2}{n-1}$$

Equivalent standard form:

  

$$s^2=\frac{\sum (X_i-\bar{X})^2}{n-1}$$

In R:

  

R

```
var(x)
```

### **Standard Deviation**

$$s=\sqrt{s^2}$$

In R:

  

R

```
sd(x)
```

## **7. Histogram code from the file**

R

```
hist(x)
```

R

```
hist(x, main = "Histogram of x", xlab = "values", col = "blue")
```

## **8. Boxplot code from the file**

R

```
boxplot(x,
        main = "The actual number of unemployed",
        xlab = "Boxplot",
        ylab = "unemployed",
        col = "green")
```

The file also asks to find the five-number summary and investigate outliers, but does **not** print explicit R code for that. Common R commands are:

  

R

```
summary(x)
fivenum(x)
boxplot.stats(x)$out
```

These are not printed in the PDF, but they are the usual R commands for five-number summary and outlier detection.

  

##
**Document 2: Histogram and Boxplot — Important Features**

In a histogram and a boxplot, the **important things are what each plot tells you about the distribution of the data**.

  

## **Histogram — important features**

A histogram shows the **shape of the distribution**.

  

Look for:

  

1. **Shape**
    
      
    - Symmetric
        
          
        
    - Right-skewed / positively skewed
        
          
        
    - Left-skewed / negatively skewed
        
          
        
    - Uniform
        
          
        
    - Bell-shaped
        
          
        
2. **Modality**
    
      
    - One peak = unimodal
        
          
        
    - Two peaks = bimodal
        
          
        
    - More peaks = multimodal
        
          
        
3. **Center**
    
      
    - Where most of the data is concentrated
        
          
        
4. **Spread**
    
      
    - Narrow vs wide distribution
        
          
        
    - Range of values
        
          
        
5. **Gaps / unusual values**
    
      
    - Empty gaps
        
          
        
    - Isolated bars far from the rest
        
          
        
6. **Outliers**
    
      
    - Values far from the main body of data
        
          
        
7. **Bin width matters**
    
      
    - Different bin widths can make the same data look different.
        
          
        
    - Too few bins hides detail; too many bins makes noise.
        
          
        

In the tutorial, the histogram is used to answer:

  

**“What is the distribution of the data?”**

  

Typical R code:

  

R

```
hist(x, main = "Histogram of x", xlab = "values", col = "blue")
```

## **Boxplot — important features**

A boxplot shows the **five-number summary** and helps detect **outliers**.

  

The five-number summary is:

  

$$\text{Minimum},\ Q_1,\ \text{Median},\ Q_3,\ \text{Maximum}$$

Important parts:

  

1. **Median**
    
      
    - The line inside the box.
        
          
        
    - Shows the center.
        
          
        
2. **First quartile ($Q_1$)**
    
      
    - Lower edge of the box.
        
          
        
    - 25% of data below it.
        
          
        
3. **Third quartile ($Q_3$)**
    
      
    - Upper edge of the box.
        
          
        
    - 75% of data below it.
        
          
        
4. **Interquartile range**
    
      
    

$$\mathrm{IQR}=Q_3-Q_1$$

- The height of the box.
    
      
    
- Measures spread of the middle 50% of the data.
    
      
    

5. **Whiskers**
    
      
    - Usually extend to the most extreme values that are **not outliers**.
        
          
        
    - Common rule:
        
          
        

$$\text{Lower fence}=Q_1-1.5\,\mathrm{IQR}$$

$$\text{Upper fence}=Q_3+1.5\,\mathrm{IQR}$$

Values outside these fences are often flagged as outliers.

  

6. **Outliers**
    
      
    - Points plotted individually beyond the whiskers.
        
          
        
    - In the tutorial boxplot, the single circle near the top is an outlier.
        
          
        
7. **Skewness clue**
    
      
    - If the median is closer to $Q_1$, the data may be right-skewed.
        
          
        
    - If the median is closer to $Q_3$, the data may be left-skewed.
        
          
        

In the tutorial, the boxplot is used to:

  

- Find the **five-number summary**
    
      
    
- Investigate the **occurrence of outliers**
    
      
    

Typical R code:

  

R

```
boxplot(x,
        main = "The actual number of unemployed",
        xlab = "Boxplot",
        ylab = "unemployed",
        col = "green")
```

Useful R commands for boxplot interpretation:

  

R

```
summary(x)
fivenum(x)
boxplot.stats(x)$stats   # whiskers, quartiles, median
boxplot.stats(x)$out     # outliers
IQR(x)
```

## **Short comparison**

|**Histogram**|**Boxplot**|
|---|---|
|Shows overall shape|Shows five-number summary|
|Shows modality and gaps|Shows median and quartiles|
|Bin width affects appearance|Compact summary|
|Can show skewness|Can hint at skewness|
|Can show outliers as isolated bars|Explicitly flags outliers|
|Better for seeing the full distribution|Better for comparing groups and detecting outliers|

**Most important summary:**

  

- **Histogram:** look at **shape, center, spread, modality, gaps, and outliers**.
    
      
    
- **Boxplot:** look at **median, $Q_1$, $Q_3$, IQR, whiskers, and outliers**.
    
      
    
- A boxplot can hide **bimodality**; a histogram can reveal it. So they are often used together.


## **Slide 74 — Symmetry, Right Skew, Left Skew**

This slide defines the **shape** of a distribution:

- **Symmetric distribution**: The left and right sides of the histogram are mirror images around the center.
    
- **Right-skewed / positively skewed**: The longer “tail” is on the **right** side.
    
- **Left-skewed / negatively skewed**: The longer “tail” is on the **left** side.
    

So skewness is about **which side has the long tail**, not simply where most data are.

## **Slide 76 — Right-Skewed Distribution**

A **right-skewed distribution** has:

- A long tail extending to the **right**
    
- Most data concentrated on the left, with a few large values pulling the tail right
    
- Relationship usually stated as:
    

$$\text{Mean} > \text{Median} > \text{Mode}$$

**The slide’s explanation:** In right-skewed data, the right tail is longer, and the mean is greater than the median, which is greater than the mode.

**Intuition:** Large values on the right pull the mean upward more than they pull the median.

## **Slide 77 — Left-Skewed Distribution**

A **left-skewed distribution** has:

- A long tail extending to the **left**
    
- Most data concentrated on the right, with a few small values pulling the tail left
    
- Relationship usually stated as:
    

$$\text{Mean} < \text{Median} < \text{Mode}$$

**The slide’s explanation:** In left-skewed data, the left tail is longer, and the mean is less than the median, which is less than the mode.

**Intuition:** Small values on the left pull the mean downward more than they pull the median.

## **Slide 80 — Boxplot Components**

A **boxplot** summarizes a dataset using five summary statistics:

1. **Minimum**
    
2. **First quartile ($Q_1$)**
    
3. **Median ($Q_2$)**
    
4. **Third quartile ($Q_3$)**
    
5. **Maximum**
    

**Key parts:**

- **Box**: Represents the **interquartile range ($\mathrm{IQR}$)**, where the middle 50% of the data lie:
    

$$\mathrm{IQR} = Q_3 - Q_1$$

- **Vertical line inside the box**: The **median**.
    
- **Whiskers**: Extend from the box to the minimum and maximum values that are still within:
    

$$1.5 \times \mathrm{IQR}$$

from the quartiles.

- **Points beyond the whiskers**: Considered **outliers**.
    

So a boxplot shows spread, center, and possible outliers at a glance.

## **Slide 83 — Outliers in a Boxplot**

This slide explains how outliers appear on a boxplot:

- **Outliers** are points that fall outside the whiskers.
    
- They are unusually high or low compared with the rest of the data.
    
- In the example, values such as **5** and **10** are outliers, shown as individual points beyond the whiskers.
    

So if you see isolated dots beyond the whiskers in a boxplot, those are flagged as outliers.

## **Slide 85 — Comparing Three Boxplots**

This slide compares scores from three classes: **Class A, Class B, and Class C**.

**Interpretation from the slide:**

- **Class A**: Slightly wider spread of scores, with some higher values.
    
- **Class B**: More concentrated distribution; scores are clustered around the median.
    
- **Class C**: More variability, with a few lower scores and a wider range.
    

**In general, when comparing boxplots, look at:**

- **Median**: Typical value
    
- **Box height / $\mathrm{IQR}$**: Spread of middle 50%
    
- **Whiskers**: Overall range excluding outliers
    
- **Outlier points**: Unusual observations
    

## **Summary Table**

| **Slide** | **Main Idea**                                                                     |
| --------- | --------------------------------------------------------------------------------- |
| **74**    | Definitions of symmetric, right-skewed, and left-skewed distributions             |
| **76**    | Right skew: long right tail; $\text{Mean} > \text{Median} > \text{Mode}$          |
| **77**    | Left skew: long left tail; $\text{Mean} < \text{Median} < \text{Mode}$            |
| **80**    | Boxplot parts: min, $Q_1$, median, $Q_3$, max, $\mathrm{IQR}$, whiskers, outliers |
| **83**    | Outliers are points beyond whiskers; example shows 5 and 10 as outliers           |
| **85**    | Comparing boxplots across classes: spread, center, variability, and range         |

## **Slide 80 — Boxplot Components (Detailed View)**

A **boxplot** (also called a box-and-whisker plot) is constructed from the **five-number summary** of a dataset:

$$\text{Minimum},\quad Q_1,\quad \text{Median }(Q_2),\quad Q_3,\quad \text{Maximum}$$

### **1. The Five-Number Summary**

- **Minimum:** Smallest value (or smallest non-outlier value if outliers exist).
    
- **$Q_1$ (First Quartile / 25th Percentile):** About 25% of the data fall below it.
    
- **Median ($Q_2$ / 50th Percentile):** Splits the dataset into two equal halves.
    
- **$Q_3$ (Third Quartile / 75th Percentile):** About 75% of the data fall below it.
    
- **Maximum:** Largest value (or largest non-outlier value if outliers exist).
    

### **2. The Box**

The **box** spans from $Q_1$ to $Q_3$. Its height (or length) represents the **interquartile range ($\mathrm{IQR}$)**:

$$\mathrm{IQR} = Q_3 - Q_1$$

The $\mathrm{IQR}$ measures the dispersion of the **middle 50%** of the data:

- **Short box:** Indicates that the middle 50% of the data are tightly clustered.
    
- **Long box:** Indicates that the middle 50% of the data are more widely spread.
    

### **3. The Line Inside the Box**

The horizontal line inside the box marks the **median**:

- If the median is centered within the box, the middle half of the data is roughly symmetric.
    
- If the median is closer to $Q_1$ or $Q_3$, it hints at potential skewness.
    

### **4. The Whiskers**

The whiskers extend from the box boundaries toward the minimum and maximum values, controlled by standard fence criteria:

$$\text{Lower Fence} = Q_1 - 1.5 \times \mathrm{IQR}$$

$$\text{Upper Fence} = Q_3 + 1.5 \times \mathrm{IQR}$$

- The **lower whisker** extends to the smallest data point that is **$\ge$ Lower Fence**.
    
- The **upper whisker** extends to the largest data point that is **$\le$ Upper Fence**.
    
- Any data point lying beyond these fences is classified as a **potential outlier**.
    

**Whisker behavior:**

- **No outliers present:** Whiskers reach all the way to the absolute minimum and maximum values.
    
- **Outliers present:** Whiskers stop at the most extreme non-outlier values, and outliers are plotted individually as separate points.
    

### **5. Outliers**

Outliers are isolated data points that fall outside the whiskers. They represent unusually small or large observations compared to the rest of the dataset (e.g., extreme values such as **5** and **10** plotted as individual dots).

### **6. Insights Provided by a Boxplot**

A boxplot visualizes four core distributional traits:

- **Center:** Median position.
    
- **Spread:** $\mathrm{IQR}$ and overall range.
    
- **Skewness:** Median placement within the box and relative whisker lengths.
    
- **Outliers:** Isolated points beyond the fences.
    

### **7. Key Takeaway**

The boxplot does **not** display every individual data point; it compresses the dataset into quartiles and extremes. This summary property makes it ideal for rapidly comparing multiple distributions side-by-side.

## **Slide 85 — Comparing Three Boxplots (Class A, Class B, Class C)**

Slide 85 compares the examination score distributions of three distinct classes (**Class A**, **Class B**, and **Class C**).

Given datasets:

$$A = (65, 78, 85, 90, 45, 80, 72, 88, 93, 60, 70, 68, 95, 75)$$

$$B = (55, 82, 74, 66, 78, 88, 94, 71, 59, 85, 81, 73, 80, 90)$$

$$C = (40, 52, 67, 75, 89, 94, 61, 68, 72, 78, 81, 86, 95, 55)$$

### **Five-Number Summary Comparison Table**

|**Class**|**Minimum**|**Q1​**|**Median**|**Q3​**|**Maximum**|**IQR**|
|---|---|---|---|---|---|---|
|**Class A**|45|68.5|76.5|87.25|95|18.75|
|**Class B**|55|71.5|79.0|84.25|94|12.75|
|**Class C**|40|62.5|73.5|84.75|95|22.25|

### **Detailed Interpretation by Class**

#### **Class A**

- **Median:** $\approx 76.5$
    
- **$\mathrm{IQR}$:** $\approx 18.75$
    
- **Range:** $45 \text{ to } 95$
    
- **Characteristics:** Moderately wide middle 50% with high peak scores reaching 95.
    
- **Slide Notes:** _"Slightly wider spread of scores with some higher values."_
    

#### **Class B**

- **Median:** $\approx 79.0$ _(Highest median among all three classes)_
    
- **$\mathrm{IQR}$:** $\approx 12.75$ _(Smallest $\mathrm{IQR}$ / shortest box)_
    
- **Characteristics:** Highly consistent performance around the median value.
    
- **Slide Notes:** _"More concentrated distribution, with scores clustered around the median."_
    

#### **Class C**

- **Median:** $\approx 73.5$ _(Lowest median among all three classes)_
    
- **$\mathrm{IQR}$:** $\approx 22.25$ _(Largest $\mathrm{IQR}$ / tallest box)_
    
- **Range:** $40 \text{ to } 95$ _(Widest overall range)_
    
- **Characteristics:** Highest variability, containing several lower scores ($40, 52$).
    
- **Slide Notes:** _"More variability with a few lower scores and a wider range."_
    

### **Comparative Checklist for Boxplots**

1. **Medians (Center):**
    
    Class B has the highest typical performance ($\text{Median} = 79.0$), while Class C has the lowest ($\text{Median} = 73.5$).
    
2. **Box Height / $\mathrm{IQR}$ (Middle 50% Spread):**
    
    Class C exhibits the highest internal spread ($\mathrm{IQR} = 22.25$), whereas Class B is the most consistent ($\mathrm{IQR} = 12.75$).
    
3. **Overall Range:**
    
    Class C spans the widest range ($55$ points, from $40$ to $95$).
    
4. **Outlier Identification:**
    
    Applying the $1.5 \times \mathrm{IQR}$ rule reveals **no flagged outliers** across all three classes.
    
5. **Distribution Shape / Skewness:**
    
    Observed via median position relative to $Q_1$ and $Q_3$ alongside relative whisker extensions.
    

### **Conclusion**

- **Class B:** Most consistent group, highest central tendency.
    
- **Class A:** Moderate variability with strong high-end scores.
    
- **Class C:** Most variable group, lowest central tendency, and widest overall score dispersion.



A boxplot does **not** show the full shape of a distribution, so skewness from a boxplot is only a **visual clue**, not a definitive measure. However, you can often infer the likely direction of skewness by looking at:

1. **Where the median lies inside the box**
    
2. **The lengths of the two whiskers**
    
3. **Where outliers appear**
    
4. **A numerical check using quartiles** — Bowley skewness
    

## **1. Median Position Inside the Box**

The box runs from $Q_1$ to $Q_3$, and the median ($Q_2$) is the line inside:

- If the **median is closer to $Q_1$** and farther from $Q_3$, the data are likely **right-skewed**.
    
- If the **median is closer to $Q_3$** and farther from $Q_1$, the data are likely **left-skewed**.
    
- If the **median is roughly in the middle** of the box, the middle 50% of the data is fairly symmetric.
    

**Intuition:** In a right-skewed distribution, the bulk of the data is concentrated on the left, so the median tends to sit toward the lower quartile ($Q_1$). In a left-skewed distribution, the bulk is on the right, so the median tends to sit toward the upper quartile ($Q_3$).

## **2. Whisker Lengths**

Compare the distance from the box edges to the minimum and maximum non-outlier values:

- **Longer right whisker** $\rightarrow$ likely **right-skewed**
    
- **Longer left whisker** $\rightarrow$ likely **left-skewed**
    
- **Whiskers roughly equal** $\rightarrow$ likely **symmetric**
    

A longer whisker on one side indicates a longer tail on that side.

## **3. Outliers**

Outliers can also provide visual clues:

- Outliers mostly on the **right** $\rightarrow$ likely **right-skewed**
    
- Outliers mostly on the **left** $\rightarrow$ likely **left-skewed**
    
- Outliers on both sides or none $\rightarrow$ less conclusive
    

_Note:_ Outliers alone are not definitive; a single extreme value can create an outlier without the overall distribution being strongly skewed.

## **4. Numerical Check: Bowley Skewness**

You can compute a quartile-based skewness measure:

$$\text{Bowley Skewness} = \frac{(Q_3 - Q_2) - (Q_2 - Q_1)}{Q_3 - Q_1}$$

Equivalently:

$$\text{Bowley Skewness} = \frac{Q_3 + Q_1 - 2Q_2}{Q_3 - Q_1}$$

**Interpretation:**

- **Positive value ($> 0$)** $\rightarrow$ **Right-skewed**
    
- **Negative value ($< 0$)** $\rightarrow$ **Left-skewed**
    
- **Near zero ($\approx 0$)** $\rightarrow$ **Roughly symmetric**
    

This directly aligns with the visual clues: if the median is closer to $Q_1$, then $(Q_3 - Q_2) > (Q_2 - Q_1)$, producing a positive result.

## **Summary Table**

|**Boxplot Feature**|**Likely Skewness**|
|---|---|
|Median closer to $Q_1$; longer right whisker; right outliers|**Right-skewed**|
|Median closer to $Q_3$; longer left whisker; left outliers|**Left-skewed**|
|Median near center of box; whiskers of similar length|**Roughly symmetric**|

## **Important Caution**

A boxplot can suggest skewness, but it **cannot prove** it. Two completely different underlying distributions can share identical five-number summaries. For a complete and reliable assessment, always cross-examine with a **histogram** or **density plot**.

> **Practical Rule:** Combine **Median Position + Whisker Lengths + Outlier Direction** to hypothesize skewness, then confirm using a histogram or Bowley's coefficient.


# CH2:
إليك النص معدلاً ومصمماً بعناية فائقة، مع الحفاظ على كافة المحتويات الأكاديمية والرياضية (معادلات LaTeX والجداول) بالكامل دون أي نقص أو تلخيص، وتصحيح أي خطأ في التنسيق:

  

## **Document 1: Probability Formulas and Rules**

Below are **all probability formulas/rules**, with **when to use them**.

  

**Notation:** $S$ = sample space, $A, B$ = events, $A^c$ = complement of $A$, $B'$ = complement of $B$, $B_i$ = parts of a partition.

  

## **1. Basic probability rules**

|**Formula**|**When to use**|
|---|---|
|$$P(A)\ge 0$$|Probability cannot be negative. Use as a validity check.|
|$$P(S)=1$$|The probability that some outcome in the sample space occurs is 1.|
|$$0\le P(A)\le 1$$|Every event probability must lie between 0 and 1.|
|$$P(A^c)=1-P(A)$$|Use when you want the probability that $A$ does **not** occur, or “neither/nor” via complement of a union.|
|$$A\cap B=\varnothing$$|Two events are mutually exclusive if they cannot occur together.|
|If $A\cap B=\varnothing$, then<br><br>  <br><br>$$P(A\cup B)=P(A)+P(B)$$|Use for “A or B” when the events are mutually exclusive.|
|$$P(A_1\cup A_2\cup\cdots)=\sum_i P(A_i)$$|Use for a finite/infinite sequence of **mutually exclusive** events.|
|If $A\subseteq B$, then<br><br>  <br><br>$$P(A)\le P(B)$$|Use when one event is contained in another.|
|$$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$|General addition rule: use for “A or B” when events may overlap.|
|$$P(A\cap B)=P(A)+P(B)-P(A\cup B)$$|Rearranged addition rule: use when you know $P(A)$, $P(B)$, $P(A\cup B)$ and need the intersection.|

## **2. Sample-space / equally likely outcomes**

Used in the file’s examples:

  

$$P(A)=\sum_{s\in A}P(\{s\})$$

Use when the sample space is finite and you can add the probabilities of the sample points inside $A$.

  

If outcomes are equally likely:

  

$$P(A)=\frac{\vert{}A\vert{}}{\vert{}S\vert{}}$$

Use for coins, dice, cards, etc., when all outcomes are equally likely.

  

Counting examples from the file:

  

$$\text{Two coins: } \vert{}S\vert{}=2^2=4$$

$$\text{Three dice: } \vert{}S\vert{}=6^3=216$$

## **3. Conditional probability**

$$P(B\mid A)=\frac{P(A\cap B)}{P(A)},\qquad P(A)\ne 0$$

Use when you know $A$ has occurred and want the probability of $B$ given $A$.

  

Equivalent form:

  

$$P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad P(B)\ne 0$$

Use when the condition is $B$.

  

## **4. Multiplication rule**

$$P(A\cap B)=P(A)\,P(B\mid A)$$

Use for the probability that **both** $A$ and $B$ occur, especially in sequential experiments.

  

Equivalent form:

  

$$P(A\cap B)=P(B)\,P(A\mid B)$$

Use when the conditional probability is given in the other direction.

  

## **5. Independent events**

Two events $A$ and $B$ are independent iff:

  

$$P(A\cap B)=P(A)\,P(B)$$

Use to **test independence** or to multiply probabilities when independence is known.

  

For independent events:

  

$$P(A\cap B)=P(A)P(B)$$

Use for repeated independent trials, e.g. coin tosses or die rolls.

  

## **6. Rule of total probability**

Special two-case form:

  

$$P(A)=P(A\cap B)+P(A\cap B')$$

$$P(A)=P(B)P(A\mid B)+P(B')P(A\mid B')$$

Use when event $A$ can happen through two mutually exclusive cases: $B$ and $B'$.

  

General form: if $B_1,B_2,\ldots,B_k$ form a partition of $S$ and $P(B_i)\ne0$, then:

  

$$P(A)=\sum_{i=1}^{k}P(A\cap B_i)$$

$$P(A)=\sum_{i=1}^{k}P(B_i)\,P(A\mid B_i)$$

Use when $A$ can occur through several mutually exclusive scenarios $B_1,\ldots,B_k$.

  

## **7. Bayes’ theorem**

If $B_1,\ldots,B_k$ partition $S$, $P(B_i)\ne0$, and $P(A)\ne0$, then:

  

$$ P(B_r\mid A) = \frac{P(B_r\cap A)}{P(A)} = \frac{P(B_r),P(A\mid B_r)} {\sum_{i=1}^{k}P(B_i),P(A\mid B_i)} $$

  

Use when you want to **reverse a conditional probability**: given that $A$ happened, find the probability that it came from cause/scenario $B_r$.

  

In the file’s disease example, this is used as:

  

$$P(\overline D\mid p) = \frac{P(\overline D)P(p\mid \overline D)} {P(D)P(p\mid D)+P(\overline D)P(p\mid \overline D)}$$

where $\overline D=D^c$ means “does not have the disease” and $p$ means “tests positive.”

  

## **8. Set/event notation used with Venn diagrams**

|**Notation**|**Meaning**|**Use**|
|---|---|---|
|$A\cup B$|union: $A$ or $B$ or both|“either/or” events|
|$A\cap B$|intersection: both $A$ and $B$|“and” events|
|$A^c$|complement: not $A$|“does not occur”|
|$A\cap B=\varnothing$|mutually exclusive|events cannot happen together|

## **Quick summary: which formula to use**

- **“A or B” with overlap:**
    
      
    
    $$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$
    
- **“A or B” mutually exclusive:**
    
      
    
    $$P(A\cup B)=P(A)+P(B)$$
    
- **“not A” / “neither”:**
    
      
    
    $$P(A^c)=1-P(A)$$
    
- **“A and B” sequential:**
    
      
    
    $$P(A\cap B)=P(A)P(B\mid A)$$
    
- **Given $A$, find $B$:**
    
      
    
    $$P(B\mid A)=\frac{P(A\cap B)}{P(A)}$$
    
- **Test independence:**
    
      
    
    $$P(A\cap B)=P(A)P(B)$$
    
- **$A$ happens through cases $B_i$:**
    
      
    
    $$P(A)=\sum_i P(B_i)P(A\mid B_i)$$
    
- **Given $A$, find which cause $B_r$:**
    
    $$P(B_r\mid A)=\frac{P(B_r)P(A\mid B_r)}{\sum_i P(B_i)P(A\mid B_i)}$$



# CH3:

Below are **all probability/random-variable formulas shown in CH03**, separated into **general formulas** and **example-specific formulas**.

The file has some garbled OCR pages; I include only formulas that are clearly shown or clearly used.

## **A. General formulas and when to use them**

## **1. Discrete random variable and probability distribution**

### **Probability distribution**

$$f(x)=P(X=x)$$

**When to use:** For a **discrete** random variable $X$, to give the probability that $X$ equals a specific value $x$.

### **Conditions for a valid discrete probability distribution**

$$f(x)\ge 0$$

for every $x$ in the domain, and

$$\sum_x f(x)=1$$

**When to use:** To check whether a given function $f(x)$ can be a probability distribution.

### **Discrete cumulative distribution function (CDF)**

$$F(x)=P(X\le x)=\sum_{t\le x} f(t)$$

**When to use:** To find the probability that a discrete random variable is **at most** $x$, or to build the cumulative distribution.

### **Properties of a CDF**

$$F(-\infty)=0,\qquad F(\infty)=1$$

and if $a<b$, then

$$F(a)\le F(b)$$

**When to use:** To check whether a function can be a valid CDF. A CDF must go from 0 to 1 and be nondecreasing.

### **Recovering $f(x)$ from $F(x)$**

If the values are $x_1<x_2<\cdots<x_n$, then

$$f(x_1)=F(x_1)$$

and

$$f(x_i)=F(x_i)-F(x_{i-1}),\qquad i=2,3,\dots,n$$

**When to use:** When you are given a discrete CDF $F(x)$ and need the probability distribution $f(x)$.

## **2. Continuous random variable and probability density function**

### **Probability from a density**

$$P(a\le X\le b)=\int_a^b f(x)\,dx$$

**When to use:** For a **continuous** random variable with density $f(x)$, to find the probability that $X$ lies between $a$ and $b$. This is the area under the density curve.

### **Conditions for a valid probability density function**

$$f(x)\ge 0$$

for all real $x$, and

$$\int_{-\infty}^{\infty} f(x)\,dx=1$$

**When to use:** To check whether a function is a valid p.d.f., or to find an unknown constant $k$ in a density.

### **Continuous CDF**

$$F(x)=P(X\le x)=\int_{-\infty}^{x} f(t)\,dt$$

**When to use:** To find the cumulative probability for a continuous random variable, or to construct its CDF from its density.

### **Probability using the CDF**

$$P(a\le X\le b)=F(b)-F(a)$$

**When to use:** When you already have the CDF and want the probability of an interval.

### **Density from the CDF**

$$f(x)=\frac{dF(x)}{dx}$$

**When to use:** When you have $F(x)$ and need the density $f(x)$, where the derivative exists.

## **3. Mathematical expectation**

### **Expected value of a discrete random variable**

$$E(X)=\sum_x x\,f(x)$$

**When to use:** To find the long-run average / theoretical mean of a discrete random variable.

### **Expected value of a continuous random variable**

$$E(X)=\int_{-\infty}^{\infty} x\,f(x)\,dx$$

**When to use:** To find the mean of a continuous random variable from its density.

### **Expected value of $X^2$**

For a discrete random variable:

$$E(X^2)=\sum_x x^2 f(x)$$

For a continuous random variable:

$$E(X^2)=\int_{-\infty}^{\infty} x^2 f(x)\,dx$$

**When to use:** Needed to compute the variance using

$$\sigma^2=E(X^2)-[E(X)]^2$$

The file uses these forms in the variance examples.

## **4. Variance and standard deviation**

### **Variance**

$$\sigma^2=E(X^2)-[E(X)]^2$$

Equivalently, variance is the expected squared deviation from the mean.

**When to use:** To measure the spread/dispersion of a random variable around its mean.

### **Standard deviation**

$$\sigma=\sqrt{\sigma^2}$$

**When to use:** To express spread in the same units as $X$.

## **B. Example-specific formulas from the file**

These are formulas that appear inside particular examples. They are not general rules, but you may need them for the tutorial.

## **1. Four tosses of a balanced coin**

The random variable is

$$X=\text{total number of heads in 4 tosses}.$$

The file gives:

$$P(X=2)=\frac{6}{16}$$

$$P(X\ge 3)=P(X=3)+P(X=4)=\frac{4}{16}+\frac{1}{16}=\frac{5}{16}$$

**When to use:** For the specific example of four fair coin tosses and counting heads.

## **2. Sum of two fair dice**

Let

$$X=\text{sum of the two dice}.$$

Then

$$f(x)=\frac{6-\vert{}x-7\vert{}}{36},\qquad x=2,3,\dots,12$$

Examples:

$$P(X=7)=f(7)=\frac{6-\vert{}7-7\vert{}}{36}=\frac{6}{36}$$

$$P(X\ge 10)=f(10)+f(11)+f(12) =\frac{3}{36}+\frac{2}{36}+\frac{1}{36} =\frac{6}{36}$$

**When to use:** For the specific experiment of rolling two fair dice and letting $X$ be their sum.

## **3. Checking a discrete distribution**

$$f(x)=\frac{x+2}{25},\qquad x=1,2,3,4,5$$

The file checks:

$$f(1)+f(2)+f(3)+f(4)+f(5) =\frac{3}{25}+\frac{4}{25}+\frac{5}{25}+\frac{6}{25}+\frac{7}{25} =1$$

**When to use:** As an example of verifying the two conditions for a discrete probability distribution.

## **4. Continuous example: $f(x)=2x$ on $[0,1]$**

$$f(x)= \begin{cases} 2x, & 0\le x\le 1,\\ 0, & \text{otherwise}. \end{cases}$$

**Probability:**

  

$$P(0.2 < X \le 0.7) = \int_{0.2}^{0.7} 2x \, dx = \left[ x^2 \right]_{0.2}^{0.7} = 0.49 - 0.04 = 0.45$$

**Expected Value:**

  

$$E(X) = \int_0^1 x(2x) \, dx = 2 \int_0^1 x^2 \, dx = \frac{2}{3}$$

**Second Moment:**

  

$$E(X^2) = \int_0^1 x^2(2x) \, dx = 2 \int_0^1 x^3 \, dx = \frac{1}{2}$$

**Variance:**

  

$$\sigma^2 = E(X^2) - [E(X)]^2 = \frac{1}{2} - \left(\frac{2}{3}\right)^2 = \frac{1}{18}$$

**Standard Deviation:**

  

$$\sigma = \sqrt{\frac{1}{18}} \approx 0.2357$$

**When to use:** For this specific density example, and as a model for how to compute probabilities, mean, variance, and standard deviation for a continuous random variable.

  

## **5. Continuous Example: $f(x)=\frac{3}{16}(4-x^2)$ on $[0,2]$**

$$f(x)= \begin{cases} \frac{3}{16}(4-x^2), & 0 \le x \le 2, \\ 0, & \text{otherwise}. \end{cases}$$

**Probability:**

  

$$P(0 \le X \le 1) = \int_0^1 \frac{3}{16}(4-x^2) \, dx = \frac{11}{16}$$

$$P(X \ge 1) = 1 - P(X \le 1) = 1 - \frac{11}{16} = \frac{5}{16}$$

**CDF:**

  

$$F(x)= \begin{cases} 0, & x < 0, \\ \frac{3}{16}\left(4x - \frac{x^3}{3}\right), & 0 \le x \le 2, \\ 1, & x > 2. \end{cases}$$

**Using the CDF:**

  

$$P(X < 1) = F(1) = \frac{11}{16}$$

$$P(X \ge 1) = 1 - F(1) = \frac{5}{16}$$

$$P(0.5 < X < 1.5) = F(1.5) - F(0.5) = 0.9140625 - 0.3671875 = 0.546875$$

**When to use:** For this specific continuous density example and for practicing CDF calculations.

  

## **6. Finding $k$ in a Density**

$$f(x)= \begin{cases} k(4-x^2), & 0 \le x \le 2, \\ 0, & \text{otherwise}. \end{cases}$$

Use:

  

$$\int_0^2 k(4-x^2) \, dx = 1$$

The file computes:

  

$$\int_0^2 (4-x^2) \, dx = \left[ 4x - \frac{x^3}{3} \right]_0^2 = 8 - \frac{8}{3} = \frac{16}{3}$$

So:

  

$$k \cdot \frac{16}{3} = 1 \quad \Rightarrow \quad k = \frac{3}{16}$$

**When to use:** To determine an unknown normalizing constant so that a density integrates to 1.

  

## **7. Uniform Density Example**

$$f(x)= \begin{cases} 1, & 0 \le x \le 1, \\ 0, & \text{otherwise}. \end{cases}$$

The file illustrates:

  

$$E(X) = 0.5$$

**When to use:** As the simple uniform example on $[0,1]$.

  

## **8. Continuous “Accident on Freeway” Motivation**

For a 200-km freeway:

  

$$P(\text{accident on length } d) = \frac{d}{200}$$

$$P(\text{accident on } d_1 \text{ or } d_2) = \frac{d_1 + d_2}{200}$$

$$P(\text{accident on } d_1, d_2, d_3, \dots) = \frac{d_1 + d_2 + d_3 + \dots}{200}$$

**When to use:** As motivation for continuous probability: probability is proportional to length/area, and single points have probability 0.

## **C. Quick Summary: Which Formula to Use**

|**Goal**|**Formula**|
|---|---|
|**Discrete probability at $x$**|$f(x)=P(X=x)$|
|**Check discrete distribution**|$f(x)\ge0, \quad \sum_x f(x)=1$|
|**Discrete CDF**|$F(x)=\sum_{t\le x}f(t)$|
|**Get $f(x)$ from discrete $F(x)$**|$f(x_i)=F(x_i)-F(x_{i-1})$|
|**Continuous probability on interval**|$P(a\le X\le b)=\int_a^b f(x)\,dx$|
|**Check continuous density**|$f(x)\ge0, \quad \int_{-\infty}^{\infty}f(x)\,dx=1$|
|**Continuous CDF**|$F(x)=\int_{-\infty}^{x}f(t)\,dt$|
|**Probability from continuous CDF**|$P(a\le X\le b)=F(b)-F(a)$|
|**Density from CDF**|$f(x)=F'(x)$|
|**Mean, discrete**|$E(X)=\sum_x x f(x)$|
|**Mean, continuous**|$E(X)=\int_{-\infty}^{\infty}x f(x)\,dx$|
|**Variance**|$\sigma^2=E(X^2)-[E(X)]^2$|
|**Standard deviation**|$\sigma=\sqrt{\sigma^2}$|




# Tutorial 07 — Binomial Distribution Step-by-Step

## Key formulas

If

  

$$X \sim B(n, p),$$

then

  

$$P(X = k) = \binom{n}{k} p^k (1 - p)^{n - k}, \quad k = 0, 1, \dots, n$$

and

  

$$E(X) = np, \qquad \operatorname{Var}(X) = np(1 - p).$$

In R:

  

- Exact probability:
    
      
    
    $$P(X = k) = \texttt{dbinom(k, n, p)}$$
    
- Cumulative probability:
    
      
    
    $$P(X \le k) = \texttt{pbinom(k, n, p)}$$
    

# Exercise 1

> A taste test showed that 90% of customers enjoy the new beverage. Seven participants are randomly selected.
> 
>   

So:

  

$$p = 0.9, \qquad 1 - p = 0.1, \qquad n = 7.$$

## 1. Define the random variable $X$ and its distribution

Let

  

$$X = \text{number of the 7 participants who enjoy the flavor}.$$

Then

  

$$\boxed{X \sim B(n = 7,\; p = 0.9)}$$

and the possible values are

  

$$\boxed{x = 0, 1, 2, 3, 4, 5, 6, 7.}$$

The assumptions are:

  

- Each participant is independent.
    
      
    
- Each has the same probability $0.9$ of enjoying the flavor.
    
      
    

## 2. Expected value and variance

### Mean

$$E(X) = np = 7(0.9) = 6.3$$

$$\boxed{E(X) = 6.3}$$

### Variance

$$\operatorname{Var}(X) = np(1 - p) = 7(0.9)(0.1) = 0.63$$

$$\boxed{\operatorname{Var}(X) = 0.63}$$

So on average, about $6.3$ out of $7$ participants like the flavor.

  

## 3. Probabilities

First, compute the individual binomial probabilities:

  

$$P(X = k) = \binom{7}{k} (0.9)^k (0.1)^{7 - k}.$$

|**k**|**P(X=k)**|
|---|---|
|0|$0.0000001$|
|1|$0.0000063$|
|2|$0.0001701$|
|3|$0.0025515$|
|4|$0.0229635$|
|5|$0.1240029$|
|6|$0.3720087$|
|7|$0.4782969$|

Check:

  

$$\sum_{k=0}^7 P(X = k) = 1.$$

### a. All of them

“All of them” means $X = 7$.

  

$$P(X = 7) = \binom{7}{7}(0.9)^7(0.1)^0 = 0.4782969$$

$$\boxed{P(X = 7) \approx 0.4783}$$

R command:

  

R

```
dbinom(7, 7, 0.9)
```

### b. None of them

“None” means $X = 0$.

  

$$P(X = 0) = \binom{7}{0}(0.9)^0(0.1)^7 = 0.0000001$$

$$\boxed{P(X = 0) = 0.0000001}$$

R command:

  

R

```
dbinom(0, 7, 0.9)
```

# Page 2 probabilities

## a. At most 4

“At most 4” means $X \le 4$.

  

$$P(X \le 4) = P(X = 0) + P(X = 1) + P(X = 2) + P(X = 3) + P(X = 4)$$

$$P(X \le 4) = 0.0256915$$

$$\boxed{P(X \le 4) \approx 0.0257}$$

R command:

  

R

```
pbinom(4, 7, 0.9)
```

## b. More than 4

“More than 4” means $X > 4$ (or $X \ge 5$).

  

$$P(X > 4) = 1 - P(X \le 4)$$

$$P(X > 4) = 1 - 0.0256915 = 0.9743085$$

$$\boxed{P(X > 4) \approx 0.9743}$$

R command:

  

R

```
1 - pbinom(4, 7, 0.9)
```

## c. Less than 4

“Less than 4” means $X < 4$, which is the same as $X \le 3$.

  

$$P(X < 4) = P(X \le 3) = 0.002728$$

$$\boxed{P(X < 4) \approx 0.0027}$$

R command:

  

R

```
pbinom(3, 7, 0.9)
```

## d. At least 4

“At least 4” means $X \ge 4$.

  

$$P(X \ge 4) = 1 - P(X \le 3)$$

$$P(X \ge 4) = 1 - 0.002728 = 0.997272$$

$$\boxed{P(X \ge 4) \approx 0.9973}$$

R command:

  

R

```
1 - pbinom(3, 7, 0.9)
```

## e. Between 3 and 6 exclusive

“Exclusive” means do **not** include 3 and 6, so $3 < X < 6$.

  

Therefore, $X = 4$ or $X = 5$.

  

$$P(3 < X < 6) = P(X = 4) + P(X = 5)$$

$$= 0.0229635 + 0.1240029 = 0.1469664$$

$$\boxed{P(3 < X < 6) \approx 0.1470}$$

R command:

  

R

```
pbinom(5, 7, 0.9) - pbinom(3, 7, 0.9)
```

or

  

R

```
sum(dbinom(4:5, 7, 0.9))
```

## f. Between 3 and 6 inclusive

“Inclusive” means include both 3 and 6, so $3 \le X \le 6$.

  

Therefore, $X = 3, 4, 5, 6$.

  

$$P(3 \le X \le 6) = P(X = 3) + P(X = 4) + P(X = 5) + P(X = 6)$$

$$= 0.0025515 + 0.0229635 + 0.1240029 + 0.3720087$$

$$= 0.5215266$$

$$\boxed{P(3 \le X \le 6) \approx 0.5215}$$

R command:

  

R

```
pbinom(6, 7, 0.9) - pbinom(2, 7, 0.9)
```

or

R

```
sum(dbinom(3:6, 7, 0.9))
```

# Final answers summary

$$\boxed{X \sim B(7, 0.9), \quad x = 0, 1, \dots, 7}$$

$$\boxed{E(X) = 6.3}$$

$$\boxed{\operatorname{Var}(X) = 0.63}$$

$$\boxed{P(X = 7) \approx 0.4783}$$

$$\boxed{P(X = 0) = 0.0000001}$$

$$\boxed{P(X \le 4) \approx 0.0257}$$

$$\boxed{P(X > 4) \approx 0.9743}$$

$$\boxed{P(X < 4) \approx 0.0027}$$

$$\boxed{P(X \ge 4) \approx 0.9973}$$

$$\boxed{P(3 < X < 6) \approx 0.1470}$$

$$\boxed{P(3 \le X \le 6) \approx 0.5215}$$

## Important wording to remember

|**Phrase**|**Meaning**|
|---|---|
|at most 4|$X \le 4$|
|less than 4|$X < 4$, i.e. $X \le 3$|
|more than 4|$X > 4$, i.e. $X \ge 5$|
|at least 4|$X \ge 4$|
|between 3 and 6 exclusive|$3 < X < 6$, so $X = 4, 5$|
|between 3 and 6 inclusive|$3 \le X \le 6$, so $X = 3, 4, 5, 6$|




# CH4:
Here is a clear breakdown of **Slides 3, 4, and 5**:

---

### **Slide 3: Special Distributions Overview**
This slide introduces the main topic of the chapter: **probability distributions**—mathematical models that describe how likely different outcomes are in random experiments.

* It notes that the chapter focuses on major distributions used in statistics: **Binomial**, **Poisson**, and **Normal** distributions. 
*(Note: While Poisson is listed in this overview, the rest of this specific slide deck focuses on the Binomial Distribution, Normal Distribution, and the Central Limit Theorem.)*

---

### **Slide 4: Definition: Binomial Distribution**
This slide defines what a **Binomial Distribution** is and gives the formula used to calculate its probabilities.

#### **1. The Concept (When do we use it?)**
You use a binomial distribution when you are counting the **number of successes** and your experiment meets four key conditions:
1. **Fixed number of trials ($n$):** You know in advance how many times you are repeating the experiment (e.g., flipping a coin 10 times).
2. **Bernoulli trials:** Each individual trial has only **two possible outcomes**—labeled "success" (what you're counting) or "failure" (everything else).
3. **Independent trials:** The outcome of one trial does not affect the outcome of any other trial.
4. **Constant probability ($p$):** The probability of success stays the exact same on every single trial.

#### **2. The Formula (Probability Mass Function / PMF)**
Because the number of successes $X$ is a whole number ($0, 1, 2, \dots, n$), we use a **PMF** to find the probability of getting *exactly* $k$ successes:

$$P(X = k) = \binom{n}{k} p^k (1 - p)^{n - k}$$

Each part of this formula has a specific job:
* **$\binom{n}{k}$ ("$n$ choose $k$"):** Counts how many different orders/combinations you can arrange $k$ successes in $n$ trials (calculated as $\frac{n!}{k!(n-k)!}$).
* **$p^k$:** The probability of getting $k$ successes.
* **$(1 - p)^{n - k}$:** Since $(1 - p)$ is the probability of a single failure, this gives the probability that all the remaining $(n - k)$ trials are failures.

---

### **Slide 5: Notation for Binomial Distribution**
Instead of writing out "a binomial distribution with $n$ trials and probability $p$" every time, statisticians use a compact shorthand:

$$X \sim B(n, p)$$

* **$X$**: The random variable (what you are counting).
* **$\sim$**: Means **"follows"** or **"is distributed as."**
* **$B$**: Stands for **Binomial distribution**.
* **$(n, p)$**: The two parameters that completely define the distribution—the number of trials ($n$) and the probability of success per trial ($p$).

#### **Example on the Slide:**
Suppose you flip a fair coin **10 times** and count how many **heads** you get:
* Each flip is independent and has two outcomes (Heads = success, Tails = failure).
* Number of trials: $n = 10$
* Probability of heads on each flip: $p = 0.5$

So you write:
$$X \sim B(10, 0.5)$$
where $X$ represents the number of heads in 10 flips.

Slides **6 to 14** walk through a complete example of the **Binomial Distribution**—both by hand using the formula and using **R code**.

---

### **Slide 6: Example: Binomial Distribution**
This sets up the problem used for the next 8 slides:
* You flip a fair coin **10 times**, so:
  * Number of trials: $n = 10$
  * Probability of heads (success): $p = 0.5$
  * In shorthand: $X \sim B(10, 0.5)$
* It asks for four types of probabilities: **exact** ($=4$), **at most** ($\le 2$), **at least** ($\ge 7$), and **between** ($3 \le X \le 6$).

---

### **Slides 7 & 8: Question 1 — Getting Exactly 4 Heads**

* **Slide 7 (Math Solution):**
  We want $P(X = 4)$. Plugging $n = 10$, $k = 4$, and $p = 0.5$ into the binomial formula:
  $$P(X = 4) = \binom{10}{4}(0.5)^4(1 - 0.5)^6$$
  Since $1 - 0.5 = 0.5$, $(0.5)^4(0.5)^6$ combines to $(0.5)^{10}$. And $\binom{10}{4} = \frac{10!}{4!(10-4)!} = 210$.
  $$P(X = 4) = 210 \times (0.5)^{10} = \mathbf{0.2050781}$$
  *(About a 20.5% chance.)*

* **Slide 8 (R Code):**
  In R, **`dbinom(k, n, p)`** calculates the probability of an **exact** value $P(X = k)$ (the **`d`** stands for density/PMF):
  ```r
  dbinom(4, 10, 0.5)  # Output: 0.2050781
  ```

---

### **Slides 9 & 10: Question 2 — Getting At Most 2 Heads**

* **Slide 9 (Math Solution):**
  **"At most 2"** means $2$ or fewer ($0, 1,$ or $2$ heads), written as $P(X \le 2)$:
  $$P(X \le 2) = P(X = 0) + P(X = 1) + P(X = 2) = \mathbf{0.0546875}$$
  *(By hand, you would run the binomial formula three times for $k=0, 1, 2$ and add them together.)*

* **Slide 10 (R Code):**
  Instead of calculating and adding them one by one, R provides **`pbinom(k, n, p)`**, which gives the **cumulative probability** $P(X \le k)$ (automatically summing from $0$ up to $k$):
  ```r
  pbinom(2, n, p)  # Output: 0.0546875
  ```

---

### **Slides 11 & 12: Question 3 — Getting At Least 7 Heads**

* **Slide 11 (Math Solution):**
  **"At least 7"** means $7$ or more ($7, 8, 9,$ or $10$ heads), written as $P(X \ge 7)$:
  $$P(X \ge 7) = P(X = 7) + P(X = 8) + P(X = 9) + P(X = 10)$$
  Using the **complement rule** ($1$ minus everything we *don't* want):
  $$P(X \ge 7) = 1 - P(X \le 6) = \mathbf{0.171875}$$
  > **Important detail:** Notice it subtracts $P(X \le \mathbf{6})$, **not** $P(X \le 7)$. Because $X$ only takes whole numbers, the opposite of $\{7, 8, 9, 10\}$ is $\{0, 1, 2, 3, 4, 5, 6\}$.

* **Slide 12 (R Code):**
  Since `pbinom` only calculates "$\le$" (less than or equal to), we use `1 - pbinom(6, n, p)` to get $P(X \ge 7)$:
  ```r
  1 - pbinom(6, n, p)  # Output: 0.171875
  ```

---

### **Slides 13 & 14: Question 4 — Getting Between 3 and 6 Heads**

* **Slide 13 (Math Solution):**
  **"Between 3 and 6"** (inclusive) means $3, 4, 5,$ or $6$ heads, written as $P(3 \le X \le 6)$:
  $$P(3 \le X \le 6) = P(X = 3) + P(X = 4) + P(X = 5) + P(X = 6)$$
  Using cumulative probabilities, you take everything up to $6$ and subtract everything below $3$ (which is $0, 1, 2$):
  $$P(3 \le X \le 6) = P(X \le 6) - P(X \le 2) = \mathbf{0.8173828}$$
  > **Important detail:** Notice it subtracts $P(X \le \mathbf{2})$, **not** $P(X \le 3)$, because we want to *keep* $X = 3$ in our range.

* **Slide 14 (R Code):**
  We subtract the two `pbinom` calls in R:
  ```r
  pbinom(6, n, p) - pbinom(2, n, p)  # Output: 0.8173828
  ```

---

### **Quick Cheat Sheet from Slides 6–14**
| Phrase | Math Notation | R Code |
| :--- | :--- | :--- |
| **Exactly** $k$ | $P(X = k)$ | `dbinom(k, n, p)` |
| **At most** $k$ | $P(X \le k)$ | `pbinom(k, n, p)` |
| **At least** $k$ | $P(X \ge k) = 1 - P(X \le k-1)$ | `1 - pbinom(k - 1, n, p)` |
| **Between** $a$ and $b$ | $P(a \le X \le b) = P(X \le b) - P(X \le a-1)$ | `pbinom(b, n, p) - pbinom(a - 1, n, p)` |


In the Binomial Distribution ($X \sim B(n, p)$), lowercase **$p$** is the **probability of success on a single trial**.

How you get $p$ depends on the problem:

### 1. From the wording of the problem (Most common)
Usually, the problem gives you $p$ directly as a decimal or a percentage:
* **Example from Slide 18:** *"the probability is **0.80** that any one of them will recover"* $\rightarrow$ **$p = 0.80$**.
* If it's given as a **percentage** (e.g., *"35% of people pass"*), divide by 100 $\rightarrow$ **$p = 0.35$**.

### 2. From standard/equally likely outcomes (like coins or dice)
If the problem mentions a "fair" object without writing the number, you calculate it for **one single trial**:
$$p = \frac{\text{Number of ways to get a success}}{\text{Total possible outcomes}}$$

* **Example from Slides 5–6 (Fair coin):** A coin has 2 sides (Heads, Tails). Getting Heads is 1 out of 2 outcomes $\rightarrow$ **$p = \frac{1}{2} = 0.5$**.
* **Fair 6-sided die (rolling a 5):** 1 out of 6 outcomes $\rightarrow$ **$p = \frac{1}{6} \approx 0.1667$**.

### 3. From a sample (later in the slides — Slide 74)
If you don't know the true $p$ and are estimating it from collected data, you use the sample proportion ($\hat{p}$):
$$\hat{p} = \frac{x}{n} = \frac{\text{Number of successes observed}}{\text{Total sample size}}$$

---

### Quick Tip: Lowercase $p$ vs. Capital $P$
* **Lowercase $p$**: Probability of success in **one trial** (e.g., $p = 0.5$ for one coin flip).
* **Capital $P$** (like $P(X = 4)$): The **final answer** you calculate using the binomial formula for all $n$ trials together (e.g., $P(X = 4) = 0.2050781$ for 10 coin flips).



Here is a clear explanation of slides **20, 21, 22, 28, 29, 30, and 31**:

---

### **Slides 20 & 21: Mean, Variance, and Standard Deviation (Binomial Example)**
*(Context from Slide 18: 10 people have a tropical disease, so $n = 10$, and each person has a recovery probability of $p = 0.80$.)*

#### **Slide 20: Expected Number of Recoveries (Mean)**
* **Formula:** For any binomial distribution, the expected value (average) is:
  $$\mathbb{E}(X) = n \cdot p$$
* **Calculation:**
  $$\mathbb{E}(X) = 10 \cdot 0.80 = 8$$
* **Meaning:** If you observe groups of 10 patients like this over and over, **on average, 8 out of 10 people** are expected to recover.

#### **Slide 21: Variance and Standard Deviation**
These measure how much the actual number of recoveries tends to spread out or vary from the average of 8:
* **Variance ($\sigma^2$):**
  $$\sigma^2 = n \cdot p \cdot (1 - p) = 10 \cdot 0.80 \cdot (1 - 0.80) = 10 \cdot 0.80 \cdot 0.20 = \mathbf{1.6}$$
* **Standard Deviation ($\sigma$):** Simply the square root of the variance (so it is back in the original units—number of people):
  $$\sigma = \sqrt{1.6} \approx \mathbf{1.26}$$
* **Meaning:** Typically, the number of recoveries will be around $8$, give or take roughly $1.26$ people.

---

### **Slide 22: Definition: Normal Distribution**
This slide switches from the *Binomial* distribution (counting whole numbers) to the **Normal Distribution** (also called the **Gaussian distribution**).

* **What it is:** A **continuous** probability distribution (used for measurements like height, time, weight, or radiation that can take any decimal value) forming a symmetric bell-shaped curve where data clusters around the mean.
* **The Formula (PDF — Probability Density Function):**
  $$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x - \mu)^2}{2\sigma^2}}$$
  *(Note: You generally don't compute this formula by hand—instead, you use R or Z-tables to find areas under this curve.)*
* **Parameters:**
  * **$\mu$ (mu):** The **mean** (determines the center/peak of the bell curve).
  * **$\sigma$ (sigma):** The **standard deviation** (determines how wide or narrow the bell curve is).
* **Notation:** $X \sim N(\mu, \sigma)$ *(Note: "donte" on the slide is a typo for "denote". Also keep in mind that this course writes $N(\mu, \sigma)$ using the standard deviation $\sigma$ as the second number).*

---

### **Slides 28, 29, 30 & 31: Normal Distribution Example (Cosmic Radiation)**

#### **Slide 28: The Problem**
* Cosmic radiation exposure ($X$) on a flight is normally distributed with:
  * Mean: $\mu = 4.35\text{ mrem}$
  * Standard deviation: $\sigma = 0.59\text{ mrem}$
* **Question:** What is the probability a person is exposed to **less than $5.20\text{ mrem}$**?

#### **Slide 29: Setting up the Math**
* You translate "less than $5.20$" into probability notation:
  $$P(X < 5.20)$$
  where $X \sim N(4.35, 0.59)$.
  *(Tip: Because the normal distribution is continuous, $P(X < 5.20)$ and $P(X \le 5.20)$ give the exact same answer—the probability of landing on one infinitely exact point like $5.200000\dots$ is $0$.)*

#### **Slide 30: R Solution**
* In R, **`pnorm(x, mean, sd)`** calculates the cumulative probability **$P(X < x)$**—meaning the area under the normal curve to the **left** of $x$:
  ```r
  probability <- pnorm(5.2, mean = 4.35, sd = 0.59)
  ```
* **Output:** `0.9250682` (about a **$92.51\%$** chance that exposure is less than $5.20\text{ mrem}$).

#### **Slide 31: Visual Graph of the Solution**
This plot shows what `pnorm(5.2, mean = 4.35, sd = 0.59)` actually computed:
* In continuous distributions, **probability = area under the curve** (and the total area under the whole curve is $1$).
* The vertical line in the middle is the mean **$\mu = 4.35$**.
* Notice the **`.5`** printed inside the curve: because the curve is symmetric, exactly **$0.5$ ($50\%$)** of the area is to the left of $4.35$.
* The **shaded gray region** goes from the far left all the way up to **$5.20$**.
* The **`0.9251`** label represents that **entire shaded gray area** ($0.9250682$ rounded to 4 decimal places).


Slides **32 to 40** cover a complete **Normal Distribution** problem with four different question types—including how to work "backwards" from a percentage using R.

*(Note: Slides 35–38 solve questions 2 and 3 in reverse order compared to how they are listed on Slide 32.)*

---

### **Slide 32: Normal Distribution Problem**
This sets up the scenario:
* A product's lifetime ($X$) follows a normal distribution with:
  * Mean: $\mu = 20,000\text{ hours}$
  * Standard deviation: $\sigma = 2,500\text{ hours}$
  * Shorthand: $X \sim N(20000, 2500)$
* Notice the four types of questions asked:
  1. **Less than** $16,000$ hours
  2. **More than** $22,000$ hours
  3. **Between** $18,000$ and $21,000$ hours
  4. **Finding a cutoff value** (hours) given a $5\%$ failure rate.

---

### **Slides 33 & 34: Question 1 — Less Than 16,000 Hours**
* **Slide 33 (Math Setup):**
  We want the proportion (probability) lasting less than $16,000$ hours:
  $$P(X < 16,000) = 0.0548$$
* **Slide 34 (R Code):**
  Since **`pnorm`** directly gives the area to the **left** ($<$), we plug in the value, mean, and standard deviation:
  ```r
  pnorm(16000, mean = 20000, sd = 2500)  # Output: 0.0548
  ```
  **Meaning:** About **$5.48\%$** of the products are expected to fail before $16,000$ hours.

---

### **Slides 35 & 36: Question 3 — Between 18,000 and 21,000 Hours**
* **Slide 35 (Math Setup):**
  We want $P(18,000 < X < 21,000)$. Because cumulative probability always measures from the far left ($-\infty$), you take everything below $21,000$ and subtract the part below $18,000$:
  $$P(18,000 < X < 21,000) = P(X < 21,000) - P(X < 18,000) = 0.4435$$
* **Slide 36 (R Code):**
  ```r
  pnorm(21000, mean = 20000, sd = 2500) - pnorm(18000, mean = 20000, sd = 2500)
  # Output: 0.4435
  ```
  **Meaning:** There is a **$44.35\%$** probability that a product lasts between $18,000$ and $21,000$ hours.

---

### **Slides 37 & 38: Question 2 — More Than 22,000 Hours**
* **Slide 37 (Math Setup):**
  We want the area to the **right** of $22,000$, which is $P(X > 22,000)$. Since total area under the curve equals $1$, we use the **complement rule**:
  $$P(X > 22,000) = 1 - P(X \le 22,000) = 0.2119$$
  > **Key difference from Binomial:** In a continuous Normal distribution, you keep the exact number **$22,000$** (you do **not** change it to $21,999$ like we did with whole numbers in Binomial).
* **Slide 38 (R Code):**
  ```r
  1 - pnorm(22000, mean = 20000, sd = 2500)  # Output: 0.2119
  ```
  **Meaning:** There is a **$21.19\%$** chance a product lasts longer than $22,000$ hours.

---

### **Slides 39 & 40: Question 4 — Warranty Period for 5% Failure Rate**
This question works **in reverse** compared to the first three:
* In Questions 1–3, you were given **hours** and asked to find a **probability**.
* Here, you are given a **probability ($5\% = 0.05$)** and asked to find the **hours ($X_{\text{warranty}}$)**.

* **Slide 39 (Math Setup):**
  "Only $5\%$ of products fail *before* the warranty ends" means the area to the left of the warranty period is $0.05$:
  $$P(X < X_{\text{warranty}}) = 0.05$$

* **Slide 40 (R Code):**
  To go backwards from a probability to a value, R uses **`qnorm`** (**`q`** = quantile, the inverse of `pnorm`):
  ```r
  qnorm(0.05, mean = 20000, sd = 2500)  # Output: 15887.5 hours
  ```
  *(Note: `qnorm` always expects the area to the **left**—here $0.05$ represents the bottom $5\%$ that fail early.)*
  **Meaning:** If the company sets the warranty at **$15,887.5$ hours**, only $5\%$ of products will fail before the warranty expires.

---

### **Quick R Summary (`pnorm` vs. `qnorm`)**
| What you know | What you want | R Function |
| :--- | :--- | :--- |
| Value $x$ (hours) | Probability $P(X < x)$ | **`pnorm(x, mean, sd)`** |
| Value $x$ (hours) | Probability $P(X > x)$ | **`1 - pnorm(x, mean, sd)`** |
| Two values $a, b$ | Probability $P(a < X < b)$ | **`pnorm(b, mean, sd) - pnorm(a, mean, sd)`** |
| Left-tail probability $p$ | Value $x$ (hours) | **`qnorm(p, mean, sd)`** |


Great questions—these are two of the most common points of confusion in statistics! Here is the breakdown for both:

---

### 1. Why NO `x - 1` in `pnorm` (unlike `pbinom`)?

The difference comes down to **Discrete (whole numbers)** vs. **Continuous (decimals/smooth measurements)**:

#### **Binomial (`pbinom`) is Discrete (jumps by 1)**
With coin flips, you can only get whole numbers: $0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10$. There is nothing between $6$ and $7$ (you can't get $6.5$ heads).
* Each whole number has its own block of probability.
* If you want $P(X \ge 7)$, you want to **keep $7$** and remove $0$ through $6$. That's why you do `1 - pbinom(6, ...)` (using $7 - 1 = 6$).
* Same for $P(3 \le X \le 6)$: to **keep $3$**, you only remove $0, 1, 2$, so you use `pbinom(6, ...) - pbinom(2, ...)` (using $3 - 1 = 2$).

#### **Normal (`pnorm`) is Continuous (smooth line with decimals)**
Product lifetime can be **any decimal**: $21,999.1$ hours, $21,999.99$ hours, $22,000.01$ hours, etc.

1. **If you did `x - 1` (like `21999`), you would miss a whole 1-hour gap!** You would accidentally include products lasting $21,999.5$ hours when the question asked for *more than* $22,000$ hours.
2. **At an exact single point, probability is $0$:** On a smooth bell curve, probability is **area**. A single exact point like $X = 22,000.0000\dots$ is just a thin vertical line with **zero width**, so its area is **$0$** ($P(X = 22,000) = 0$).
   * That means for Normal distributions:
     $$P(X > 22,000) \text{ is the EXACT same as } P(X \ge 22,000)$$
   * So in `1 - pnorm(22000, ...)`, subtracting $P(X \le 22,000)$ does **not** lose any probability at $22,000$.
   * Similarly, in `pnorm(21000, ...) - pnorm(18000, ...)`, subtracting `pnorm(18000)` removes everything below $18,000$ without cutting off any probability at $18,000$ itself.

*(Side note on `dbinom` vs `dnorm`: Because a single point has $0$ probability in a continuous distribution, you **never** use `dnorm` to find a probability like you used `dbinom` for "exactly 4 heads"—you always use `pnorm` for intervals/areas!)*

---

### 2. In `qnorm(0.05, mean, sd)`, is the result the "fail"?

**No—the result (`15887.5`) is the TIME in hours (the warranty length), not the failure rate.**

Look at what goes **in** and what comes **out** of `qnorm`:
* **Input (`0.05`):** This is the **5% failure probability** you put *into* the function (meaning: *"I only want $5\%$ of products to fail before this time"*).
* **Output (`15887.5`):** This is the **cutoff lifetime in hours** that `qnorm` gives back to you.

**What `15887.5 hours` actually means:**
* **$5\%$** of products will fail **before** reaching $15,887.5$ hours ($P(X < 15,887.5) = 0.05$).
* **$95\%$** of products will last **longer** than $15,887.5$ hours.

So to keep warranty failures down to only $5\%$, the company should set the warranty period to **$15,887.5$ hours** (about $15,888$ hours).


Slides **41 to 51** introduce the **Standard Normal Distribution ($Z$)** and then re-solve the exact same product-lifetime problem from Slide 32—this time using **z-scores and the standard normal table** (the method you usually need for written exams without a computer).

---

### **Slides 41 & 42: The Standard Normal Distribution ($Z$)**
* **Slide 41 (Definition):**
  The **Standard Normal Distribution** is simply a normal distribution with:
  * Mean: $\mu = 0$
  * Standard deviation: $\sigma = 1$
  * Shorthand: **$Z \sim N(0, 1)$** (we use the letter **$Z$** instead of $X$ for this special distribution).

* **Slide 42 (Properties & Why We Use It):**
  * **Symmetric around $0$:** Half the area ($0.5$) is below $0$, and half is above $0$. Total area under the curve $= 1$.
  * **68–95 Rule:** About **$68\%$** of values fall within $1$ standard deviation of the mean ($-1 \le Z \le 1$), and about **$95\%$** fall within $2$ standard deviations ($-2 \le Z \le 2$).
  * **Why it matters (z-score transformation):** Every normal distribution has a different $\mu$ and $\sigma$, so you can't print a separate probability table for every single problem. Instead, we convert any $X$ into a **z-score**, which tells you *how many standard deviations* $X$ is away from the mean:
    $$z = \frac{x - \mu}{\sigma}$$

---

### **Slide 43: The Problem (Repeated)**
This is the same setup as Slide 32:
* Product lifetime $X \sim N(20000, 2500)$ ($\mu = 20,000$, $\sigma = 2,500$).
* Now we solve all 4 questions by converting hours ($X$) into **z-scores ($Z$)**.

---

### **Slides 44 & 45: Question 1 — Less Than 16,000 Hours**
* **Slide 44 (Z-Score Method):**
  1. Convert $x = 16,000$ to a z-score:
     $$z = \frac{16,000 - 20,000}{2,500} = -1.6$$
     *(This means $16,000$ hours is $1.6$ standard deviations **below** the mean.)*
  2. Look up $-1.6$ in the standard normal (Z) table:
     $$P(Z < -1.6) \approx \mathbf{0.0548}$$
* **Slide 45 (R Code):**
  ```r
  pnorm(-1.6)  # Output: 0.0548
  ```
  *Notice there is no `mean` or `sd` inside `pnorm(-1.6)` because R automatically uses `mean = 0, sd = 1` (the $Z$ distribution) by default!*

---

### **Slides 46 & 47: Question 2 — Greater Than 22,000 Hours**
* **Slide 46 (Z-Score Method):**
  1. Convert $x = 22,000$ to a z-score:
     $$z = \frac{22,000 - 20,000}{2,500} = 0.8$$
  2. Look up $0.8$ in the Z-table ($P(Z < 0.8) \approx 0.7881$) and subtract from $1$ since we want **greater than**:
     $$P(Z > 0.8) = 1 - P(Z < 0.8) \approx 1 - 0.7881 = \mathbf{0.2119}$$
* **Slide 47 (R Code — ⚠️ Slide Typo Alert!):**
  The slide prints `1 - pnorm(22000)`, which is a **typo in the slide**. If you run `1 - pnorm(22000)` in R without specifying `mean = 20000, sd = 2500`, R gives `0` (not `0.2119`).
  * Using the z-score from Slide 46, the R code should be:
    ```r
    1 - pnorm(0.8)  # Output: 0.2119
    ```

---

### **Slides 48 & 49: Question 3 — Between 18,000 and 21,000 Hours**
* **Slide 48 (Z-Score Method):**
  1. Convert **both** numbers to z-scores:
     $$z_{18,000} = \frac{18,000 - 20,000}{2,500} = -0.8$$
     $$z_{21,000} = \frac{21,000 - 20,000}{2,500} = 0.4$$
  2. Look up both in the Z-table and subtract:
     $$P(-0.8 < Z < 0.4) = P(Z < 0.4) - P(Z < -0.8) \approx 0.6554 - 0.2119 = \mathbf{0.4435}$$
* **Slide 49 (R Code — ⚠️ Slide Typo Alert!):**
  Again, the slide prints `pnorm(21000) - pnorm(18000)`, which is a copy-paste typo (missing the mean/sd). Using the z-scores from Slide 48, it should be:
  ```r
  pnorm(0.4) - pnorm(-0.8)  # Output: 0.4435
  ```

---

### **Slides 50 & 51: Question 4 — Warranty Period for 5% Failure Rate**
* **Slide 50 (Reverse Z-Score Method):**
  We know the bottom **$5\%$ ($0.05$)** is to the left of our warranty cutoff:
  1. **Find the z-score for $0.05$:** Looking inside the Z-table for an area of $0.05$, we get:
     $$z = -1.645$$
  2. **Convert $z$ back into hours ($X$):** Rearranging $z = \frac{X - \mu}{\sigma}$ gives **$X = \mu + z \cdot \sigma$**:
     $$X_{\text{warranty}} = 20,000 + (-1.645) \cdot 2,500 = 20,000 - 4,112.5 = \mathbf{15,887.5}$$
     So the warranty should be set at about **$15,888$ hours**.
* **Slide 51 (R Code — ⚠️ Slide Typo Alert!):**
  The slide prints `qnorm(0.05)` and claims the output is `15887.5`. In reality:
  * `qnorm(0.05)` alone gives the **z-score** **`-1.644854`** ($\approx -1.645$).
  * To get the hours using that z-score, you run:
    ```r
    20000 + qnorm(0.05) * 2500  # or qnorm(0.05, mean = 20000, sd = 2500)
    ```



Both methods give you the **exact same answer**—the only difference is **how** you get there and **what tools** you need.

---

### 1. The Core Difference

* **Previous Method (Slides 32–40) — Direct $X$ Method:**
  You keep the original units (like `16,000` hours) and let R handle the mean (`20000`) and standard deviation (`2500`) directly:
  ```r
  pnorm(16000, mean = 20000, sd = 2500)  # -> 0.0548
  ```

* **This Method (Slides 41–51) — Z-Score Method:**
  You **first** convert the original value into a **z-score** (number of standard deviations away from the mean), which puts everything onto the Standard Normal curve ($\mu = 0, \sigma = 1$):
  $$z = \frac{16,000 - 20,000}{2,500} = -1.6$$
  And **then** find the probability using a printed **Z-table** (or `pnorm(-1.6)`):
  $$P(Z < -1.6) = 0.0548$$

---

### 2. Why do we even need the Z-score method?

If R can already calculate `pnorm(16000, mean = 20000, sd = 2500)` in one step, why learn z-scores?

1. **For Exams / By-Hand Calculations (No R):**
   Printed textbooks and exam sheets only give you **one** table—the Standard Normal ($Z$) table for $\mu = 0, \sigma = 1$. There is no printed table for $\mu = 20,000, \sigma = 2,500$. So by hand, you **must** convert to a z-score first to use the table.
2. **To Compare Different Things:**
   A z-score removes the units (hours, kg, test points). If you got $z = +2.0$ on a Math test and $z = +1.0$ on a Physics test, you immediately know you performed relatively better in Math, even if the two tests had completely different grading scales.
3. **Accuracy:**
   * **Direct R method** is exact (no rounding in the middle).
   * **Z-table method** sometimes has tiny rounding differences (for example, $z = -1.645$ gives `15,887.5` hours by hand, whereas exact R gives `15,887.87` hours).

---

### Quick Summary

| | Previous Method (Direct) | This Method (Z-Score) |
| :--- | :--- | :--- |
| **Numbers used** | Original units (hours, mrem) | Standardized ($Z$, mean $0$, sd $1$) |
| **Extra step?** | No | Yes ($z = \frac{x-\mu}{\sigma}$) |
| **Best for** | Using **R** / software | **Exams / by hand** with a Z-table |
| **Final probability** | Same! | Same! |


Slides **54** and **56 to 59** introduce the **Central Limit Theorem (CLT)**—one of the most important ideas in statistics—and walk through a full example of how to use it.

---

### **Slide 54: Definition: Central Limit Theorem (CLT)**

Until now, we looked at a **single** item or person ($X$). Now we are looking at the **average of a sample** of $n$ items ($\bar{X}$).

#### **What the CLT says in plain English:**
Even if the original population is **not** normally distributed (it could be skewed, lopsided, or unknown), as long as your **sample size $n$ is large enough** (typically $n \ge 30$):
1. The distribution of the **sample mean $\bar{X}$** will look like a **Normal distribution**.
2. The larger $n$ gets, the closer it gets to a perfect bell curve.

#### **The Formula on Slide 54:**
$$\frac{\bar{X} - \mu}{\sigma / \sqrt{n}} \rightarrow N(0, 1)$$

Look closely at how similar this is to the z-score formula from earlier:
* **Single value ($X$):** $Z = \dfrac{X - \mu}{\sigma}$
* **Sample mean ($\bar{X}$):** $Z = \dfrac{\bar{X} - \mu}{\sigma / \sqrt{n}}$

> **Why divide $\sigma$ by $\sqrt{n}$?**
> Averages are much less spread out than individual values. For example, one student might score very high or very low on a test, but the *average* of 36 students will stay much closer to the true mean. $\frac{\sigma}{\sqrt{n}}$ is called the **standard error** of the sample mean.

---

### **Slide 56: Problem: Soft-Drink Vending Machine**
* A vending machine dispenses drinks with:
  * Population mean: $\mu = 200\text{ mL}$
  * Population standard deviation: $\sigma = 15\text{ mL}$
  * Sample size: $n = 36$ drinks
* *Notice the problem does **not** say individual drinks are normally distributed!* That's why we rely on the Central Limit Theorem.
* **Questions:**
  1. What is the distribution of the sample mean $\bar{X}$?
  2. What is the probability that the **average** ($\bar{X}$) of $36$ drinks is **at least $204\text{ mL}$**?

---

### **Slide 57: Solution — Part 1 (Distribution of $\bar{X}$)**
By the Central Limit Theorem (since $n = 36$ is large enough):
1. **Mean of $\bar{X}$** stays the same as the population mean:
   $$\mu_{\bar{X}} = \mu = 200$$
2. **Standard deviation of $\bar{X}$ (Standard Error)** shrinks by $\sqrt{n}$:
   $$\sigma_{\bar{X}} = \frac{\sigma}{\sqrt{n}} = \frac{15}{\sqrt{36}} = \frac{15}{6} = \mathbf{2.5}$$

Therefore, the sample mean follows a normal distribution:
$$\bar{X} \sim N(200, 2.5)$$

---

### **Slide 58: Solution — Part 2 (Probability that $\bar{X} \ge 204$)**
Now we solve it just like a normal distribution problem, using $\sigma_{\bar{X}} = 2.5$ instead of $15$:

1. **Convert $204$ to a z-score:**
   $$Z = \frac{204 - 200}{2.5} = \frac{4}{2.5} = 1.6$$
2. **Find $P(Z \ge 1.6)$ using the complement rule and Z-table:**
   $$P(\bar{X} \ge 204) = P(Z \ge 1.6) = 1 - P(Z < 1.6) = 1 - 0.9452 = \mathbf{0.0548}$$

**Meaning:** There is only about a **$5.48\%$** chance that the average of 36 drinks will be $204\text{ mL}$ or more.

---

### **Slide 59: R Solution**
This slide shows **both** ways to compute the exact same answer in R (just like we compared earlier!):

1. **Using the z-score ($1.6$):**
   ```r
   1 - pnorm(1.6)
   ```
2. **Direct method (letting R compute $\sigma/\sqrt{n}$ inside `sd`):**
   ```r
   1 - pnorm(204, mean = 200, sd = 15 / sqrt(36))
   ```

Both give the output **`0.0548`** (rounded from `0.054799`).

> **Key takeaway for R:** Whenever a question asks about the **sample mean ($\bar{X}$)** of $n$ items instead of a single item, remember to set **`sd = sigma / sqrt(n)`**!



Slides **60 to 66** walk through another full example of the **sampling distribution of the sample mean ($\bar{X}$)**—this time solving all three probability types (**less than**, **greater than**, and **between**) in R.

---

### **Slide 60: Mean Distribution Problem**
This sets up the scenario:
* Individual light bulb lifetimes are normally distributed with:
  * Population mean: $\mu = 10,000\text{ hours}$
  * Population standard deviation: $\sigma = 1,200\text{ hours}$
* You take random samples of **$n = 49$ light bulbs** and look at the **sample mean lifetime ($\bar{X}$)**.
* Because we are dealing with the **average** of $49$ bulbs (not 1 single bulb), the distribution of $\bar{X}$ has:
  * Mean: $\mu_{\bar{X}} = \mu = 10,000$
  * Standard Error (standard deviation of $\bar{X}$):
    $$\sigma_{\bar{X}} = \frac{\sigma}{\sqrt{n}} = \frac{1,200}{\sqrt{49}} = \frac{1,200}{7} \approx \mathbf{171.43}$$

---

### **Slides 61 & 62: Question 1 — Sample Mean Less Than 9,800 Hours**
* **Slide 61 (Setup):**
  We want $P(\bar{X} < 9,800)$ using $\mu_{\bar{X}} = 10,000$ and $\sigma_{\bar{X}} = 171.43$.
* **Slide 62 (R Code):**
  ```r
  mean <- 10000
  sd <- 1200 / sqrt(49)       # Standard error for sample mean (~171.43)
  threshold <- 9800
  probability <- pnorm(threshold, mean = mean, sd = sd)
  ```
  * Here, `pnorm` computes the area to the **left** of $9,800$ using the standard error `1200 / sqrt(49)`.

---

### **Slides 63 & 64: Question 2 — Sample Mean Greater Than 10,200 Hours**
* **Slide 63 (Setup):**
  We want the area to the **right** of $10,200$, so we use the complement rule:
  $$P(\bar{X} > 10,200) = 1 - P(\bar{X} \le 10,200)$$
* **Slide 64 (R Code):**
  ```r
  probability <- 1 - pnorm(10200, mean = 10000, sd = 1200 / sqrt(49))
  ```
  * **Symmetry Tip:** Notice that $9,800$ is $200$ hours *below* the mean ($10,000$), and $10,200$ is $200$ hours *above* the mean. Because the normal curve is symmetric, **Question 1 and Question 2 have the exact same probability**!

---

### **Slides 65 & 66: Question 3 — Sample Mean Between 9,900 and 10,100 Hours**
* **Slide 65 (Setup):**
  To get the probability *between* two values, subtract the smaller cumulative probability from the larger one:
  $$P(9,900 < \bar{X} < 10,100) = P(\bar{X} < 10,100) - P(\bar{X} < 9,900)$$
* **Slide 66 (R Code):**
  ```r
  pnorm(10100, mean = 10000, sd = 1200 / sqrt(49)) -
    pnorm(9900, mean = 10000, sd = 1200 / sqrt(49))
  ```

---

### ⚠️ **Heads-Up About the Output Numbers on Slides 62, 64, and 66**
The **R code** on these slides is **100% correct**, but the **Output boxes** printed on the slides have typos (likely left over from an earlier draft with different numbers):

| Slide | Question | Printed on Slide | Actual R Output for $n = 49$ |
| :--- | :--- | :--- | :--- |
| **Slide 62** | $P(\bar{X} < 9,800)$ | `0.1587` | **`0.1217`** |
| **Slide 64** | $P(\bar{X} > 10,200)$ | `0.1587` | **`0.1217`** |
| **Slide 66** | $P(9,900 < \bar{X} < 10,100)$ | `0.4753` | **`0.4404`** |

*(Why? Because $z = \frac{9800 - 10000}{1200/7} = -1.17$, which gives $0.1217$. If you run the exact R code on your computer, you'll get `0.1217`, `0.1217`, and `0.4404`—so don't worry if your RStudio doesn't match the slide's printed output!)*


Slides **67 to 70** explain what to do when the **population standard deviation ($\sigma$) is unknown**—and how your sample size ($n < 30$ vs. $n > 30$) decides whether you use a **t-distribution** or a **Z (Normal) distribution**.

---

### **Slide 67: Sampling Distribution When $\sigma$ is Unknown and $n < 30$**

In real life, you usually **don't** know the true population standard deviation ($\sigma$). Instead, you only have the **sample standard deviation ($S$)** calculated from your sample.

When you replace $\sigma$ with $S$ and your sample is **small ($n < 30$)**, there is extra uncertainty, so the standardized score does **not** follow a Normal ($Z$) distribution—it follows a **t-distribution**:

$$T = \frac{\bar{X} - \mu}{S / \sqrt{n}}$$

with **$n - 1$ degrees of freedom ($df$)**.

* **When do you use this theorem? (All 3 conditions):**
  1. Sample size is small (**$n < 30$**).
  2. Population standard deviation **$\sigma$ is unknown** (you only know sample $s$).
  3. The sample comes from a **normally distributed population**.
* **What is the t-distribution?**
  It looks like a bell curve centered at $0$ (just like $Z$), but with **wider/heavier tails** to account for the extra uncertainty of estimating $\sigma$ from a small sample. The exact shape depends on the **degrees of freedom ($df = n - 1$)**.

---

### **Slide 68: Example — Gasoline Consumption**
* **Given information:**
  * Sample size: $n = 16$ runs (Notice: **$n < 30$**)
  * Sample mean: $\bar{x} = 16.4\text{ gallons}$
  * Sample standard deviation: $s = 2.1\text{ gallons}$ (Notice: **$\sigma$ is unknown**; we only have $s$!)
* **Claim to test:** Is the average gasoline consumption **greater than $12.0$** gallons per hour ($\mu = 12.0$)?

Because **$n < 30$** and **$\sigma$ is unknown**, we must use the **t-distribution** with $df = 16 - 1 = \mathbf{15}$.

---

### **Slide 69: Solution — Calculating the $t$-Statistic**

1. **Calculate the $t$-statistic:**
   $$T = \frac{\bar{x} - \mu}{s / \sqrt{n}} = \frac{16.4 - 12.0}{2.1 / \sqrt{16}} = \frac{4.4}{2.1 / 4} = \frac{4.4}{0.525} = \mathbf{8.38}$$
   *(This means our sample average of $16.4$ is **$8.38$ standard errors above** $12.0$—which is extremely far away!)*

2. **Find the probability in R using `pt()`:**
   In R, **`pt(q, df)`** works just like `pnorm`, except it uses the t-distribution and requires the **degrees of freedom (`15`)** as the second input:
   ```r
   1 - pt(8.38, 15)  # Output: 0.0000002
   ```

> ⚠️ **Note on a wording quirk in Slide 69:**
> * Mathematically, `1 - pt(8.38, 15) = 0.0000002` is the **p-value**: assuming the true mean were $12.0$, the chance of getting a sample mean as high as $16.4$ (or $T > 8.38$) is tiny ($0.0000002$).
> * In standard statistics, a tiny p-value like $0.0000002$ (along with $\bar{x} = 16.4 > 12$) means we **reject $\mu = 12.0$** and **support** the claim that consumption *is* greater than $12$ gallons/hour.
> * The slide's last sentence (*"highly unlikely that the gasoline consumption is greater than 12"*) and writing $P(\bar{X} > 12)$ are likely phrasing/copy-paste slips in the slide—so keep the math (`1 - pt(8.38, 15)`) in mind, and double-check with your instructor if this exact phrasing comes up!

---

### **Slide 70: Sampling Distribution When $\sigma$ is Unknown and $n > 30$**

Now look at what changes if **$\sigma$ is still unknown**, **BUT** your sample size is **large ($n > 30$)**:
* Because $n$ is large, the **Central Limit Theorem** kicks in, AND the sample standard deviation $s$ becomes a very reliable estimate of $\sigma$.
* As $n$ gets past $30$, the t-distribution becomes practically identical to the Standard Normal ($Z$) distribution.
* Therefore, you can simply plug $s$ into the **$Z$-formula** and use the **Normal distribution (`pnorm`)**:
  $$\frac{\bar{X} - \mu}{s / \sqrt{n}} \approx N(0, 1)$$

*(Minor notation note: Earlier on Slides 22 & 55, the slides wrote $N(\mu, \sigma)$ using standard deviation, whereas Slide 70 writes $N(\mu, \frac{s^2}{n})$ using variance—the formula right underneath it still correctly uses $s / \sqrt{n}$.)*

---

### **Quick Decision Guide (Slides 67 vs. 70)**

| Do you know $\sigma$? | Sample size $n$ | Which distribution & R function? |
| :--- | :--- | :--- |
| **Yes** ($\sigma$ known) | Any (if Normal) or $n \ge 30$ | **Normal ($Z$)** $\rightarrow$ `pnorm(..., sd = sigma / sqrt(n))` |
| **No** (only $s$ known) | **$n < 30$** (small) | **t-distribution ($df = n - 1$)** $\rightarrow$ `pt(t_stat, df = n - 1)` |
| **No** (only $s$ known) | **$n > 30$** (large) | **Normal ($Z$)** $\rightarrow$ `pnorm(..., sd = s / sqrt(n))` |


Slides **72 and 73** repeat the exact same gasoline consumption problem from Slides 68–69, except now the sample size is **$n = 36$** instead of $n = 16$. This shows how switching from a small sample ($n < 30$) to a large sample ($n > 30$) changes the method from **$t$** to **$Z$**.

---

### **Slide 72: Example — Gasoline Consumption ($n = 36$)**
* **Given information:**
  * Sample size: **$n = 36$** test runs (Notice: **$n > 30$**)
  * Sample mean: $\bar{x} = 16.4\text{ gallons}$
  * Sample standard deviation: $s = 2.1\text{ gallons}$ (True $\sigma$ is still unknown)
* **Claim to test:** Is the average consumption greater than $12.0$ gallons/hour ($\mu = 12.0$)?

Because **$\sigma$ is unknown** AND **$n = 36 > 30$**, we use the rule from Slide 70:
* We estimate $\sigma$ using $s = 2.1$, and by the Central Limit Theorem, we use the **Normal ($Z$) distribution** (`pnorm`) instead of the t-distribution (`pt`).

---

### **Slide 73: Solution — Calculating the $z$-Statistic**

1. **Calculate the $z$-statistic:**
   $$Z = \frac{\bar{x} - \mu}{s / \sqrt{n}} = \frac{16.4 - 12.0}{2.1 / \sqrt{36}} = \frac{4.4}{2.1 / 6} = \frac{4.4}{0.35} = \mathbf{12.57143}$$
   *(Notice how big $Z$ is: $16.4$ is **$12.57$ standard errors** above $12.0$!)*

2. **Calculate the probability in R:**
   ```r
   1 - pnorm(12.57143)  # Output: 0
   ```
   * **Why is the output `0`?**
     On a Standard Normal curve, almost $100\%$ of values lie within $\pm 3$ or $\pm 4$ standard deviations. At $Z = 12.57$, `pnorm(12.57143)` is so close to $1$ ($0.9999999999\dots$) that $1 - \text{pnorm}(12.57143)$ rounds to **`0`** in R.

---

### ⚠️ **Heads-Up: Copy-Paste Typos on Slide 73**
Slide 73 was clearly copied from Slide 69 and only partially edited, so watch out for these leftovers on the slide:
1. **The text says `"n = 16"` and `"formula for t"`** — That's left over from Slide 69. As the math right below it shows, it is actually using **$n = 36$** and the **$Z$-formula**.
2. **It writes `$P(Z > 8.38) = 1 - P(Z < 8.38)$`** — `8.38` was the $t$-statistic from Slide 69. It should say **`12.57143`** (which is what the next line actually plugs into `pnorm(12.57143)`).
3. **The final sentence** (*"highly unlikely that the gasoline consumption is greater than 12"*) has the same backwards wording from Slide 69: a p-value of $\approx 0$ (with $\bar{x} = 16.4$) actually means it is extremely unlikely the true mean is $12.0$, giving overwhelming evidence that consumption **is** greater than $12$ gallons/hour.


Slides **74 to 79** finish the chapter by switching from **sample means ($\bar{X}$)** (averages of measurements) to **sample proportions ($\hat{p}$)** (percentages or fractions of a group that have a certain trait).

---

### **Slide 74: Introduction to Sample Proportion ($\hat{p}$)**
* When dealing with **yes/no** or **categorical** data (e.g., *support vs. oppose*, *defective vs. working*), we measure a **proportion** instead of a mean.
* **Sample proportion ($\hat{p}$, pronounced "p-hat"):**
  $$\hat{p} = \frac{x}{n}$$
  * **$x$:** Number of people/items in your sample with the trait.
  * **$n$:** Total sample size.
  * **Example:** If $65$ out of $100$ surveyed people support a policy, $\hat{p} = \frac{65}{100} = 0.65$.
* **$\hat{p}$** is our sample estimate of the true **population proportion ($p$)**.

---

### **Slides 75 & 76: Sampling Distribution of $\hat{p}$ & Conditions**
Just like sample means ($\bar{X}$), if your sample is large enough, **$\hat{p}$ also follows an approximately Normal distribution**:

* **Mean of $\hat{p}$:**
  $$\mu_{\hat{p}} = p$$
* **Standard Deviation (Standard Error) of $\hat{p}$:**
  $$\sigma_{\hat{p}} = \sqrt{\frac{p(1 - p)}{n}}$$
* *(Minor notation note on Slide 75: The box writes $X \sim N(P, \dots)$, which is just a small typo for $\hat{p} \sim N\left(p, \sqrt{\frac{p(1-p)}{n}}\right)$.)*

#### **Slide 76 (When are you allowed to use the Normal approximation?):**
1. The sample is **random and representative**.
2. **Success-Failure Condition:** Both **$np \ge 10$** and **$n(1 - p) \ge 10$**.
   *(In plain English: you expect at least 10 "yes" responses and at least 10 "no" responses in your sample. Otherwise, the distribution is too lopsided to be a bell curve.)*

---

### **Slide 77: Example — Probability Using Sample Proportion**
* **Given:**
  * True population proportion supporting a policy: $p = 0.60$ ($60\%$)
  * Sample size: $n = 100$ people
* **Check conditions:** $np = 100(0.6) = 60 \ge 10$ and $n(1 - p) = 100(0.4) = 40 \ge 10$ ✅ (Normal approximation is safe to use!)
* **Question:** What is the probability that **at least $65\%$** of the sample favors the policy?
  $$P(\hat{p} \ge 0.65)$$

---

### **Slide 78: Solution — Math Steps**
1. **Find the mean and standard error of $\hat{p}$:**
   $$\mu_{\hat{p}} = p = 0.6$$
   $$\sigma_{\hat{p}} = \sqrt{\frac{p(1 - p)}{n}} = \sqrt{\frac{0.6 \cdot 0.4}{100}} = \sqrt{\frac{0.24}{100}} = \sqrt{0.0024} \approx \mathbf{0.049}$$

2. **Convert $\hat{p} = 0.65$ to a z-score:**
   $$z = \frac{\hat{p} - \mu_{\hat{p}}}{\sigma_{\hat{p}}} = \frac{0.65 - 0.6}{0.049} \approx \mathbf{1.02}$$
   *(This means a sample proportion of $0.65$ is $1.02$ standard errors above the population proportion $0.60$.)*

---

### **Slide 79: R Solution**
This finishes the calculation by finding $P(Z \ge 1.02) = 1 - P(Z < 1.02)$:

```r
# Parameters
p <- 0.6
n <- 100
sample_proportion <- 0.65

# Standard deviation (standard error)
std_dev <- sqrt(p * (1 - p) / n)

# Z-score calculation
z <- (sample_proportion - p) / std_dev

# Probability calculation
prob <- 1 - pnorm(z)
```
* **Output:** **`0.1539`** (Note: using unrounded $z = 1.02062$ in R gives `0.1537`, while $z = 1.02$ gives `0.1539`—both mean about a **$15.4\%$** chance).
* ⚠️ **Small code typo on Slide 79:** Line 10 on the slide says `<- 1 - pnorm(z)` (it's missing a variable name before `<-`). If you run it in R, either add a name like `prob <- 1 - pnorm(z)` or just run `1 - pnorm(z)`.

---

### **Big Picture Summary (Slides 54–79)**
All three sampling distributions you learned follow the **exact same z-score idea**—only the **standard error** in the denominator changes:

| What you're studying | Formula for $Z$ (or $T$) |
| :--- | :--- |
| **Single value** ($X$) | $Z = \dfrac{X - \mu}{\sigma}$ |
| **Sample mean** ($\bar{X}$), $\sigma$ known (or $n > 30$) | $Z = \dfrac{\bar{X} - \mu}{\sigma / \sqrt{n}}$ |
| **Sample mean** ($\bar{X}$), $\sigma$ unknown & $n < 30$ | $T = \dfrac{\bar{X} - \mu}{s / \sqrt{n}}$ *(use `pt` with $df = n - 1$)* |
| **Sample proportion** ($\hat{p}$) | $Z = \dfrac{\hat{p} - p}{\sqrt{p(1-p)/n}}$ |


**Summarizing Statistical Distributions**

I'm currently focused on distilling the key information from the chapter on special distributions. My priority is to identify and summarize all the core formulas, rules of application, and R functions presented in slides 1-79. I'm aiming for a concise and comprehensive overview, suitable for quick reference.


**Revising Binomial Distribution Details**

I've just finished a deep dive into the Binomial Distribution section, specifically slides 4-21. I've noted the conditions for use, the notation, and the core formulas for PMF, expected value, variance, and standard deviation. I am paying close attention to the probability rules for discrete variables, ensuring accuracy with each range specification. I'm taking care to clarify the correct R functions for this topic.


**Updating R Function Usage**

I'm now focusing on the key R functions associated with both the Binomial and Normal distributions. I'm noting the exact syntax and purpose of `dbinom`, `pbinom`, and their Normal distribution equivalents. I'm emphasizing how these functions facilitate probability calculations for both discrete and continuous random variables. I'm also highlighting when to apply which function, particularly in relation to the inequality signs defining probability ranges.


**Detailing Normal Distribution**

I'm now completely immersed in the intricacies of the Normal Distribution. I've noted that for a continuous variable, the strict and weak inequalities are equivalent for probability calculations, so there's no need for the "-1" rule. My focus is on the formulas for the PDF, Z-score conversions, and the reverse Z-score calculations. I've accurately listed the associated R functions: `pnorm`, `qnorm`, and how they compute probabilities or find cutoff values.


**Analyzing Central Limit Theorem**

I've just added notes on the Central Limit Theorem. I've focused on the conditions for its applicability, particularly the rule of thumb ($n > 30$). I've summarized the key formulas for the mean and standard error of the sample mean. Now I'm synthesizing decision rules related to sample means and different scenarios where the standard deviation is known or unknown. I'm focusing on the appropriate test statistics ($Z$ or $t$) and related R functions for each case.


**Examining T-Distribution Details**

I've just added notes regarding the T-distribution, including the relevant formula and R functions. I've noted how we use `pt()` for calculating probabilities and ensuring the degrees of freedom are calculated correctly. I'm noting all appropriate formulas and applications.



In Question 12, we are **not** doing normal rounding to the nearest whole number. Instead, we are checking **which whole numbers actually fall inside the interval**:

$$7.76 \le X \le 12.24$$

Since $X$ is a binomial random variable (a count), $X$ can only take whole-number values ($0, 1, 2, \dots, 20$). Look at the endpoints one by one:

1. **Why $7.76$ goes up to $8$:**
   The inequality says $X \ge 7.76$.
   * $X = 7$ is **outside** the interval because $7 < 7.76$.
   * $X = 8$ is **inside** the interval because $8 \ge 7.76$.
   
   So the smallest whole number inside the interval is **$8$**. (For a lower bound with `≤`, you always go **up** to the next whole number.)

2. **Why $12.24$ goes down to $12$ (and not $13$):**
   The inequality says $X \le 12.24$.
   * $X = 12$ is **inside** the interval because $12 \le 12.24$.
   * $X = 13$ is **outside** the interval because $13 > 12.24$.
   
   So the largest whole number inside the interval is **$12$**. (For an upper bound with `≤`, you always go **down** to the previous whole number.)

---

### Summary on a number line
```text
   7       [7.76 .................. 12.24]      13
 (out)       8     9    10    11    12         (out)
```
The only whole numbers inside $[7.76,\; 12.24]$ are **$8, 9, 10, 11, 12$**, which gives:

$$P(8 \le X \le 12) = P(X \le 12) - P(X \le 7)$$

*(Note: That's why we subtract `pbinom(7, ...)`—because $7$ is the largest whole number that is excluded below $8$.)*


Here is the step-by-step explanation for **Question 25** (page 13):

### 1. Write down what is given
* Weight of a bag $X \sim N(\mu, \sigma)$
* Standard deviation: $\sigma = 5\text{ g}$
* Mean $\mu$: **unknown** (this is what we want to find)
* Condition: *"only $2\%$ of the bags weigh less than $500\text{ g}$"* means:
  $$P(X < 500) = 0.02$$

**Quick intuition check:** Since only $2\%$ of bags are lighter than $500\text{ g}$, $500\text{ g}$ is in the far **left tail** (below the average). So the mean $\mu$ must be **bigger than $500$**. *(This immediately eliminates D: $489.73$.)*

---

### 2. Find the $z$-score for the bottom $2\%$
We want the $z$-value that has an area of $0.02$ to its **left**:
$$P(Z < z) = 0.02$$

In R:
```r
qnorm(0.02)
# [1] -2.053749
```
So $z \approx -2.0537$.  
*(It is negative because $500$ is below the mean $\mu$.)*

---

### 3. Solve for $\mu$ using the $z$-score formula
Start with the standard $z$-score formula:
$$z = \frac{x - \mu}{\sigma}$$

Plug in $x = 500$, $\sigma = 5$, and $z = -2.053749$:
$$-2.053749 = \frac{500 - \mu}{5}$$

Multiply both sides by $5$:
$$-10.2687 = 500 - \mu$$

Rearrange to solve for $\mu$:
$$\mu = 500 + 10.2687 = 510.2687 \approx \mathbf{510.27}$$

So the correct answer is **B ($510.27$)**.

---

### Watch out for the common traps in the choices
* **Trap D ($489.73$):** Happens if you use $x + z\sigma$ instead of $x - z\sigma$. Always remember: $x = \mu + z\sigma \implies \mu = x - z\sigma$. Since $z$ is negative, subtracting a negative adds to $500$.
* **Trap A ($509.80$):** Happens if you use $z = -1.96$ (which is for $2.5\%$ in the left tail, not $2\%$).


Here is the step-by-step explanation for **Question 35** (page 17):

### 1. Understand the notation $t_{0.975,\, 15}$
As defined on page 2, $t_{q,\,\text{df}}$ stands for the value on the $t$-distribution that has:
* **Area to the left:** $q = 0.975$ (so $P(T < t) = 0.975$, leaving $0.025$ in the right tail)
* **Degrees of freedom:** $\text{df} = 15$

---

### 2. Find the value using R
Because you are **given the area (probability)** and need to **find the $t$-value**, use the `qt()` function:
* First argument: area to the **left** (`0.975`)
* Second argument: degrees of freedom (`df = 15`)

```r
qt(0.975, df = 15)
# [1] 2.13145
```

Rounding to three decimal places gives **$2.131$**, so the correct answer is **B**.

---

### Why the other choices are wrong (common exam traps)
* **A ($1.753$):** Uses left area $0.95$ ($t_{0.95,\, 15}$) instead of $0.975$.
* **C ($1.96$):** Uses the standard normal $Z_{0.975}$ (`qnorm(0.975)`) instead of the $t$-distribution. Remember that $t$ critical values are always slightly larger than $Z$ values because the $t$-distribution has heavier tails.
* **D ($2.120$):** Uses $\text{df} = 16$ ($t_{0.975,\, 16}$) instead of $\text{df} = 15$. *(Note: Here the problem directly gives $\text{df} = 15$, so you do **not** subtract $1$.)*

Here is a complete, study-ready summary of the entire chapter (**Special Distributions**, Slides 1–79), including **when to use each rule**, **all formulas**, and **all R commands**.

---

## 1. Quick Decision Guide: Which Rule Do I Use?

Ask yourself **what the problem is asking about**:

1. **Counting whole-number successes** out of $n$ trials (e.g., *"how many heads in 10 flips"*, *"7 out of 10 patients recover"*):
   $\rightarrow$ **Binomial Distribution** (`dbinom`, `pbinom`)

2. **One single continuous measurement** (e.g., *"one flight's radiation"*, *"one product's lifetime"*):
   $\rightarrow$ **Normal Distribution** (`pnorm`, `qnorm`)

3. **The average ($\bar{X}$) of a sample of size $n$** (e.g., *"mean of 36 drinks"*, *"mean of 16 test runs"*):
   * **Know $\sigma$** (Normal pop. or $n \ge 30$) $\rightarrow$ **Normal / $Z$** with $SD = \frac{\sigma}{\sqrt{n}}$ (`pnorm`)
   * **Don't know $\sigma$ (only $s$) & $n > 30$** $\rightarrow$ **Normal / $Z$** via CLT with $SD = \frac{s}{\sqrt{n}}$ (`pnorm`)
   * **Don't know $\sigma$ (only $s$) & $n < 30$** (Normal pop.) $\rightarrow$ **$t$-distribution** with $df = n - 1$ (`pt`)

4. **A percentage/proportion ($\hat{p}$) of a sample** (e.g., *"at least 65% of 100 people favor a policy"*):
   * Check **$np \ge 10$** and **$n(1-p) \ge 10$** $\rightarrow$ **Normal / $Z$** with $SD = \sqrt{\frac{p(1-p)}{n}}$ (`pnorm`)

---

## 2. Binomial Distribution (Discrete) — Slides 4–21

### **When to Use**
* Fixed number of trials ($n$), each trial is independent, only **2 outcomes** (success/failure), and **same probability $p$** on every trial.
* **Notation:** $X \sim B(n, p)$

### **Formulas**
* **Probability of exactly $k$ successes (PMF):**
  $$P(X = k) = \binom{n}{k} p^k (1 - p)^{n-k}$$
* **Mean (Expected Value):** $\mathbb{E}(X) = np$
* **Variance:** $\sigma^2 = np(1 - p)$
* **Standard Deviation:** $\sigma = \sqrt{np(1 - p)}$

### **R Commands (⚠️ Remember the `- 1` rule for discrete whole numbers!)**
| Question wording | Math | R Code |
| :--- | :--- | :--- |
| **Exactly** $k$ | $P(X = k)$ | `dbinom(k, n, p)` |
| **At most** $k$ | $P(X \le k)$ | `pbinom(k, n, p)` |
| **At least** $k$ | $P(X \ge k) = 1 - P(X \le k - 1)$ | `1 - pbinom(k - 1, n, p)` |
| **Between** $a$ and $b$ (inclusive) | $P(a \le X \le b) = P(X \le b) - P(X \le a - 1)$ | `pbinom(b, n, p) - pbinom(a - 1, n, p)` |

---

## 3. Normal & Standard Normal Distribution (Continuous) — Slides 22–51

### **When to Use**
* Continuous data forming a symmetric bell curve around mean $\mu$ with standard deviation $\sigma$.
* **Notation:** $X \sim N(\mu, \sigma)$
* **Standard Normal ($Z$):** $Z \sim N(0, 1)$ ($\mu = 0, \sigma = 1$).
* **Key Properties:**
  * Total area under curve $= 1$; symmetric around $\mu$ ($50\%$ left, $50\%$ right).
  * **$\mu$** shifts the curve left/right; **$\sigma$** controls width (larger $\sigma$ = wider/flatter; smaller $\sigma$ = narrower/taller).
  * **68–95 Rule:** ~68% within $1\sigma$ of $\mu$, ~95% within $2\sigma$.
  * **Continuous rule:** $P(X = x) = 0$, so **NO `- 1` rule** ($<$ is the same as $\le$, and $>$ is the same as $\ge$).

### **Formulas**
* **PDF (curve equation):** $f(x) = \dfrac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$
* **Convert $X$ to Z-score:** $z = \dfrac{x - \mu}{\sigma}$
* **Convert Z-score back to $X$:** $x = \mu + z \cdot \sigma$

### **R Commands**
| What you want | Direct Method (using $\mu, \sigma$) | Z-Score Method ($\mu=0, \sigma=1$) |
| :--- | :--- | :--- |
| **Less than** $x$: $P(X < x)$ | `pnorm(x, mean = mu, sd = sigma)` | `pnorm(z)` |
| **More than** $x$: $P(X > x)$ | `1 - pnorm(x, mean = mu, sd = sigma)` | `1 - pnorm(z)` |
| **Between** $a$ and $b$: $P(a < X < b)$ | `pnorm(b, mean = mu, sd = sigma) - pnorm(a, mean = mu, sd = sigma)` | `pnorm(z_b) - pnorm(z_a)` |
| **Find cutoff $x$** given left-tail prob $p$ | `qnorm(p, mean = mu, sd = sigma)` | `mu + qnorm(p) * sigma` |

---

## 4. Sample Statistics & Sampling Distribution of the Mean ($\bar{X}$) — Slides 53–73

### **Sample Point Estimates (Slide 53)**
* **Sample Mean:** $\bar{X} = \dfrac{1}{n}\sum_{i=1}^n X_i$
* **Sample Variance:** $S^2 = \dfrac{1}{n-1}\sum_{i=1}^n (X_i - \bar{X})^2$

### **Central Limit Theorem (CLT) (Slides 54–55)**
* When sample size **$n$ is large ($n > 30$)**, the sample mean $\bar{X}$ is approximately Normal **no matter what shape the original population has**, with:
  * Mean: $\mu_{\bar{X}} = \mu$
  * Standard Error: $\sigma_{\bar{X}} = \dfrac{\sigma}{\sqrt{n}}$

### **Rules & Formulas for $\bar{X}$**
1. **$\sigma$ known (or $\sigma$ unknown and $n > 30$):**
   $$Z = \frac{\bar{X} - \mu}{\sigma / \sqrt{n}} \quad \text{(replace } \sigma \text{ with } s \text{ if } \sigma \text{ is unknown)}$$
   * **R Code:**
     ```r
     # Less than x_bar:
     pnorm(x_bar, mean = mu, sd = sigma / sqrt(n))
     # Greater than x_bar:
     1 - pnorm(x_bar, mean = mu, sd = sigma / sqrt(n))
     # Or using z-score: pnorm(z) / 1 - pnorm(z)
     ```
2. **$\sigma$ unknown AND small sample ($n < 30$, normal population):**
   $$T = \frac{\bar{X} - \mu}{S / \sqrt{n}} \quad \text{follows a } t\text{-distribution with } df = n - 1$$
   * **R Code:**
     ```r
     t_stat <- (x_bar - mu) / (s / sqrt(n))
     pt(t_stat, df = n - 1)        # P(T < t_stat)
     1 - pt(t_stat, df = n - 1)    # P(T > t_stat)
     ```

---

## 5. Sampling Distribution of the Sample Proportion ($\hat{p}$) — Slides 74–79

### **When to Use**
* Sample proportion formula: $\hat{p} = \dfrac{x}{n}$ (number of successes divided by sample size).
* **Conditions to use Normal approximation:**
  1. Random, representative sample.
  2. **$np \ge 10$** AND **$n(1 - p) \ge 10$**.

### **Formulas**
* **Mean:** $\mu_{\hat{p}} = p$
* **Standard Error:** $\sigma_{\hat{p}} = \sqrt{\dfrac{p(1 - p)}{n}}$
* **Z-score:** $z = \dfrac{\hat{p} - p}{\sqrt{\frac{p(1 - p)}{n}}}$

### **R Code**
```r
std_dev <- sqrt(p * (1 - p) / n)
z <- (p_hat - p) / std_dev

pnorm(z)       # P(p_hat <= value)
1 - pnorm(z)   # P(p_hat >= value)

# Or directly in one line:
1 - pnorm(p_hat, mean = p, sd = sqrt(p * (1 - p) / n))
```

---

## 6. Top 5 Exam & R Traps to Avoid
1. **`dbinom` vs `pbinom` vs `pnorm`:** Use `d` (`dbinom`) only for **exact** Binomial counts ($=$). Never use `dnorm` for probabilities—always use `pnorm`.
2. **The `- 1` rule:** Use `k - 1` or `a - 1` **ONLY** in Binomial (`pbinom`), **NEVER** in Normal (`pnorm`).
3. **`pnorm` vs `qnorm`:** `pnorm` takes a **value** $\rightarrow$ gives a **probability**. `qnorm` takes a **left-tail probability** $\rightarrow$ gives a **cutoff value**.
4. **Always check if the question says "average/sample mean":** If it asks about the mean of $n$ items ($\bar{X}$), you **must** divide the standard deviation by `sqrt(n)`.
5. **Check $n$ when $\sigma$ is unknown:** Only $s$ given + $n < 30 \rightarrow$ **`pt(..., df = n - 1)`**. Only $s$ given + $n > 30 \rightarrow$ **`pnorm(...)`**.


Careful—`1 - pt(0.975, df = 15)` is **incorrect** for Question 35 because of two common mix-ups: **`pt` vs. `qt`**, and **`1 - ...`**.

### 1. `pt` vs. `qt` (What goes in vs. what comes out)
As shown in the table on **page 2** of your packet:

* **`pt(t, df)`** takes a **$t$-value** and returns a **probability (area to the left)** $= P(T < t)$.
  * **`1 - pt(t, df)`** gives the **area to the right** $= P(T > t)$ (used when finding a **p-value**, like in Chapter 6 Questions 86 & 88).
* **`qt(q, df)`** takes an **area to the left ($q$)** and returns the **$t$-value** $= t_{q,\,\text{df}}$.

---

### 2. What `1 - pt(0.975, df = 15)` actually computes
Writing `1 - pt(0.975, df = 15)` tells R:
> *"Take the $t$-score $t = 0.975$ (with $\text{df} = 15$) and find the probability $P(T > 0.975)$."*

That gives a **probability** (an area between $0$ and $1$), **not** the $t$-value $t_{0.975,\,15}$.

---

### 3. Why Question 35 uses `qt(0.975, df = 15)` (with NO `1 -`)
* Question 35 says: *"Find $t_{0.975,\,15}$, the value ... that has **area $0.975$ to its left**."*
* Since you **know the area to the left** ($0.975$) and **want the $t$-value**, you use `qt()` directly with the left area:
  ```r
  qt(0.975, df = 15)
  # [1] 2.13145
  ```

### Quick rule of thumb
* Know the **$t$-value**, want a **probability/p-value** $\rightarrow$ use **`pt(...)`** (or **`1 - pt(...)`** for right-tail area).
* Know the **area to the left**, want the **$t$-value** $\rightarrow$ use **`qt(...)`**. *(If you are only given a right-tail area like $0.025$, subtract inside: `qt(1 - 0.025, df = 15)`.)*



# CH5:
*(Correct—Slides 1–9 are just conceptual introduction and diagrams, with no worked calculation examples.)*

Here is the explanation starting from **Slide 11**, followed by **Slides 13 to 16**:

---

### **Slide 11: Theorem — Confidence Interval for the Mean (Known $\sigma^2$)**

When you want to estimate an unknown population mean ($\mu$), a single sample mean ($\bar{X}$) isn't enough because every sample gives a slightly different number. Instead, you build a range:

$$\text{Point Estimate} \pm (\text{Critical Value}) \times (\text{Standard Error})$$

For a population that is **Normal** (or when $n$ is sufficiently large) and the **population variance $\sigma^2$ is KNOWN**, the $(1-\alpha)100\%$ Confidence Interval formula is:

$$\bar{X} - Z_{1-\alpha/2} \cdot \frac{\sigma}{\sqrt{n}} \;<\; \mu \;<\; \bar{X} + Z_{1-\alpha/2} \cdot \frac{\sigma}{\sqrt{n}}$$

#### **How to find $Z_{1-\alpha/2}$ (the critical value):**
* Confidence level $= 1 - \alpha$. So $\alpha$ is the leftover probability outside the interval, split equally into two tails ($\alpha/2$ on the left, $\alpha/2$ on the right).
* Because $Z_q$ measures area from the **far left**, the upper cutoff has $1 - \alpha/2$ to its left:
  * **For $95\%$ CI:** $\alpha = 0.05 \implies 1 - \alpha/2 = 0.975 \implies \mathbf{Z_{0.975} = 1.96}$
  * **For $99\%$ CI:** $\alpha = 0.01 \implies 1 - \alpha/2 = 0.995 \implies \mathbf{Z_{0.995} = 2.576}$

---

### **Slide 13: Example — Setup**
* **Problem:** An independent sample of size $n = 20$ from a normal population with known variance $\sigma^2 = 225$ has sample mean $\bar{X} = 64.3$. Construct a $95\%$ confidence interval for $\mu$.
* **Given values:**
  * Sample size: $n = 20$ *(Even though $n < 30$, we still use $Z$ because the population is **normal** AND **$\sigma^2$ is known**!)*
  * Sample mean: $\bar{X} = 64.3$
  * **Watch out here:** The problem gives **variance** $\sigma^2 = 225$, so you must take the square root to get the standard deviation: **$\sigma = \sqrt{225} = 15$**.
  * Confidence level $= 95\% \implies \alpha = 0.05 \implies Z_{0.975} = 1.96$ (in R: `qnorm(0.975)`).

---

### **Slide 14: Solution — Step-by-Step Math**
Plug $n = 20$, $\bar{X} = 64.3$, $\sigma = 15$, and $Z_{0.975} = 1.96$ into the formula:

$$64.3 - 1.96 \cdot \frac{15}{\sqrt{20}} \;<\; \mu \;<\; 64.3 + 1.96 \cdot \frac{15}{\sqrt{20}}$$

1. Compute the **Standard Error:** $\dfrac{15}{\sqrt{20}} \approx 3.3541$
2. Multiply by $1.96$ to get the **Margin of Error:** $1.96 \times 3.3541 \approx \mathbf{6.57}$
3. Subtract and add around $64.3$:
   $$64.3 - 6.57 \;<\; \mu \;<\; 64.3 + 6.57$$
   $$\mathbf{57.73 < \mu < 70.87}$$

---

### **Slide 15: How to Read the Interval**
This visual summarizes the pieces of your answer on a number line:
* **Center ($64.3$):** Your **point estimate** ($\bar{X}$).
* **Margin of error ($\pm 6.57$):** How far you reach out on each side of the center to account for sampling uncertainty.
* **Interval ($57.73$ to $70.87$):** We are $95\%$ confident that the true population mean $\mu$ lies between $57.73$ and $70.87$ (in the original units).

---

### **Slide 16: R Code**
This does the exact same calculation automatically in R:

```r
mean <- 64.3
sd <- 15                        # sqrt(225)
n <- 20
alpha = .05
z <- qnorm(1 - alpha/2)         # qnorm(0.975) -> ~1.96

lower_bound <- mean - z * (sd / sqrt(n))
upper_bound <- mean + z * (sd / sqrt(n))

round(c(lower_bound, upper_bound), 2)
```
* **`c(lower_bound, upper_bound)`** puts both numbers into a pair, and **`round(..., 2)`** rounds them to 2 decimal places.
* **Output:** `[1] 57.73 70.87` (matches the hand calculation!).

Here is the explanation for **Slides 17 to 22**:

---

### **Slide 17: Theorem — Confidence Interval for the Mean (Unknown $\sigma^2$ and $n \ge 30$)**

In Slide 11, we knew the population standard deviation ($\sigma$). In real life, we usually **don't** know $\sigma$.

When **$\sigma^2$ is unknown** AND your sample size is **large ($n \ge 30$)**, you simply replace $\sigma$ with the **sample standard deviation ($s$)**, and you can still use the $Z$ critical value:

$$\bar{X} - Z_{1-\alpha/2} \cdot \frac{s}{\sqrt{n}} \;<\; \mu \;<\; \bar{X} + Z_{1-\alpha/2} \cdot \frac{s}{\sqrt{n}}$$

*(Why can we still use $Z$? Because with $n \ge 30$, the Central Limit Theorem guarantees $\bar{X}$ is approximately normal, and $s$ is a reliable estimate of $\sigma$.)*

---

### **Slide 18: SD vs. SE (Standard Deviation vs. Standard Error)**
This graph highlights a crucial distinction:
* **SD ($\sigma$ or $s$)** describes the spread of **individual observations** (the wide orange curve). Individual people or items can vary a lot.
* **SE ($\sigma/\sqrt{n}$ or $s/\sqrt{n}$)** describes the spread of **sample means ($\bar{X}$)** (the tall, narrow blue curve).
* **Key idea:** Averaging $n$ items cancels out extreme highs and lows, so sample means cluster much more tightly around the true mean $\mu$ than individual values do.

---

### **Slide 19: Example — Raw Sample Data**
* **Problem:** An industrial designer records the time (in minutes) it takes $36$ randomly selected adults to assemble a toy, and wants a $95\%$ confidence interval for the population mean assembly time ($\mu$).
* **What's different here?**
  Instead of giving you $\bar{X}$, $s$, and $n$ directly, it gives you the **raw list of 36 numbers**.
  * Counting them gives $n = 36$ (which is $\ge 30$).
  * True $\sigma$ is unknown, so we calculate $\bar{X}$ and $s$ from the data and use Slide 17's formula.

---

### **Slide 20: Solution — Step-by-Step Math**
From the 36 numbers in Slide 19, we get:
* $n = 36$
* Sample mean: $\bar{X} = 19.9167\text{ minutes}$
* Sample standard deviation: $s = 5.7340\text{ minutes}$
* $95\%$ confidence level $\implies Z_{0.975} = 1.96$

Plugging into the formula:
$$19.9167 - 1.96 \cdot \frac{5.7340}{\sqrt{36}} \;<\; \mu \;<\; 19.9167 + 1.96 \cdot \frac{5.7340}{\sqrt{36}}$$

1. **Standard Error:** $\dfrac{5.7340}{\sqrt{36}} = \dfrac{5.7340}{6} \approx 0.9557$
2. **Margin of Error:** $1.96 \times 0.9557 \approx \mathbf{1.8731}$
3. Subtract and add around $19.9167$:
   $$19.9167 - 1.8731 \;<\; \mu \;<\; 19.9167 + 1.8731$$
   $$\mathbf{18.04 < \mu < 21.79}\text{ minutes}$$

---

### **Slide 21: Data vs. Mean Interval (Common Misconception!)**
This visual directly connects Slide 18 to the toy assembly example:
* Look at the gray dots (**Observed times**): Individual assembly times are spread all the way from **$8$ to $32$ minutes**!
* Look at the blue bar (**95% CI**): It only goes from **$18.04$ to $21.79$ minutes**.
* **Very important rule:** The interval $(18.04, 21.79)$ is estimating the **average ($\mu$)** of all adults—it does **NOT** mean $95\%$ of individuals finish in $18.04$ to $21.79$ minutes (clearly, most of the gray dots lie outside that bar!).

---

### **Slide 22: R Code (From Raw Data)**
When you have raw data in R, you don't need to calculate the mean, standard deviation, or sample size by hand—R has built-in functions for them:

```r
# 1. Enter the raw sample data
data <- c(17, 13, 18, 19, 17, 21, 29, 22, 16, 28, 21, 15,
          26, 23, 24, 20, 8, 17, 17, 21, 32, 18, 25, 22,
          16, 10, 20, 22, 19, 14, 30, 22, 12, 24, 28, 11)

# 2. Compute sample statistics automatically
mean_data <- mean(data)   # Sample mean (19.9167)
sd_data <- sd(data)       # Sample standard deviation s (5.7340)
n <- length(data)         # Counts how many items are in data (36)
z <- 1.96                 # (or qnorm(1 - 0.05/2))

# 3. Calculate and round the CI
lower_bound <- mean_data - z * (sd_data / sqrt(n))
upper_bound <- mean_data + z * (sd_data / sqrt(n))
round(c(lower_bound, upper_bound), 2)
```
* **Output:** `[1] 18.04 21.79`

Here is the explanation for **Slides 23 to 28**, which cover the third (and most common in practice) case for a single mean: **unknown $\sigma^2$ and a small sample ($n < 30$)**.

---

### **Slide 23: Theorem — Confidence Interval for the Mean (Unknown $\sigma^2$ and $n < 30$)**

When **$\sigma^2$ is unknown** (you only have sample $s$) AND your sample is **small ($n < 30$)** from a **normal population**, you replace $Z$ with the **$t$-distribution critical value** ($t_{1-\alpha/2,\, n-1}$):

$$\bar{X} - t_{1-\alpha/2,\, n-1} \cdot \frac{s}{\sqrt{n}} \;<\; \mu \;<\; \bar{X} + t_{1-\alpha/2,\, n-1} \cdot \frac{s}{\sqrt{n}}$$

* **Degrees of freedom ($df$):** Always **$n - 1$**.
* **Notice the critical values are larger than $Z$:**
  * For a $95\%$ CI: $Z = 1.96$, whereas with $n = 10$ ($df = 9$), $t = \mathbf{2.262}$.
  * For a $99\%$ CI: $Z = 2.576$, whereas with $n = 20$ ($df = 19$), $t = \mathbf{2.861}$.
*(Tip: As noted on the slide, the $t$-interval is actually valid for **any** sample size under normality when $\sigma$ is unknown, and becomes essential when $n < 30$.)*

---

### **Slide 24: Why the $t$ Interval is Wider**
This graph compares the **Standard Normal ($Z$)** curve (blue) to the **$t$-distribution with $11$ df** (orange):
* The $t$-curve is slightly shorter in the middle and has **heavier (fatter) tails** on the sides.
* Those heavier tails account for the extra uncertainty from estimating the true $\sigma$ using a small sample's $s$.
* To capture the middle $95\%$ of a $t$-curve with $11$ df, you have to go out to **$\pm 2.201$** instead of $\pm 1.960$—which makes your confidence interval **wider**.

---

### **Slide 25: Example — Paint Drying Time (Setup)**
* **Problem:** A sample of $n = 12$ paint test areas has a mean drying time of $\bar{X} = 66.3$ minutes and a sample standard deviation of $s = 8.4$ minutes (assuming normal drying times). Construct a $95\%$ confidence interval for $\mu$.
* **Why use $t$?**
  1. True $\sigma$ is **unknown** (only sample $s = 8.4$ is given).
  2. Sample size is small (**$n = 12 < 30$**).
  3. Population is assumed **normal**.
* **Critical value:**
  * $95\%$ confidence $\implies \alpha = 0.05 \implies 1 - \alpha/2 = 0.975$
  * Degrees of freedom: $df = n - 1 = 12 - 1 = \mathbf{11}$
  * From the $t$-table: **$t_{0.975,\, 11} = 2.201$**

---

### **Slide 26: Solution — Step-by-Step Math**
Plug $\bar{X} = 66.3$, $s = 8.4$, $n = 12$, and $t_{0.975,11} = 2.201$ into the formula:

$$66.3 - 2.201 \cdot \frac{8.4}{\sqrt{12}} \;<\; \mu \;<\; 66.3 + 2.201 \cdot \frac{8.4}{\sqrt{12}}$$

1. **Standard Error:** $\dfrac{8.4}{\sqrt{12}} \approx 2.4249$
2. **Margin of Error:** $2.201 \times 2.4249 \approx \mathbf{5.3371}$
3. Subtract and add around $66.3$:
   $$66.3 - 5.3371 \;<\; \mu \;<\; 66.3 + 5.3371$$
   $$\mathbf{60.96 < \mu < 71.64}\text{ minutes}$$

**Interpretation:** We are $95\%$ confident that the true population mean drying time is between **$60.96$ and $71.64$ minutes**.

---

### **Slide 27: Visual Summary**
Shows the final answer on a number line:
* **Point estimate (center):** $66.3$
* **Margin of error:** $\pm 5.34$ minutes ($66.3 \pm 5.34$)
* **Bounds:** $60.96$ to $71.64$ (computed with $df = 11$).

---

### **Slide 28: R Code**
Notice the only big change from the previous R code is replacing `qnorm(...)` with **`qt(..., df = n - 1)`**:

```r
# Given data
mean_time <- 66.3
sd_time <- 8.4
n <- 12
alpha <- 0.05

# t critical value (using df = n - 1)
t_value <- qt(1 - alpha/2, df = n - 1)    # gives ~2.201

# Confidence interval calculation
lower_bound <- mean_time - t_value * (sd_time / sqrt(n))
upper_bound <- mean_time + t_value * (sd_time / sqrt(n))
round(c(lower_bound, upper_bound), 2)
```
* **Output:** `[1] 60.96 71.64`

---

### **Quick Recap of All 3 Cases for One Mean ($\mu$)**
| Situation | Spread used | Critical Value | R Function |
| :--- | :--- | :--- | :--- |
| **$\sigma$ known** (Slide 11) | $\sigma / \sqrt{n}$ | $Z_{1-\alpha/2}$ | `qnorm(1 - alpha/2)` |
| **$\sigma$ unknown & $n \ge 30$** (Slide 17) | $s / \sqrt{n}$ | $Z_{1-\alpha/2}$ | `qnorm(1 - alpha/2)` |
| **$\sigma$ unknown & $n < 30$** (Slide 23) | $s / \sqrt{n}$ | $t_{1-\alpha/2,\, n-1}$ | `qt(1 - alpha/2, df = n - 1)` |


Here is the explanation for **Slides 30 to 36**, which begin the section on comparing **two population means ($\mu_1 - \mu_2$)**.

---

### **Slides 30 & 31: Introduction — Difference of Two Means ($\mu_1 - \mu_2$)**
* **Slide 30 (Goal):** Instead of estimating one group's average, we now compare **two independent populations** by building a confidence interval for the difference between their means: **$\mu_1 - \mu_2$**.
  * This helps us answer: *"Is there a real difference between Group 1 and Group 2, and how big is it?"*
* **Slide 31 (Setup):**
  * Take independent sample 1 (mean $\bar{x}_1$) and sample 2 (mean $\bar{x}_2$).
  * Our **point estimate** is **$\bar{x}_1 - \bar{x}_2$**.
  * **Important rule:** Keep the subtraction order consistent (always Group $1$ minus Group $2$).

---

### **Slide 32: Theorem — CI for $\mu_1 - \mu_2$ (Known Variances)**
When we have two **independent** random samples from normal populations (or large samples) and **both population variances ($\sigma_1^2, \sigma_2^2$) are KNOWN**, the $(1-\alpha)100\%$ confidence interval is:

$$(\bar{X}_1 - \bar{X}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}$$

> **Why is there a PLUS ($+$) inside the square root even though we are subtracting $\bar{X}_1 - \bar{X}_2$?**
> Even when you subtract two random samples, their uncertainties **add together** (they never cancel each other out). So variances inside the standard error formula **always add**!

---

### **Slide 33: Example — Two Factories (Setup)**
* **Problem:** Independent samples are taken from two factories with normally distributed production times:
  * **Factory 1:** $\bar{X}_1 = 45$, $n_1 = 25$, **variance** $\sigma_1^2 = 16$
  * **Factory 2:** $\bar{X}_2 = 48$, $n_2 = 30$, **variance** $\sigma_2^2 = 25$
  * **Confidence level:** $95\% \implies Z_{0.975} = 1.96$
* ⚠️ **Watch out:** The problem already gives **variances** ($\sigma_1^2 = 16$ and $\sigma_2^2 = 25$), NOT standard deviations! Plug $16$ and $25$ directly into the numerators—don't square them again!

---

### **Slide 34: Solution — Step-by-Step Math**
Plug the numbers into the formula:

$$(45 - 48) \pm 1.96 \cdot \sqrt{\frac{16}{25} + \frac{25}{30}}$$

1. **Point estimate (difference):** $45 - 48 = \mathbf{-3}$
2. **Standard Error:** $\sqrt{0.64 + 0.8333} = \sqrt{1.4733} \approx \mathbf{1.2138}$
3. **Margin of Error:** $1.96 \times 1.2138 \approx \mathbf{2.38}$
4. Subtract and add around $-3$:
   $$-3 - 2.38 < \mu_1 - \mu_2 < -3 + 2.38$$
   $$\mathbf{-5.38 < \mu_1 - \mu_2 < -0.62}$$

---

### **Slide 35: How to Interpret a Negative Interval**
This visual explains what $-5.38 < \mu_1 - \mu_2 < -0.62$ actually tells us:
* Look at where **$0$ ("no difference")** is on the number line: **$0$ is NOT inside the interval!**
* Every plausible value in the interval is **negative** ($\mu_1 - \mu_2 < 0$), which means $\mu_1 < \mu_2$.
* **Conclusion:** We are $95\%$ confident that **Factory 1 has a lower mean production time** than Factory 2 (between $0.62$ and $5.38$ minutes faster), and because $0$ is excluded, there is a statistically significant difference between the factories.

---

### **Slide 36: R Code**
This calculates the exact same interval in R:

```r
# Given data
mean1 <- 45
mean2 <- 48
sd1 <- sqrt(16)    # converts variance 16 -> sd 4
sd2 <- sqrt(25)    # converts variance 25 -> sd 5
n1 <- 25
n2 <- 30
alpha <- 0.05
z <- qnorm(1 - alpha / 2)

# Confidence interval calculation
difference <- mean1 - mean2
se <- sqrt(sd1^2 / n1 + sd2^2 / n2)   # squares sd1 and sd2 back to 16 and 25
lower_bound <- difference - z * se
upper_bound <- difference + z * se
round(c(lower_bound, upper_bound), 2)
```
* **Output:** `[1] -5.38 -0.62`


Here is the explanation for **Slides 37 to 41**, which cover the second case for comparing two means: **unknown variances with large samples ($n_1 \ge 30$ and $n_2 \ge 30$)**.

---

### **Slide 37: Theorem — CI for $\mu_1 - \mu_2$ (Unknown Variances, $n_1 \ge 30, n_2 \ge 30$)**

Just like with a single mean, in real life we usually don't know the true population variances ($\sigma_1^2, \sigma_2^2$).

When **both variances are unknown**, **AND both sample sizes are large ($n_1 \ge 30$ and $n_2 \ge 30$)**, you simply replace $\sigma_1^2$ and $\sigma_2^2$ with the **sample variances ($s_1^2, s_2^2$)** and keep using **$Z_{1-\alpha/2}$**:

$$(\bar{X}_1 - \bar{X}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}$$

---

### **Slide 38: Example — Two Plant Species (Setup)**
* **Problem:** Compare the mean heights of two plant species using independent samples:
  * **Species A (Group 1):** $n_1 = 35$, $\bar{X}_1 = 45\text{ cm}$, **standard deviation** $s_1 = 6\text{ cm}$
  * **Species B (Group 2):** $n_2 = 40$, $\bar{X}_2 = 42\text{ cm}$, **standard deviation** $s_2 = 5.5\text{ cm}$
  * **Confidence level:** $95\% \implies Z_{0.975} = 1.96$
* **Why does Slide 37's formula apply?**
  * Population variances are unknown (only $s_1$ and $s_2$ are given).
  * **Both** sample sizes are $\ge 30$ ($35 \ge 30$ and $40 \ge 30$).
* ⚠️ **Watch out:** Unlike Slide 33 (which gave *variances*), this problem gives **standard deviations** ($s_1 = 6$, $s_2 = 5.5$), so you **must square them** ($6^2$ and $5.5^2$) inside the formula!

---

### **Slide 39: Solution — Step-by-Step Math**
Substitute the values into the formula:

$$(45 - 42) \pm 1.96 \cdot \sqrt{\frac{6^2}{35} + \frac{5.5^2}{40}}$$

1. **Point estimate:** $45 - 42 = \mathbf{3}$
2. **Inside the root:** $\dfrac{36}{35} + \dfrac{30.25}{40} \approx 1.0286 + 0.7563 = 1.7849$
3. **Standard Error:** $\sqrt{1.7849} \approx \mathbf{1.3360}$
4. **Margin of Error:** $1.96 \times 1.3360 \approx \mathbf{2.6185}$
5. Subtract and add around $3$:
   $$3 - 2.6185 < \mu_1 - \mu_2 < 3 + 2.6185$$
   $$\mathbf{0.38 < \mu_1 - \mu_2 < 5.62}\text{ cm}$$

---

### **Slide 40: Interpreting a Positive Interval**
* Look at where **$0$ ("no difference")** lies: **$0$ is NOT inside $[0.38, 5.62]$**.
* Because every value in the interval is **positive** ($\mu_1 - \mu_2 > 0$, meaning $\mu_1 > \mu_2$), we are $95\%$ confident that **Species A is taller than Species B on average**, by **$0.38$ to $5.62\text{ cm}$**.

*(Compare Slide 35 vs. Slide 40: All negative = Group 1 is smaller; all positive = Group 1 is larger; includes $0$ = we can't rule out "no difference".)*

---

### **Slide 41: R Code**
Notice that in R, semicolons (`;`) let you put two short assignments on the same line:

```r
# Given data
mean1 <- 45; mean2 <- 42
sd1 <- 6; sd2 <- 5.5
n1 <- 35; n2 <- 40
alpha <- 0.05
z <- qnorm(1 - alpha / 2)

# Standard error calculation
se <- sqrt((sd1^2 / n1) + (sd2^2 / n2))

# Confidence interval calculation
difference <- mean1 - mean2
lower_bound <- difference - z * se
upper_bound <- difference + z * se
round(c(lower_bound, upper_bound), 2)
```
* **Output:** `[1] 0.38 5.62`



Here is the explanation for **Slides 42 to 47**, which cover the third case for comparing two means: **unknown but equal variances with small samples ($n_1 < 30$ or $n_2 < 30$)**.

---

### **Slides 42 & 43: Theorem — Pooled $t$ Confidence Interval for $\mu_1 - \mu_2$**

#### **When do you use this? (All must hold):**
1. **Unknown** variances ($\sigma_1^2, \sigma_2^2$ not given), **assumed equal** ($\sigma_1^2 = \sigma_2^2$).
2. **Small sample size:** $n_1 < 30$ **or** $n_2 < 30$ (if *either* group is under 30, you cannot use $Z$).
3. Both samples come from **normal populations** and are independent.

#### **Step 1: Calculate the Pooled Variance ($s_p^2$)**
Since both groups are assumed to share the same true variance, we combine $s_1^2$ and $s_2^2$ into one stronger estimate using a **weighted average** based on degrees of freedom:

$$s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$$

*(Slide 43 explains why: the group with more degrees of freedom gets more weight in the combined estimate. And only pool when you can assume equal variances!)*

#### **Step 2: Build the Confidence Interval using $t$**
Take the pooled standard deviation $s_p = \sqrt{s_p^2}$ and use a **$t$ critical value** with **$df = n_1 + n_2 - 2$**:

$$(\bar{X}_1 - \bar{X}_2) \pm t_{1-\alpha/2,\; n_1 + n_2 - 2} \cdot s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}$$

---

### **Slide 44: Example — Two Student Groups (Setup)**
* **Problem:** Two groups of students took the same exam:
  * **Group 1:** $\bar{X}_1 = 82$, $s_1 = 5$, $n_1 = 15$
  * **Group 2:** $\bar{X}_2 = 78$, $s_2 = 4.5$, $n_2 = 15$
* **Assumptions given:** Independent samples from normal populations with **equal variances**. Find a $95\%$ CI for $\mu_1 - \mu_2$.
* **Why pooled $t$?** Variances are unknown, both $n < 30$, and the problem explicitly states **"equal variances."**

---

### **Slide 45: Solution — Step-by-Step Math**
1. **Find pooled variance ($s_p^2$):**
   $$s_p^2 = \frac{(15 - 1)\cdot 5^2 + (15 - 1)\cdot 4.5^2}{15 + 15 - 2} = \frac{14(25) + 14(20.25)}{28} = \mathbf{22.625}$$
   *(Note: Since $n_1 = n_2 = 15$, both groups have equal weight, so $22.625$ is right halfway between $25$ and $20.25$.)*

2. **Find the $t$ critical value:**
   * Degrees of freedom: $df = n_1 + n_2 - 2 = 15 + 15 - 2 = \mathbf{28}$
   * For $95\%$ confidence ($\alpha = 0.05$): $t_{0.975,\, 28} \approx \mathbf{2.0484}$

3. **Compute the interval:**
   $$(82 - 78) \pm 2.0484 \cdot \sqrt{22.625 \cdot \left(\frac{1}{15} + \frac{1}{15}\right)}$$
   * Point estimate: $82 - 78 = 4$
   * Standard error: $\sqrt{22.625 \cdot \frac{2}{15}} \approx 1.7369$
   * Margin of error: $2.0484 \times 1.7369 \approx 3.56$
   * Result: $4 \pm 3.56 \implies$ **$\mathbf{0.44 < \mu_1 - \mu_2 < 7.56}$**

---

### **Slide 46: Interpreting the Result**
* The point estimate is $82 - 78 = 4$ points.
* Look at **$0$ ("no difference")** on the graph: **$0$ is NOT inside $[0.44, 7.56]$**.
* Because the entire interval is **positive** (above zero), we are $95\%$ confident that **Group 1's true average score is $0.44$ to $7.56$ points higher** than Group 2's.

---

### **Slide 47: R Code**
Notice two important differences in R when using the pooled $t$ method:
1. Degrees of freedom in `qt()` is **`n1 + n2 - 2`** (not `n - 1`).
2. `sp` is computed first, then multiplied by `sqrt(1/n1 + 1/n2)` to get `se`:

```r
mean1 <- 82; mean2 <- 78
s1 <- 5; s2 <- 4.5
n1 <- 15; n2 <- 15
alpha <- 0.05
t_value <- qt(1 - alpha/2, df = n1 + n2 - 2)

# Pooled standard deviation (sp) and standard error (se)
sp <- sqrt(((n1 - 1) * s1^2 + (n2 - 1) * s2^2) / (n1 + n2 - 2))
se <- sp * sqrt(1/n1 + 1/n2)

# Confidence interval calculation
difference <- mean1 - mean2
lower_bound <- difference - t_value * se
upper_bound <- difference + t_value * se
round(c(lower_bound, upper_bound), 2)
```
* **Output:** `[1] 0.44 7.56`



**Analyzing Confidence Intervals**

Okay, I'm now delving into the Confidence Intervals PDF. I am currently focusing on the core concept of estimating population proportions using confidence intervals, and defining the confidence interval for proportions. Specifically, I'm examining the initial concepts of slides 56 to 60. I'm noting the definition of a confidence interval and its use to estimate a population proportion.


**Defining Confidence Intervals**

I've been examining the conditions required for constructing a confidence interval for a population proportion, specifically focusing on the Success-Failure condition to confirm use of normal approximation. I see that, just like last time, we need at least 10 successes and 10 failures. I'm taking notes on how that translates into checking observed counts, and the formula. The details provided in slide 57 are super helpful.


**Calculating a Confidence Interval**

I've just finished working through an example, calculating the 95% confidence interval for a proportion using the formula. I verified each step, including checking the success-failure condition (which holds), the calculation of the standard error and margin of error, and finally the confidence interval boundaries. The final CI, which I calculated, is about 20.3% to 27.7%.



Here is the explanation for **Slides 62 to 66**, which cover **Confidence Intervals for the Difference Between Two Proportions ($p_1 - p_2$)**.

---

### **Slide 62: Introduction & Formula for $p_1 - p_2$**
Just like we compared two means ($\mu_1 - \mu_2$), now we compare two **percentages/proportions** from two independent groups (e.g., support rate in City A vs. City B).

* **Conditions:** Two **independent** random samples, and **both** samples must have at least **$10$ successes** and **$10$ failures**.
* **Formula:**
  $$(\hat{p}_1 - \hat{p}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{\hat{p}_1(1 - \hat{p}_1)}{n_1} + \frac{\hat{p}_2(1 - \hat{p}_2)}{n_2}}$$
  *(Notice again: inside the square root, the two variances **add** together even though we subtract $\hat{p}_1 - \hat{p}_2$. And we always use **$Z$**, never $t$, for proportions.)*

---

### **Slide 63: Example — Soda Preferences (Setup)**
* **Problem:** Two independent surveys asked about soda preferences:
  * **Brand A (Group 1):** $150$ out of $400$ preferred it $\implies \hat{p}_1 = \dfrac{150}{400} = \mathbf{0.375}$, $n_1 = 400$
  * **Brand B (Group 2):** $120$ out of $350$ preferred it $\implies \hat{p}_2 = \dfrac{120}{350} \approx \mathbf{0.343}$, $n_2 = 350$
* **Check conditions:** Both groups have well over $10$ successes ($150, 120$) and $10$ failures ($250, 230$) ✅.
* **Confidence level:** $95\% \implies Z_{0.975} = \mathbf{1.96}$.

---

### **Slide 64: Solution — Step-by-Step Math**
Plug the numbers into the formula:

$$(0.375 - 0.343) \pm 1.96 \cdot \sqrt{\frac{0.375 \cdot (1 - 0.375)}{400} + \frac{0.343 \cdot (1 - 0.343)}{350}}$$

1. **Point estimate (difference):** $0.375 - 0.343 = \mathbf{0.032}$ (a $3.2\%$ difference in the samples)
2. **Standard Error:** $\sqrt{0.000586 + 0.000644} = \sqrt{0.001230} \approx \mathbf{0.0351}$
3. **Margin of Error:** $1.96 \times 0.0351 \approx \mathbf{0.069}$
4. Subtract and add around $0.032$:
   $$0.032 - 0.069 < p_1 - p_2 < 0.032 + 0.069$$
   $$\mathbf{-0.037 < p_1 - p_2 < 0.101}$$

---

### **Slide 65: What Does an Interval Containing Zero Mean?**
Look closely at the number line: **$0$ ("no difference") sits right inside $[-0.037,\; 0.101]$**!

* Because the interval stretches from **negative** ($-3.7\%$, meaning Brand B could be higher) to **positive** ($+10.1\%$, meaning Brand A could be higher) and **includes $0$**:
  1. **No statistically significant difference:** We do **not** have enough evidence at $95\%$ confidence to declare one soda more popular than the other.
  2. **Important nuance:** *"A zero inside the interval does not establish that the proportions are equal."* Failing to prove a difference is **not** the same as proving they are exactly equal (for instance, a $+8\%$ or $-2\%$ difference is also completely compatible with the data).

---

### **Slide 66: R Code**
This calculates the interval using full unrounded precision for `p1` and `p2`:

```r
# Given data
x1 <- 150; n1 <- 400
x2 <- 120; n2 <- 350
p1 <- x1 / n1            # 0.375
p2 <- x2 / n2            # 0.342857...
alpha <- 0.05
z <- qnorm(1 - alpha / 2)

# Standard error calculation
se <- sqrt((p1 * (1 - p1)) / n1 + (p2 * (1 - p2)) / n2)

# Confidence interval calculation
difference <- p1 - p2
lower_bound <- difference - z * se
upper_bound <- difference + z * se
round(c(lower_bound, upper_bound), 3)
```
* **Output:** `[1] -0.037 0.101`



Here is the explanation for **Slides 68 to 75**, which cover **Confidence Intervals for Variance ($\sigma^2$) and Standard Deviation ($\sigma$)** plus a chapter wrap-up on **interval width**.

---

### **Slides 68 & 69: Chi-Square ($\chi^2$) Confidence Intervals for $\sigma^2$ and $\sigma$**

So far, every confidence interval estimated a **center** (a mean or proportion) using symmetric $Z$ or $t$ curves in the form $\text{estimate} \pm \text{margin of error}$.

Now we want to estimate **spread/variability** ($\sigma^2$ or $\sigma$). Because variances cannot be negative and are **skewed to the right**, we use the **Chi-Square ($\chi^2$) distribution** (assuming the population is **normal**):

* **Confidence Interval for Population Variance ($\sigma^2$):**
  $$\frac{(n - 1)s^2}{\chi^2_{1-\alpha/2,\; n-1}} \;<\; \sigma^2 \;<\; \frac{(n - 1)s^2}{\chi^2_{\alpha/2,\; n-1}}$$

* **Confidence Interval for Population Standard Deviation ($\sigma$):**
  Simply take the **square root** of both sides:
  $$\sqrt{\frac{(n - 1)s^2}{\chi^2_{1-\alpha/2,\; n-1}}} \;<\; \sigma \;<\; \sqrt{\frac{(n - 1)s^2}{\chi^2_{\alpha/2,\; n-1}}}$$

> **Why do the subscripts look "flipped"?**
> Notice $\chi^2_{1-\alpha/2}$ is on the **left** and $\chi^2_{\alpha/2}$ is on the **right**! Because you are **dividing** by $\chi^2$:
> * Dividing by the **larger** $\chi^2$ value ($\chi^2_{1-\alpha/2}$) gives the **smaller** number (the **lower bound**).
> * Dividing by the **smaller** $\chi^2$ value ($\chi^2_{\alpha/2}$) gives the **larger** number (the **upper bound**).

---

### **Slide 70: Example — Engine Gasoline Variability (Setup)**
* **Problem:** In $n = 16$ independent runs from a **normal population**, an engine had sample standard deviation $s = 2.2$ gallons. Construct a **$99\%$ confidence interval** for $\sigma^2$.
* **Given values:**
  * Sample size: $n = 16 \implies$ degrees of freedom $df = n - 1 = \mathbf{15}$
  * Sample standard deviation: $s = 2.2$ (so $s^2 = 2.2^2 = 4.84$)
  * Confidence level $= 99\% \implies \alpha = 0.01 \implies \alpha/2 = 0.005$ and $1 - \alpha/2 = 0.995$
  * Critical values (from $\chi^2$ table with $df = 15$):
    * $\chi^2_{0.995,\, 15} = \mathbf{32.801}$ (the larger one)
    * $\chi^2_{0.005,\, 15} = \mathbf{4.601}$ (the smaller one)

---

### **Slides 71 & 72: Solution & Interpreting the Bounds**
1. **Compute the numerator:** $(n - 1)s^2 = (16 - 1)(2.2^2) = 15 \times 4.84 = \mathbf{72.6}$
2. **Divide by the $\chi^2$ critical values:**
   * **Lower bound** (divide by larger $\chi^2$): $\dfrac{72.6}{32.801} = \mathbf{2.21}$
   * **Upper bound** (divide by smaller $\chi^2$): $\dfrac{72.6}{4.601} = \mathbf{15.78}$
   * **99% CI for $\sigma^2$:** **$2.21 < \sigma^2 < 15.78\text{ gallons}^2$**
3. **Convert to Standard Deviation ($\sigma$) (Slide 72):**
   Take the square root of both bounds to return from $\text{gallons}^2$ back to $\text{gallons}$:
   $$\sqrt{2.21} < \sigma < \sqrt{15.78} \implies \mathbf{1.49 < \sigma < 3.97\text{ gallons}}$$

*(Notice on Slide 72: Unlike $Z$ and $t$ intervals, this interval is **asymmetric** around $s^2 = 4.84$ because the $\chi^2$ curve is skewed!)*

---

### **Slide 73: R Code**
In R, **`qchisq(q, df)`** finds the $\chi^2$ critical values:

```r
# Given data
s <- 2.2
n <- 16
alpha <- 0.01

# Chi-square critical values (df = n - 1 = 15)
chi2_lower <- qchisq(1 - alpha / 2, df = n - 1)   # 32.801 (for lower CI bound)
chi2_upper <- qchisq(alpha / 2, df = n - 1)       # 4.601  (for upper CI bound)

# Confidence interval for variance
variance_lower <- (n - 1) * s^2 / chi2_lower
variance_upper <- (n - 1) * s^2 / chi2_upper

# Confidence interval for standard deviation
sd_lower <- sqrt(variance_lower)
sd_upper <- sqrt(variance_upper)

# Results
round(c(variance_lower, variance_upper), 2)
round(c(sd_lower, sd_upper), 2)
```
* **Output:**
  * `[1] 2.21 15.78` (variance $\sigma^2$)
  * `[1] 1.49 3.97` (standard deviation $\sigma$)

---

### **Slide 74: Assumptions and Limitations**
* **Strict Normality:** $\chi^2$ intervals for $\sigma^2$ and $\sigma$ are **only valid** if the data come from a **normally distributed population**.
* **Very sensitive:** Unlike $t$-intervals for means, the $\chi^2$ distribution is heavily affected if the data are skewed or non-normal (even for large samples). If normality fails, use a different method.
* **Larger $n$ helps:** Bigger sample sizes make the interval narrower and more precise.

---

### **Slide 75: What Changes the Width of a Confidence Interval?**
This final slide summarizes the two levers that control how wide or narrow any confidence interval is ($\text{Margin of Error} = \text{critical value} \times \frac{\sigma}{\sqrt{n}}$):

1. **Higher Confidence Level ($95\% \rightarrow 99\%$) $\implies$ WIDER interval**
   * To be *more certain* ($99\%$ vs. $95\%$) that your interval captures the true parameter, you need a bigger critical value, which casts a wider net.
2. **Larger Sample Size ($n = 25 \rightarrow n = 100$) $\implies$ NARROWER interval**
   * Because $\sqrt{n}$ is in the denominator, collecting more data shrinks the standard error, giving you a tighter, more precise estimate.


Here is a complete summary of **Chapter 5: Confidence Intervals** (Slides 1–75), including **every rule**, **all formulas**, **when to use each method**, and **all R code**.

---

## 1. Core Concepts & Interpretation Rules (Slides 3–9, 21, 75)

* **General Formula (for Means & Proportions):**
  $$\text{Point Estimate} \;\pm\; (\text{Critical Value}) \times (\text{Standard Error})$$
  *(Note: Variance/SD intervals use Chi-Square division instead of $\pm$.)*
* **How to get $\alpha$ and the Critical Value:**
  * Confidence Level $= 1 - \alpha$ (e.g., $95\% \implies \alpha = 0.05$; $99\% \implies \alpha = 0.01$; $94\% \implies \alpha = 0.06$).
  * Because intervals have **two tails**, you use **$1 - \alpha/2$** in `qnorm()` or `qt()`:
    * $95\%$ CI $\rightarrow Z_{0.975} = 1.96$
    * $99\%$ CI $\rightarrow Z_{0.995} = 2.576$
* **What "95% Confidence" means:** If you repeated the sampling method many times, about $95\%$ of the intervals would capture the true fixed population parameter. It does **NOT** mean $95\%$ of individual data values fall inside the interval (Slide 21).
* **How to Interpret Difference Intervals ($\mu_1 - \mu_2$ or $p_1 - p_2$):**
  * **All positive** ($0$ not in interval) $\implies$ Group 1 is significantly **larger** than Group 2.
  * **All negative** ($0$ not in interval) $\implies$ Group 1 is significantly **smaller** than Group 2.
  * **Includes $0$** (negative to positive) $\implies$ **No statistically significant difference** (though it does *not* prove the two groups are exactly equal).
* **What Changes the Width (Slide 75):**
  * **Higher confidence level** ($95\% \rightarrow 99\%$) $\implies$ **Wider** interval.
  * **Larger sample size ($n$)** $\implies$ **Narrower** interval.

---

## 2. Quick Decision Guide: Which Rule Do I Use?

| Parameter | Condition | Distribution | R Critical Function |
| :--- | :--- | :--- | :--- |
| **1 Mean ($\mu$)** | $\sigma^2$ **known** | **$Z$** | `qnorm(1 - alpha/2)` |
| **1 Mean ($\mu$)** | $\sigma^2$ **unknown**, **$n \ge 30$** | **$Z$** (using $s$) | `qnorm(1 - alpha/2)` |
| **1 Mean ($\mu$)** | $\sigma^2$ **unknown**, **$n < 30$** (Normal pop.) | **$t$** ($df = n-1$) | `qt(1 - alpha/2, df = n - 1)` |
| **2 Means ($\mu_1 - \mu_2$)** | $\sigma_1^2, \sigma_2^2$ **known** | **$Z$** | `qnorm(1 - alpha/2)` |
| **2 Means ($\mu_1 - \mu_2$)** | Variances **unknown**, **$n_1 \ge 30$ AND $n_2 \ge 30$** | **$Z$** (using $s_1, s_2$) | `qnorm(1 - alpha/2)` |
| **2 Means ($\mu_1 - \mu_2$)** | Unknown **equal** variances, **$n_1 < 30$ OR $n_2 < 30$** | **Pooled $t$** ($df = n_1+n_2-2$) | `qt(1 - alpha/2, df = n1 + n2 - 2)` |
| **1 Proportion ($p$)** | At least $10$ successes & $10$ failures | **$Z$** | `qnorm(1 - alpha/2)` |
| **2 Proportions ($p_1 - p_2$)** | Each sample has $\ge 10$ successes & $\ge 10$ failures | **$Z$** | `qnorm(1 - alpha/2)` |
| **Variance ($\sigma^2$) / SD ($\sigma$)** | **Normal population** required | **$\chi^2$** ($df = n-1$) | `qchisq(1 - alpha/2, df)` & `qchisq(alpha/2, df)` |

---

## 3. All Formulas & R Code

### **A. One Population Mean ($\mu$) — Slides 11–28**

1. **Known $\sigma^2$:**
   $$\bar{X} \pm Z_{1-\alpha/2} \cdot \frac{\sigma}{\sqrt{n}}$$
2. **Unknown $\sigma^2$ and $n \ge 30$:**
   $$\bar{X} \pm Z_{1-\alpha/2} \cdot \frac{s}{\sqrt{n}}$$
   ```r
   # If given summary stats:
   z <- qnorm(1 - alpha / 2)
   se <- sd / sqrt(n)
   c(mean_val - z * se, mean_val + z * se)

   # If given raw data vector:
   mean_data <- mean(data); sd_data <- sd(data); n <- length(data)
   ```
3. **Unknown $\sigma^2$ and $n < 30$ (Normal population):**
   $$\bar{X} \pm t_{1-\alpha/2,\; n-1} \cdot \frac{s}{\sqrt{n}}$$
   ```r
   t_value <- qt(1 - alpha / 2, df = n - 1)
   se <- sd_val / sqrt(n)
   round(c(mean_val - t_value * se, mean_val + t_value * se), 2)
   ```

---

### **B. Difference of Two Population Means ($\mu_1 - \mu_2$) — Slides 30–54**
*(Keep subtraction order consistent: Group 1 minus Group 2. Variances inside the square root always **add**!)*

1. **Known Variances ($\sigma_1^2, \sigma_2^2$):**
   $$(\bar{X}_1 - \bar{X}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}$$
2. **Unknown Variances & Large Samples ($n_1 \ge 30$ and $n_2 \ge 30$):**
   $$(\bar{X}_1 - \bar{X}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}$$
   ```r
   z <- qnorm(1 - alpha / 2)
   se <- sqrt((sd1^2 / n1) + (sd2^2 / n2))
   diff <- mean1 - mean2
   round(c(diff - z * se, diff + z * se), 2)
   ```
3. **Unknown but Equal Variances & Small Samples ($n_1 < 30$ or $n_2 < 30$, Normal populations):**
   $$s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$$
   $$(\bar{X}_1 - \bar{X}_2) \pm t_{1-\alpha/2,\; n_1+n_2-2} \cdot s_p\sqrt{\frac{1}{n_1} + \frac{1}{n_2}}$$
   ```r
   df <- n1 + n2 - 2
   t_value <- qt(1 - alpha / 2, df = df)
   sp <- sqrt(((n1 - 1) * s1^2 + (n2 - 1) * s2^2) / df)
   se <- sp * sqrt(1 / n1 + 1 / n2)
   diff <- mean1 - mean2
   round(c(diff - t_value * se, diff + t_value * se), 2)
   ```

---

### **C. One Population Proportion ($p$) — Slides 56–60**
* **Check:** $x \ge 10$ and $n - x \ge 10$ (where $\hat{p} = \frac{x}{n}$).
* **Formula:**
  $$\hat{p} \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$$
* **R Code:**
  ```r
  p_hat <- x / n
  z <- qnorm(1 - alpha / 2)
  se <- sqrt((p_hat * (1 - p_hat)) / n)
  round(c(p_hat - z * se, p_hat + z * se), 3)
  ```

---

### **D. Difference of Two Proportions ($p_1 - p_2$) — Slides 62–66**
* **Check:** Both independent samples have $\ge 10$ successes and $\ge 10$ failures.
* **Formula:**
  $$(\hat{p}_1 - \hat{p}_2) \pm Z_{1-\alpha/2} \cdot \sqrt{\frac{\hat{p}_1(1 - \hat{p}_1)}{n_1} + \frac{\hat{p}_2(1 - \hat{p}_2)}{n_2}}$$
* **R Code:**
  ```r
  p1 <- x1 / n1; p2 <- x2 / n2
  z <- qnorm(1 - alpha / 2)
  se <- sqrt((p1 * (1 - p1)) / n1 + (p2 * (1 - p2)) / n2)
  diff <- p1 - p2
  round(c(diff - z * se, diff + z * se), 3)
  ```

---

### **E. Population Variance ($\sigma^2$) & Standard Deviation ($\sigma$) — Slides 68–74**
* **Assumption:** Data **must** come from a normally distributed population (very sensitive to non-normality).
* **Formulas:**
  $$\frac{(n - 1)s^2}{\chi^2_{1-\alpha/2,\; n-1}} < \sigma^2 < \frac{(n - 1)s^2}{\chi^2_{\alpha/2,\; n-1}} \qquad\text{and}\qquad \sqrt{\text{lower}} < \sigma < \sqrt{\text{upper}}$$
* **R Code:**
  ```r
  chi2_lower <- qchisq(1 - alpha / 2, df = n - 1)  # larger value -> lower bound
  chi2_upper <- qchisq(alpha / 2, df = n - 1)      # smaller value -> upper bound

  var_lower <- (n - 1) * s^2 / chi2_lower
  var_upper <- (n - 1) * s^2 / chi2_upper

  sd_lower <- sqrt(var_lower)
  sd_upper <- sqrt(var_upper)

  round(c(var_lower, var_upper), 2)
  round(c(sd_lower, sd_upper), 2)
  ```

---

## 4. Top 5 Exam & R Traps to Avoid
1. **$\sigma^2$ vs. $\sigma$ (Variance vs. SD):** Check carefully whether the problem gives variance ($\sigma^2$) or standard deviation ($\sigma$ / $s$). Take $\sqrt{\cdot}$ when a formula needs SD, and don't double-square it when variance is already given!
2. **Use `1 - alpha/2`, NOT `1 - alpha`:** Always divide $\alpha$ by $2$ for two-sided confidence intervals.
3. **Pooled $t$ condition:** For two means with unknown variances, you only use `qnorm` if **both** $n_1 \ge 30$ and $n_2 \ge 30$. If **either** is $< 30$ (with equal variances), use pooled $t$ with **`df = n1 + n2 - 2`**.
4. **Proportions always use $Z$:** Never use `qt` for proportions—always `qnorm`.
5. **Chi-square denominator flip:** For $\sigma^2$, the **larger** $\chi^2$ (`1 - alpha/2`) goes in the **lower** bound's denominator, and the interval is **asymmetric**. Take square roots *at the very end* to get $\sigma$.


Assuming you are asking for explanations of **Questions 41, 42, 54, 48, 56, and 68** from the practice PDF, here is each one step by step:

---

### Question 41 (page 20) — Center of a confidence interval
A confidence interval for $\mu$ has the form $(\bar{x} - E,\; \bar{x} + E)$, so the sample mean $\bar{x}$ is always the **exact midpoint** of the interval:
$$\bar{x} = \frac{\text{lower} + \text{upper}}{2} = \frac{52.3 + 67.7}{2} = \frac{120}{2} = \mathbf{60}$$
* **Correct answer: A**

---

### Question 42 (page 21) — Margin of error from an interval
The total width of $(\bar{x} - E,\; \bar{x} + E)$ is $2E$, so the margin of error $E$ is **half the width**:
$$E = \frac{\text{upper} - \text{lower}}{2} = \frac{67.7 - 52.3}{2} = \frac{15.4}{2} = \mathbf{7.7}$$
*(Quick check: $60 \pm 7.7 = (52.3,\; 67.7)$.)*
* **Correct answer: A**

---

### Question 54 (page 25) — Point estimate of $p_1 - p_2$
A **point estimate** is just the sample version of the population parameter. Here, find both sample proportions and subtract in the exact order asked ($p_1 - p_2$):
* Factory A: $\hat{p}_1 = \frac{30}{200} = 0.15$
* Factory B: $\hat{p}_2 = \frac{25}{250} = 0.10$
* Difference: $\hat{p}_1 - \hat{p}_2 = 0.15 - 0.10 = \mathbf{0.05}$

*(Watch out for **D ($-0.05$)**, which flips the subtraction order.)*
* **Correct answer: B**

---

### Question 48 (page 23) — Point estimate of $\mu_1 - \mu_2$
Just like Question 54, the point estimate of the difference between two population means $\mu_1 - \mu_2$ is the difference of the two sample means:
$$\bar{x}_1 - \bar{x}_2 = 85 - 80 = \mathbf{5}$$
* **Correct answer: A**

---

### Question 56 (page 26) — Chi-square critical values
For a $99\%$ confidence interval for variance $\sigma^2$ with $n = 16$:
1. **Find the areas:** Confidence $99\% \implies \alpha = 0.01$, so $\alpha/2 = 0.005$ and $1 - \alpha/2 = 0.995$.
2. **Degrees of freedom:** $\text{df} = n - 1 = 16 - 1 = 15$.
3. **Use R (`qchisq`):** Unlike $Z$ and $t$, the $\chi^2$ distribution is **not symmetric** and is always positive, so you must look up both critical values:
   ```r
   qchisq(c(0.995, 0.005), df = 15)
   # [1] 32.801321  4.600916
   ```
*(Tip: Choice B has a negative number $-2.576$, which is impossible for $\chi^2$.)*
* **Correct answer: C** ($32.801$ and $4.601$)

---

### Question 68 (page 32) — $t$ confidence interval from raw data
Data: $4, 6, 8, 10, 12$ ($n = 5$). Because $\sigma$ is unknown and $n$ is small (from a normal population), use the **$t$-interval**: $\bar{x} \pm t_{1-\alpha/2,\, n-1}\frac{s}{\sqrt{n}}$.

1. **Sample mean ($\bar{x}$):**
   $$\bar{x} = \frac{4 + 6 + 8 + 10 + 12}{5} = \frac{40}{5} = 8$$
2. **Sample standard deviation ($s$):**
   Subtract $\bar{x}=8$ from each value: $-4, -2, 0, 2, 4$. Square and sum them: $16 + 4 + 0 + 4 + 16 = 40$. Divide by $n - 1 = 4$:
   $$s^2 = \frac{40}{4} = 10 \implies s = \sqrt{10} \approx 3.162$$
3. **Critical value:** For $95\%$ confidence and $\text{df} = 5 - 1 = 4$:
   `qt(0.975, df = 4)` $= 2.776$.
4. **Interval:**
   $$8 \pm 2.776 \times \frac{3.162}{\sqrt{5}} = 8 \pm 3.926 \implies \mathbf{(4.07,\; 11.93)}$$

In R:
```r
x <- c(4, 6, 8, 10, 12)
n <- length(x)
mean(x) + c(-1, 1) * qt(0.975, df = n - 1) * sd(x) / sqrt(n)
# [1] 4.073514 11.926486
```
* **Correct answer: A**

*(If you meant `41 42 54 48 56 68` as a dataset for a calculation rather than question numbers, let me know what you want computed for it!)*


# CH6:
Here is the explanation for **Slides 3, 4, and 5** from the **Hypothesis Testing** chapter:

---

### **Slide 3: What is Hypothesis Testing?**
Hypothesis Testing is like a **courtroom trial for numbers**. Instead of estimating a range (like Confidence Intervals did), you are **testing a specific claim** about a population parameter (such as a mean $\mu$ or proportion $p$).

It works in three basic steps:
1. **Make an initial assumption** about the population (e.g., *"The average lightbulb lasts 1000 hours"*).
2. **Collect sample data** (test a random batch of lightbulbs).
3. **Use probability** to check: *If the assumption were really true, how likely would it be to get sample data like ours?* If it's extremely unlikely, the data contradicts the assumption!

---

### **Slide 4: Population Claim and Sample Evidence**
This diagram shows the workflow of every hypothesis test:

$$\text{Population (Claim)} \;\xrightarrow{\text{random sample}}\; \text{Sample (Data)} \;\longrightarrow\; \text{Test Statistic}$$

* You usually can't test the entire population, so you take a **random sample**.
* You turn your sample data into a single number called a **test statistic** (like a $Z$-score or $t$-score).
* Then you compare that test statistic against what the population claim would predict.

---

### **Slide 5: Example — Quality Control**
This shows how to translate a word problem into formal hypotheses:

* **Scenario:** A manufacturer claims their lightbulbs last **$1000$ hours** on average. A consumer group wants to test if this claim is **false**.
* **Parameter:** $\mu =$ the true mean lifetime of all lightbulbs.
* **The Two Hypotheses:**
  1. **Null Hypothesis ($H_0$):** $\mu = 1000\text{ hours}$
     * This is the starting assumption / manufacturer's claim (always contains the "$=$" sign).
  2. **Alternative Hypothesis ($H_a$):** $\mu \neq 1000\text{ hours}$
     * This is what the consumer group is trying to show. Because "false" just means *different from $1000$* (could be lower *or* higher), we use **$\neq$** (a **two-tailed** test).


Here is the explanation for **Slides 6, 8, 9, 10, 11, and 12**:

---

### **Slide 6: Key Components**
These are the **5 core building blocks** of every hypothesis test:

1. **Null Hypothesis ($H_0$):** The starting assumption or status-quo claim (assumed true unless the data strongly proves otherwise).
2. **Alternative Hypothesis ($H_1$ or $H_a$):** The competing claim you are trying to find evidence for.
3. **Test Statistic:** A single number calculated from your sample (like $Z$ or $t$) that measures how far your sample result is from $H_0$.
4. **Level of Significance ($\alpha$):** Your strictness cutoff (often $0.05$ or $0.01$)—the maximum risk you're willing to take of rejecting $H_0$ when $H_0$ is actually true.
5. **P-value:** Assuming $H_0$ is true, the probability of getting sample results at least as extreme as yours (in the direction of $H_a$).
   * **Small p-value ($\text{p-value} < \alpha$):** Your result would be super rare if $H_0$ were true $\implies$ **Reject $H_0$**.

---

### **Slide 8: Steps in Hypothesis Testing**
Every problem in this chapter follows this **6-step checklist**:

1. **State $H_0$ and $H_a$** (write the hypotheses in math symbols).
2. **Choose $\alpha$** (given in the problem, usually $0.05$ or $0.01$).
3. **Select the test statistic** (decide between $Z$, $t$, or $\chi^2$).
4. **Identify the rejection region** (find the critical value cutoff(s) using $\alpha$).
5. **Calculate the observed statistic** (plug your sample data into the formula, and optionally find the p-value).
6. **Decide and state the conclusion** (*Reject $H_0$* or *Fail to reject $H_0$*, and explain what it means in plain English).

---

### **Slides 9 & 10: Structure of Hypotheses & Choosing the Direction**

#### **Slide 9: The Three Standard Forms**
Here $\theta$ stands for any population parameter ($\mu$, $p$, or $\sigma^2$) and $\theta_0$ is the claimed number:

| Form of $H_0$ | Form of $H_a$ | Test Type | Keywords in Problems |
| :--- | :--- | :--- | :--- |
| $H_0: \theta = \theta_0$ | **$H_a: \theta \neq \theta_0$** | **Two-tailed** | *"differs from"*, *"is not"*, *"changed"*, *"false"* |
| $H_0: \theta = \theta_0$ | **$H_a: \theta > \theta_0$** | **Right-tailed** | *"greater than"*, *"more than"*, *"exceeds"*, *"increases"* |
| $H_0: \theta = \theta_0$ | **$H_a: \theta < \theta_0$** | **Left-tailed** | *"less than"*, *"lower"*, *"shorter"*, *"decreases"* |

* **Why does $H_0$ always have "$=$"?** Even if a one-sided null logically means $\theta \le \theta_0$ or $\theta \ge \theta_0$, we always plug the **boundary value** ($\theta = \theta_0$) into the test statistic formula.

#### **Slide 10: $H_a$ Sets the Direction**
* **$H_a$** tells you which tail(s) of the curve to check:
  * $<$ $\rightarrow$ **left tail** (smaller)
  * $>$ $\rightarrow$ **right tail** (larger)
  * $\neq$ $\rightarrow$ **both tails** (either direction)
* **Important rule:** Always choose $<$, $>$, or $\neq$ from the **wording of the question BEFORE looking at the sample data**.

---

### **Slide 11: Example — Product Defects**
* **Problem:** A company claims its defect rate is **at most $5\%$** ($p \le 0.05$). Inspectors want to verify if this claim is violated.
* **Parameter:** $p =$ true proportion of defective items.
* **Hypotheses:**
  * **$H_0 : p = 0.05$** (boundary of "at most $5\%$"; company is telling the truth)
  * **$H_a : p > 0.05$** (inspectors are checking if defects *exceed* $5\%$)
* **Type:** **Right-tailed** (because $H_a$ uses $>$).

---

### **Slide 12: Example — Website Conversion Rate**
* **Problem:** Current conversion rate is $5\%$. A company tests whether a new website design **increases** the conversion rate.
* **Hypotheses:**
  * **$H_0 : p_{\text{new}} \le 0.05$** (no increase; calculations use the boundary **$0.05$**)
  * **$H_a : p_{\text{new}} > 0.05$** (new design *increases* conversion rate)
* **Type:** **Right-tailed** (again because $H_a$ uses $>$).

*(Notice how Slides 11 and 12 both show the exact rule from Slide 9: even though the null logically means $\le 0.05$, we use the boundary $0.05$ in our math!)*


Slides **11 and 12** are great examples of a classic tricky part in hypothesis testing: **deciding what goes into $H_0$ versus $H_a$** when a problem uses words like *"at most"* or *"increases"*.

Here is the step-by-step logic behind both slides:

---

### **The Golden Rule for Writing $H_0$ and $H_a$**
* **$H_0$ (Null Hypothesis)** *always* includes the **"equals"** part ($=$, $\le$, or $\ge$).
* **$H_a$ (Alternative Hypothesis)** *never* includes "equals" (it can only be **$<$**, **$>$**, or **$\neq$**).

---

### **Slide 11: Product Defects**
> *"A company claims their defect rate is **at most 5%**. Quality inspectors want to verify this claim."*

**Why is $H_0: p = 0.05$ and $H_a: p > 0.05$ (and NOT $< 0.05$)?**

1. **Translate the company's claim:** "At most $5\%$" means $p \le 0.05$ (5% or less). Because it contains **$\le$**, it **must** go in **$H_0$**.
2. **Ask: What would prove the company wrong?**
   * If inspectors find only $2\%$ defects ($p < 0.05$), the company's claim ("at most 5%") is still **true**!
   * The only way the company's claim is **false** is if defects **exceed $5\%$** ($p > 0.05$).
3. **Write the hypotheses:**
   * **$H_0 : p = 0.05$** *(we write the boundary value $0.05$ instead of $\le 0.05$ so we have a single number to plug into formulas later).*
   * **$H_a : p > 0.05$** *(right-tailed test, checking if defects are higher than claimed).*

---

### **Slide 12: Website Conversion Rate**
> *"A company wants to test whether a new website design **increases** the conversion rate compared to the old design. The current conversion rate is 5%."*

**How does this translate into hypotheses?**

1. **Look at what they want to prove:** "Increases the conversion rate" (compared to $5\%$) means **$p_{\text{new}} > 0.05$**. Because it is strictly **$>$** (no equals sign), this goes straight into **$H_a$**.
2. **What is the opposite (the skeptical/status-quo assumption)?** That the new design does **not** increase it—meaning it stays at $5\%$ or goes down: **$p_{\text{new}} \le 0.05$**. Because it has $\le$, it goes into **$H_0$**.
3. **Why does the slide say `calculations use 0.05`?**
   * You can't plug a whole range like "$\le 0.05$" into a formula for $Z$. You need **one exact number** for $p_0$, so you always use the **boundary value ($0.05$)** when calculating your test statistic.

---

### **Comparing Slides 11 & 12 Side-by-Side**
Notice that even though the stories are opposite in tone—in Slide 11, inspectors are trying to *catch* a bad defect rate, while in Slide 12, a company is trying to *prove* a good conversion rate—**both** end up with the exact same math setup:

| | Slide 11 (Defects) | Slide 12 (Conversion Rate) |
| :--- | :--- | :--- |
| **Claim / Goal** | Company claims $p \le 0.05$; inspectors test if it's violated | Company wants to prove $p_{\text{new}} > 0.05$ |
| **$H_0$** | $p = 0.05$ *(boundary of $p \le 0.05$)* | $p_{\text{new}} \le 0.05$ *(calculations use $0.05$)* |
| **$H_a$** | $p > 0.05$ | $p_{\text{new}} > 0.05$ |
| **Tail** | Right-tailed | Right-tailed |


Here is the explanation for **Slides 14 to 18**, which start the section on **Testing Hypotheses About One Population Mean ($\mu$)**:

---

### **Slide 14: Overview — Three Cases for One Mean**
Just like Confidence Intervals, testing a claim about a population mean ($\mu$) splits into **three cases** depending on whether you know $\sigma^2$ and your sample size:

1. **Known $\sigma^2$:** Use the **$Z$-test**.
2. **Unknown $\sigma^2$, large sample ($n \ge 30$):** Use the **$Z$-test** (replacing $\sigma$ with sample $s$).
3. **Unknown $\sigma^2$, small sample ($n < 30$, normal data):** Use the **$t$-test** (with $df = n - 1$).

*(Note on the slide: $n = 30$ is only a rule of thumb—outliers or heavy skewness still matter, and the $t$-test is also valid for larger normal samples.)*

---

### **Slide 15: Case 1 — Z-Test (Known $\sigma^2$)**
When the population variance $\sigma^2$ is **known** (and the population is normal or $n$ is large enough), the test statistic is:

$$Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}}$$

* **$\bar{X}$:** Sample mean (what you observed in your sample)
* **$\mu_0$:** Hypothesized mean (the claimed value from $H_0$)
* **$\sigma$:** Known population standard deviation *(if $\sigma^2$ is given, take $\sqrt{\sigma^2}$)*
* **$n$:** Sample size

---

### **Slide 16: What the Test Statistic Actually Measures**
Think of $Z$ as a **standardized ruler** centered at $0$ (which represents the null claim $\mu_0$):
* **1 unit on this ruler** = $1$ standard error ($\sigma / \sqrt{n}$).
* **The sign ($+$ or $-$)** tells you the **direction**: positive means $\bar{x}$ is above $\mu_0$; negative means $\bar{x}$ is below $\mu_0$.
* **The size (number)** tells you **how many standard errors** separate your sample mean from the claim. The farther $Z$ is from $0$, the stronger the evidence against $H_0$.

---

### **Slide 17: Decision Rules for the Z-Test**
Once you calculate your observed $z$-statistic, there are **two equivalent ways** to make your decision at significance level $\alpha$ (both always give the exact same answer!):

| Test Type ($H_a$) | Method 1: Critical Value (Reject $H_0$ if...) | Method 2: P-value Formula (Reject $H_0$ if $\text{P-value} < \alpha$) |
| :--- | :--- | :--- |
| **Two-tailed** ($H_a: \mu \neq \mu_0$) | $\|Z\| > Z_{1-\alpha/2}$ *(beyond $\pm$ cutoff)* | $\text{P-value} = 2 \cdot P(Z > \|z\|)$ *(both tails)* |
| **Right-tailed** ($H_a: \mu > \mu_0$) | $Z > Z_{1-\alpha}$ *(too far right)* | $\text{P-value} = P(Z > z)$ *(right tail)* |
| **Left-tailed** ($H_a: \mu < \mu_0$) | $Z < -Z_{1-\alpha}$ *(too far left)* | $\text{P-value} = P(Z < z)$ *(left tail)* |

*(Notice: For one-tailed tests, all of $\alpha$ goes into one tail, so you use **$1 - \alpha$** instead of $1 - \alpha/2$!)*

---

### **Slide 18: Visual Example of a Two-Tailed Rejection Region**
This diagram illustrates a **two-tailed test** at $\alpha = 0.05$:
* The total $\alpha = 0.05$ is split into **$0.025$ in the left tail** and **$0.025$ in the right tail**, giving cutoffs at **$-1.96$** and **$+1.96$** ($Z_{0.975} = 1.96$).
* **Red shaded tails = Rejection Region:** If your observed $z$ falls into *either* red tail, you **reject $H_0$**.
* **In this picture:** The observed result is $z = 0$ (dead center, matching $H_0$ perfectly), so it's nowhere near the red tails $\implies$ **Fail to reject $H_0$** ($p = 1.0000$).


Here is the explanation for **Slides 19 to 23**, which walk through a full **two-tailed Z-test** example (both by hand and in R):

---

### **Slide 19: Example — Testing Mean Fill Volume (Setup)**
* **Problem:** A beverage company claims its machine fills bottles to $500\text{ ml}$ on average. An inspector tests $n = 36$ bottles and finds a sample mean of $\bar{X} = 498\text{ ml}$. The population standard deviation is **known** ($\sigma = 6\text{ ml}$). Test whether the machine **needs adjustment** at $\alpha = 0.05$.
* **Given:**
  * $\mu_0 = 500$ (claimed mean)
  * $\bar{X} = 498$ (sample mean)
  * $\sigma = 6$ (known $\sigma \implies$ use **Case 1: Z-test**)
  * $n = 36$, $\alpha = 0.05$

---

### **Slide 20: Solution — Steps 1 & 2**

#### **Step 1: State Hypotheses**
$$H_0 : \mu = 500\text{ ml}$$
$$H_a : \mu \neq 500\text{ ml}$$
* **Why two-tailed ($\neq$)?** "Needs adjustment" means the machine is off-target in *either* direction—underfilling ($< 500$) OR overfilling ($> 500$).

#### **Step 2: Calculate Test Statistic**
$$Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}} = \frac{498 - 500}{6 / \sqrt{36}} = \frac{-2}{6 / 6} = \frac{-2}{1} = \mathbf{-2}$$
*(Our sample mean of $498\text{ ml}$ is **$2$ standard errors below** the claimed $500\text{ ml}$.)*

---

### **Slide 21: Solution — Steps 3 & 4**

#### **Step 3: Find Critical Value (for $\alpha = 0.05$, two-tailed)**
* Split $\alpha = 0.05$ across both tails ($0.025$ each):
  $$Z_{1-\alpha/2} = Z_{0.975} = \mathbf{1.96}$$
* **Rejection region:** $Z < -1.96$ **or** $Z > 1.96$ (same as $|Z| > 1.96$).

#### **Step 4: Make Decision (Both methods agree!)**
* **Using Critical Value:** Since $|Z| = |-2| = 2 > 1.96$ (it passes $-1.96$), **Reject $H_0$**.
* **Using P-value:**
  $$\text{P-value} = 2 \cdot P(Z > |-2|) = 2 \cdot P(Z > 2) \approx 2(0.02275) = \mathbf{0.0455}$$
  Since $0.0455 < \alpha = 0.05$, **Reject $H_0$**.
* **Conclusion:** There is sufficient evidence at the $5\%$ level that the true mean fill volume is not $500\text{ ml}$—the machine **needs adjustment**.

---

### **Slide 22: Visual Graph**
Shows the result on the Standard Normal curve:
* The red rejection tails start at **$-1.96$** and **$+1.96$**.
* The teal vertical line at **Observed $z = -2$** lands just to the **left of $-1.96$**, inside the red left tail $\implies$ **Reject $H_0$** ($p = 0.0455$).

---

### **Slide 23: R Code**
This runs the entire test automatically in R:

```r
mu0 <- 500; xbar <- 498; sigma <- 6; n <- 36
alpha <- 0.05

# 1. Calculate Z-statistic
z_stat <- (xbar - mu0) / (sigma / sqrt(n))          # -2

# 2. Critical value and two-tailed p-value
z_crit <- qnorm(1 - alpha / 2)                        # 1.96
p_value <- 2 * pnorm(abs(z_stat), lower.tail = FALSE) # 0.0455

# 3. Print formatted results
cat("Z-statistic:", sprintf("%.2f", z_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", abs(z_stat) > z_crit)
```

* **What `pnorm(abs(z_stat), lower.tail = FALSE)` does:**
  * `abs(z_stat)` turns `-2` into `+2`.
  * `lower.tail = FALSE` gives the right-tail area $P(Z > 2) = 0.02275$ (same as `1 - pnorm(2)`).
  * Multiplying by `2` adds both tails to give the two-tailed p-value **`0.0455`**.
* **Output:**
  * `Z-statistic: -2.00`
  * `P-value: 0.0455`
  * `Reject H0: TRUE`


*(Assuming "a d1" is a typo for **"and 1"**—here is a detailed breakdown of **Step 1** and **Step 4** from Slides 20–21!)*

---

### **Step 1 (Slide 20): Stating $H_0$ and $H_a$**

* **Read the claim:** *"A beverage company claims their machine fills bottles with **500 ml** on average."*
  * The claimed value goes into **$H_0$** with an equals sign:
    $$H_0 : \mu = 500\text{ ml}$$
* **Read what you're testing:** *"Test whether the machine **needs adjustment**."*
  * Notice it does **not** say *"fills too little"* ($< 500$) or *"fills too much"* ($> 500$).
  * The machine needs adjustment if the average is off in **either** direction, so we use **$\neq$**:
    $$H_a : \mu \neq 500\text{ ml} \quad (\text{Two-tailed test})$$

---

### **Step 4 (Slide 21): Making the Decision (Both Methods Explained)**

From Step 2, your sample gave **$Z = -2$**. From Step 3, your cutoffs for a $5\%$ ($\alpha = 0.05$) two-tailed test are **$-1.96$** and **$+1.96$**.

You can make the decision in **two ways**—they are mathematically linked and **always give the exact same answer**:

#### **Method 1: Critical Value Approach (Compare $Z$ to the cutoff)**
* The **rejection region** is anywhere beyond $\pm 1.96$ (i.e., $Z < -1.96$ or $Z > 1.96$, which is written shortly as $|Z| > 1.96$).
* Check your number: $|-2| = \mathbf{2}$, which is **greater than $1.96$** (on the number line, $-2$ is farther left than $-1.96$).
* Since $Z = -2$ landed inside the red rejection tail $\implies$ **Reject $H_0$**.

#### **Method 2: P-value Approach (Compare P-value to $\alpha$)**
1. **How you get `0.0455`:**
   * Because Step 1 is **two-tailed** ($\neq$), the p-value adds **both** extreme tails beyond $\pm 2$:
     $$\text{Left tail } P(Z < -2) = 0.02275 \qquad \text{Right tail } P(Z > 2) = 0.02275$$
     $$\text{P-value} = 2 \times 0.02275 = \mathbf{0.0455}$$
   * *(Meaning: If the machine truly averaged $500\text{ ml}$, there is only a $4.55\%$ chance of randomly getting a sample this far away from $500$.)*
2. **Apply the P-value rule** (*"If $p$ is low, $H_0$ must go!"*):
   * Compare P-value to $\alpha = 0.05$:
     $$0.0455 < 0.05 \implies \textbf{Reject } H_0$$

#### **How to State the Final Conclusion**
* **If you Reject $H_0$:** Say *"There **is sufficient evidence** to support $H_a$."*
  $\rightarrow$ *"There is sufficient evidence (at $\alpha = 0.05$) that the mean fill volume is not $500\text{ ml}$, so the machine needs adjustment."*
* **If you Fail to Reject $H_0$:** Say *"There is **insufficient evidence** to support $H_a$."*


**Calculating P-value in R**

I'm focusing on the user's question about p-value calculation in R, specifically for a two-tailed test with a Z-score of 2. I'm exploring various methods, beginning with a direct implementation using `pnorm`. My goal is to present this clearly to the user, who is an expert in their field, so they can learn with ease.


**Exploring Intuitive Methods**

I've delved into more intuitive R methods for calculating the p-value with a Z-score of -2. I found that the original method from the course slides (using `abs(z_stat)` and `lower.tail = FALSE`) yields the same result as two alternative approaches: multiplying the left tail probability by two (using `-abs(z_stat)`) and using the complement rule by subtracting the right tail probability from 1 and then multiplying it by two. The goal is clarity.




Here is the explanation for **Slides 24 to 28**, which walk through a complete **right-tailed Z-test** example:

---

### **Slide 24: Example — Testing Battery Life (Setup)**
* **Problem:** A manufacturer claims their new battery lasts **more than $100$ hours**. Assume lifetimes are normally distributed. A sample of $n = 25$ batteries gives $\bar{X} = 103$ hours, and the population standard deviation is **known** ($\sigma = 8$ hours). Test at $\alpha = 0.05$.
* **Why still use $Z$ when $n = 25 < 30$?**
  Because the population is **normal** AND **$\sigma$ is known** (still Case 1!).

---

### **Slide 25: Solution — Steps 1 & 2**

#### **Step 1: State Hypotheses**
$$H_0 : \mu = 100\text{ hours}$$
$$H_a : \mu > 100\text{ hours}$$
* **Why right-tailed ($>$)?** The claim specifically tests if the mean is **more than** $100$ hours.

#### **Step 2: Calculate Test Statistic**
$$Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}} = \frac{103 - 100}{8 / \sqrt{25}} = \frac{3}{8 / 5} = \frac{3}{1.6} = \mathbf{1.875}$$
*(The sample mean of $103$ is **$1.875$ standard errors above** $100$.)*

---

### **Slide 26: Solution — Steps 3 & 4**

#### **Step 3: Find Critical Value (Right-tailed, $\alpha = 0.05$)**
* Because it's **one-tailed** (right only), we do **NOT** divide $\alpha$ by $2$—all $5\%$ goes into the right tail:
  $$Z_{1-\alpha} = Z_{0.95} = \mathbf{1.645}$$
* **Rejection region:** $Z > 1.645$.

#### **Step 4: Make Decision (Both methods agree!)**
* **Using Critical Value:** Since $Z = 1.875 > 1.645$, **Reject $H_0$**.
* **Using P-value:**
  $$\text{P-value} = P(Z > 1.875) = \mathbf{0.0304}$$
  Since $0.0304 < \alpha = 0.05$, **Reject $H_0$**.
* **Conclusion:** There is sufficient evidence at the $5\%$ level to support the claim that the mean battery life exceeds $100$ hours.

---

### **Slide 27: Visual Graph**
Shows the Standard Normal curve under $H_0$:
* Only the **right tail** (past **$1.645$**) is shaded red (total area $\alpha = 0.05$).
* The teal line at **Observed $z = 1.875$** lands to the **right of $1.645$**, inside the red rejection tail $\implies$ **Reject $H_0$** ($p = 0.0304$).

---

### **Slide 28: R Code**
Compare this to the two-tailed R code on Slide 23—notice the **3 changes** for a **right-tailed** test:

```r
mu0 <- 100; xbar <- 103; sigma <- 8; n <- 25
alpha <- 0.05

# 1. Calculate Z-statistic
z_stat <- (xbar - mu0) / (sigma / sqrt(n))     # 1.875

# 2. Right-tailed critical value & p-value
z_crit <- qnorm(1 - alpha)                       # 1.645 (NO /2 !)
p_value <- pnorm(z_stat, lower.tail = FALSE)     # 0.0304 (NO 2* !)

cat("Z-statistic:", sprintf("%.3f", z_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", z_stat > z_crit)               # checks right tail only
```
* **Output:**
  * `Z-statistic: 1.875`
  * `P-value: 0.0304`
  * `Reject H0: TRUE`


Slides **29 to 39** cover **Case 2 for testing one mean**: when the population variance **$\sigma^2$ is unknown**, **AND** the sample size is **large ($n \ge 30$)**. It walks through two examples: a **two-tailed** test and a **left-tailed** test.

---

### **Slide 29: Case 2 — Unknown $\sigma^2$, Large Sample**
When you don't know $\sigma$ (only sample $s$ is given) and your sample is large enough, replace $\sigma$ with **$s$** in the $Z$-formula:

$$Z = \frac{\bar{X} - \mu_0}{s / \sqrt{n}}$$

---

### **Slides 30 to 34: Example 1 — Customer Wait Times (Two-Tailed Test)**

* **Slide 30 (Setup):**
  * Claimed mean wait time: $\mu_0 = 10\text{ min}$
  * Sample ($n = 40 \ge 30$): $\bar{X} = 11.2\text{ min}$, $s = 2.5\text{ min}$
  * Significance level: $\alpha = 0.05$
  * Question: Does the true mean **differ** from $10$ minutes?

* **Slide 31 (Steps 1 & 2):**
  * **Hypotheses:** $H_0: \mu = 10$ vs. $H_a: \mu \neq 10$ *(two-tailed because of "differs")*
  * **Test statistic:**
    $$Z = \frac{11.2 - 10}{2.5 / \sqrt{40}} = \mathbf{3.04}$$

* **Slides 32 & 33 (Steps 3, 4 & Visual):**
  * **Critical value ($\alpha = 0.05$, two-tailed):** $\pm Z_{0.975} = \pm \mathbf{1.96}$
  * **Decision:**
    * *Critical value:* $|Z| = 3.04 > 1.96$ (far inside the right red rejection tail) $\implies$ **Reject $H_0$**.
    * *P-value:* $2 \cdot P(Z > 3.04) = \mathbf{0.0024} < 0.05 \implies$ **Reject $H_0$**.
  * **Conclusion:** Sufficient evidence that the true mean wait time differs from $10$ minutes.

* **Slide 34 (R Code):**
  ```r
  mu0 <- 10; xbar <- 11.2; s <- 2.5; n <- 40; alpha <- 0.05
  z_stat <- (xbar - mu0) / (s / sqrt(n))            # 3.04
  z_crit <- qnorm(1 - alpha / 2)                    # 1.96
  p_value <- 2 * pnorm(abs(z_stat), lower.tail = FALSE) # 0.0024
  abs(z_stat) > z_crit                              # TRUE (Reject H0)
  ```

---

### **Slides 35 to 39: Example 2 — Download Speed (Left-Tailed Test at $\alpha = 0.01$)**

* **Slide 35 (Setup):**
  * ISP claims speeds of **at least $50$ Mbps** ($\mu_0 = 50$). Consumer group suspects it's **lower**.
  * Sample ($n = 45 \ge 30$): $\bar{X} = 48.5\text{ Mbps}$, $s = 4.8\text{ Mbps}$
  * Significance level: **$\alpha = 0.01$** ($1\%$ level — stricter than $5\%$!)

* **Slide 36 (Steps 1 & 2):**
  * **Hypotheses:** $H_0: \mu = 50$ vs. $H_a: \mu < 50$ *(left-tailed because of "less than")*
  * **Test statistic:**
    $$Z = \frac{48.5 - 50}{4.8 / \sqrt{45}} = \mathbf{-2.10}$$

* **Slides 37 & 38 (Steps 3, 4 & Visual — "The cutoff matters"):**
  * **Critical value ($\alpha = 0.01$, left-tailed):**
    $$-Z_{1-\alpha} = -Z_{0.99} = \mathbf{-2.326}$$
    Rejection region: $Z < -2.326$ (farther left than $-2.326$).
  * **Decision:**
    * *Critical value:* $Z = -2.10$ is **to the right** of $-2.326$ ($-2.10 > -2.326$), so it misses the red rejection tail $\implies$ **Fail to reject $H_0$**.
    * *P-value:* $P(Z < -2.10) = \mathbf{0.0180}$. Since $0.0180 > \alpha = 0.01 \implies$ **Fail to reject $H_0$**.
  * **Conclusion:** At the $1\%$ level, there is insufficient evidence that the mean speed is less than $50$ Mbps. *(Notice: if $\alpha$ had been $0.05$, we WOULD have rejected because $0.0180 < 0.05$—that's why Slide 38 emphasizes that the cutoff $\alpha$ matters!)*

* **Slide 39 (R Code — Left-Tailed):**
  ```r
  mu0 <- 50; xbar <- 48.5; s <- 4.8; n <- 45; alpha <- 0.01
  z_stat <- (xbar - mu0) / (s / sqrt(n))   # -2.10
  z_crit <- -qnorm(1 - alpha)              # -2.326 (or simply qnorm(alpha))
  p_value <- pnorm(z_stat)                 # 0.0180 (left tail directly!)
  z_stat < z_crit                          # FALSE (Fail to reject H0)
  ```
  *Notice that for a **left-tailed** test in R, `pnorm(z_stat)` directly gives the left-tail p-value—no `lower.tail = FALSE` and no `2 *`!*



Let's zoom in on **Slides 37 and 38** step by step—especially the negative numbers and why Slide 38 says **"the cutoff matters."**

*(Quick context from Slide 36: We are testing $H_a: \mu < 50$ Mbps at a strict **$1\%$ significance level ($\alpha = 0.01$)**, and our sample gave **$Z = -2.10$**.)*

---

### **1. Finding the Cutoff (Step 3 on Slide 37)**
* Because $H_a: \mu < 50$ is **left-tailed**, the rejection zone (red area) is on the **far left**.
* Because $\alpha = 0.01$, only the **bottom $1\%$** of the curve is red (leaving $99\% = 0.99$ to the right).
* From the Z-table, $Z_{0.99} = 2.326$. Put a minus sign for the left side $\implies$ cutoff is **$-2.326$** *(in R: `qnorm(0.01)` $= -2.326$)*.
* **Rejection rule:** We only reject $H_0$ if $Z$ lands **farther left than $-2.326$** (written as $Z < -2.326$, like $-2.5$ or $-3.0$).

---

### **2. Checking Where Our Sample Lands (Step 4 & Slide 38 Picture)**
Be careful with negative numbers! Look at the order on the number line from left to right:

$$\xleftarrow{\text{RED REJECTION ZONE}}\; \mathbf{-2.326} \;\longleftarrow\; \mathbf{-2.10} \;\longleftarrow\; \mathbf{0}$$

* Moving left from $0$, you hit **$-2.10$ first**—you have **not** reached $-2.326$ yet!
* Because $-2.10$ is **to the right** of $-2.326$ ($-2.10 > -2.326$), the teal line on Slide 38 **stops outside** the red rejection zone.
* **Result:** **Fail to reject $H_0$**.

---

### **3. Checking with the P-value (Same Result)**
* **P-value** $= P(Z < -2.10) = \mathbf{0.0180}$ ($1.80\%$). *(In R: `pnorm(-2.10)`)*
* Compare P-value to our strict $\alpha = 0.01$ ($1.00\%$):
  $$0.0180 > 0.01 \implies \textbf{Fail to reject } H_0$$
* **Plain-English Conclusion:** At the $1\%$ level, there is **not enough evidence** to prove the true average download speed is below $50$ Mbps.

---

### **4. Why Slide 38 Says *"The cutoff matters"***
Even though the sample speed ($48.5$) was lower than $50$, **your decision changes depending on $\alpha$:**
* If we had used **$\alpha = 0.05$ ($5\%$)**, the left cutoff would be **$-1.645$**, and $p = 0.0180 < 0.05$ $\implies$ **Reject $H_0$**.
* Because we used a stricter **$\alpha = 0.01$ ($1\%$)**, the cutoff moved farther out to **$-2.326$**, and $p = 0.0180 > 0.01$ $\implies$ **Fail to reject $H_0$**.

That's why the subtitle on Slide 38 says *"the cutoff matters"*—where $\alpha$ sets the red line decides whether $-2.10$ is extreme enough or not!


Here is the explanation for **Slides 40 to 44**, which finish Case 2 (unknown $\sigma$, large sample $n \ge 30$) with a **right-tailed** example:

---

### **Slide 40: Example — Testing Study Time Impact (Setup)**
* **Problem:** A college claims a new study program increases average test scores **above $75$ points**. A sample of $n = 36$ students has a mean score of $\bar{X} = 77.5$ and a **sample standard deviation** of $s = 6.2$ points. Test if the true mean exceeds $75$ at $\alpha = 0.05$.
* **Why Case 2 ($Z$-test with $s$)?**
  True $\sigma$ is **unknown** (only sample $s = 6.2$ is given) and the sample is **large ($n = 36 \ge 30$)**.

---

### **Slide 41: Solution — Steps 1 & 2**

#### **Step 1: State Hypotheses**
$$H_0 : \mu = 75\text{ points}$$
$$H_a : \mu > 75\text{ points}$$
* **Why right-tailed ($>$)?** We are testing whether the mean score **exceeds** ("above") $75$.

#### **Step 2: Calculate Test Statistic**
$$Z = \frac{\bar{X} - \mu_0}{s / \sqrt{n}} = \frac{77.5 - 75}{6.2 / \sqrt{36}} = \frac{2.5}{6.2 / 6} = \frac{2.5}{1.0333} \approx \mathbf{2.42}$$
*(The sample mean $77.5$ is **$2.42$ standard errors above** $75$.)*

---

### **Slide 42: Solution — Steps 3 & 4**

#### **Step 3: Find Critical Value (Right-tailed, $\alpha = 0.05$)**
* All $5\%$ goes into the **right tail** (so $1 - \alpha = 0.95$):
  $$Z_{1-\alpha} = Z_{0.95} = \mathbf{1.645}$$
* **Rejection region:** $Z > 1.645$.

#### **Step 4: Make Decision (Both methods agree!)**
* **Using Critical Value:** Since $Z = 2.42 > 1.645$, **Reject $H_0$**.
* **Using P-value:**
  $$\text{P-value} = P(Z > 2.42) = \mathbf{0.0078}$$
  Since $0.0078 < \alpha = 0.05$, **Reject $H_0$**.
* **Conclusion:** There is sufficient evidence at the $5\%$ level to conclude that the true mean score exceeds $75$ points.

---

### **Slide 43: Visual Graph**
Shows the result on the Standard Normal curve under $H_0$:
* The red rejection tail on the right starts at **$1.645$** (area $\alpha = 0.05$).
* The teal line at **Observed $z = 2.42$** is well past **$1.645$**, deep inside the red rejection region $\implies$ **Reject $H_0$** ($p = 0.0078$).

---

### **Slide 44: R Code**
Because this is a **right-tailed** test, notice we use `1 - alpha` (no `/2`), `lower.tail = FALSE` (no `2 *`), and `z_stat > z_crit`:

```r
mu0 <- 75; xbar <- 77.5; s <- 6.2; n <- 36
alpha <- 0.05

# 1. Calculate Z-statistic (using s)
z_stat <- (xbar - mu0) / (s / sqrt(n))          # 2.42

# 2. Right-tailed critical value and p-value
z_crit <- qnorm(1 - alpha)                        # 1.645
p_value <- pnorm(z_stat, lower.tail = FALSE)      # 0.0078

cat("Z-statistic:", sprintf("%.2f", z_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", z_stat > z_crit)
```
* **Output:**
  * `Z-statistic: 2.42`
  * `P-value: 0.0078`
  * `Reject H0: TRUE`


Here is the complete cheat sheet for **all Critical Value and P-value cases** across the **$Z$-test**, **$t$-test**, and **$\chi^2$-test**, along with the exact R commands for each one.

---

### **Universal Decision Rule (Applies to EVERY Test)**
* **Using P-value:** Reject $H_0$ if **`p_value < alpha`** *(or $\le \alpha$)*.
* **Using Critical Value:** Reject $H_0$ if your test statistic lands past the cutoff (inside the rejection region).

---

## 1. Z-Test Cases (Normal Distribution)
*(Used for: 1 Mean [known $\sigma$ or $n \ge 30$], 2 Means [known $\sigma$ or both $n \ge 30$], 1 Proportion, 2 Proportions)*

| Tail Type ($H_a$) | Critical Value & Reject Rule | R Code for Critical Value & Reject | P-value Formula | R Code for P-value |
| :--- | :--- | :--- | :--- | :--- |
| **Two-tailed** ($\neq$) | Cutoffs: $\pm Z_{1-\alpha/2}$<br>Reject if $\|Z\| > Z_{1-\alpha/2}$ | `z_crit <- qnorm(1 - alpha/2)`<br>`abs(z_stat) > z_crit` | $2\,P(Z > \|z\|)$ | `2 * pnorm(abs(z_stat), lower.tail = FALSE)`<br>*(or `2 * pnorm(-abs(z_stat))`)* |
| **Right-tailed** ($>$) | Cutoff: $Z_{1-\alpha}$<br>Reject if $Z > Z_{1-\alpha}$ | `z_crit <- qnorm(1 - alpha)`<br>`z_stat > z_crit` | $P(Z > z)$ | `pnorm(z_stat, lower.tail = FALSE)`<br>*(or `1 - pnorm(z_stat)`)* |
| **Left-tailed** ($<$) | Cutoff: $-Z_{1-\alpha}$ *(or $Z_\alpha$)*<br>Reject if $Z < -Z_{1-\alpha}$ | `z_crit <- qnorm(alpha)` *(or `-qnorm(1 - alpha)`)*<br>`z_stat < z_crit` | $P(Z < z)$ | `pnorm(z_stat)` |

---

## 2. t-Test Cases ($t$-Distribution)
*(Used for: 1 Mean [unknown $\sigma$, $n < 30$] with `df <- n - 1`; 2 Means [unknown equal variances, small sample] with `df <- n1 + n2 - 2`)*

| Tail Type ($H_a$) | Critical Value & Reject Rule | R Code for Critical Value & Reject | P-value Formula | R Code for P-value |
| :--- | :--- | :--- | :--- | :--- |
| **Two-tailed** ($\neq$) | Cutoffs: $\pm t_{1-\alpha/2,\, df}$<br>Reject if $\|t\| > t_{1-\alpha/2,\, df}$ | `t_crit <- qt(1 - alpha/2, df)`<br>`abs(t_stat) > t_crit` | $2\,P(T > \|t\|)$ | `2 * pt(abs(t_stat), df, lower.tail = FALSE)`<br>*(or `2 * pt(-abs(t_stat), df)`)* |
| **Right-tailed** ($>$) | Cutoff: $t_{1-\alpha,\, df}$<br>Reject if $t > t_{1-\alpha,\, df}$ | `t_crit <- qt(1 - alpha, df)`<br>`t_stat > t_crit` | $P(T > t)$ | `pt(t_stat, df, lower.tail = FALSE)`<br>*(or `1 - pt(t_stat, df)`)* |
| **Left-tailed** ($<$) | Cutoff: $-t_{1-\alpha,\, df}$ *(or $t_{\alpha,\, df}$)*<br>Reject if $t < -t_{1-\alpha,\, df}$ | `t_crit <- qt(alpha, df)` *(or `-qt(1 - alpha, df)`)*<br>`t_stat < t_crit` | $P(T < t)$ | `pt(t_stat, df)` |

---

## 3. Chi-Square ($\chi^2$) Test Cases (Variance $\sigma^2$)
*(Used for: 1 Population Variance with `df <- n - 1`. ⚠️ Unlike $Z$ and $t$, $\chi^2$ is **not symmetric** and is always positive, so a two-tailed test has **two different** critical values!)*

| Tail Type ($H_a$) | Critical Value & Reject Rule | R Code for Critical Value & Reject | R Code for P-value |
| :--- | :--- | :--- | :--- |
| **Two-tailed** ($\sigma^2 \neq \sigma_0^2$) | Cutoffs: $\chi^2_{\alpha/2,\, df}$ and $\chi^2_{1-\alpha/2,\, df}$<br>Reject if $\chi^2 < \chi^2_{\alpha/2}$ or $\chi^2 > \chi^2_{1-\alpha/2}$ | `chi2_lower <- qchisq(alpha/2, df)`<br>`chi2_upper <- qchisq(1 - alpha/2, df)`<br>`chi2_stat < chi2_lower \|\| chi2_stat > chi2_upper` | `2 * min(pchisq(chi2_stat, df), pchisq(chi2_stat, df, lower.tail = FALSE))` |
| **Right-tailed** ($\sigma^2 > \sigma_0^2$) | Cutoff: $\chi^2_{1-\alpha,\, df}$<br>Reject if $\chi^2 > \chi^2_{1-\alpha}$ | `chi2_crit <- qchisq(1 - alpha, df)`<br>`chi2_stat > chi2_crit` | `pchisq(chi2_stat, df, lower.tail = FALSE)` |
| **Left-tailed** ($\sigma^2 < \sigma_0^2$) | Cutoff: $\chi^2_{\alpha,\, df}$<br>Reject if $\chi^2 < \chi^2_{\alpha}$ | `chi2_crit <- qchisq(alpha, df)`<br>`chi2_stat < chi2_crit` | `pchisq(chi2_stat, df)` |

---

### **Easy Pattern to Remember in R**
1. **Critical values always use `q...()`** (`qnorm`, `qt`, `qchisq`):
   * Two-tailed $\rightarrow$ **`1 - alpha/2`** *(plus `alpha/2` for $\chi^2$)*
   * Right-tailed $\rightarrow$ **`1 - alpha`**
   * Left-tailed $\rightarrow$ **`alpha`**
2. **P-values always use `p...()`** (`pnorm`, `pt`, `pchisq`):
   * Two-tailed ($Z, t$) $\rightarrow$ **`2 * p...(abs(stat), ..., lower.tail = FALSE)`**
   * Right-tailed $\rightarrow$ **`p...(stat, ..., lower.tail = FALSE)`**
   * Left-tailed $\rightarrow$ **`p...(stat, ...)`** *(default `lower.tail = TRUE` gives the left tail!)*



Here is the explanation for **Slides 45 to 52**, which cover **Case 3 for testing one mean**: when **$\sigma^2$ is unknown** and the **sample size is small ($n < 30$)**, so we use the **$t$-test**.

---

### **Slides 45 & 46: Case 3 — The $t$-Test & Why the Curve Has Heavier Tails**

* **When to use it:**
  1. Population variance $\sigma^2$ is **unknown** (you only have sample $s$).
  2. Sample size is small (**$n < 30$**).
  3. Population is assumed **normal**.

* **Test Statistic Formula:**
  $$t = \frac{\bar{X} - \mu_0}{s / \sqrt{n}} \qquad \text{with Degrees of Freedom } df = n - 1$$

* **Why not use $Z$? (Slide 46):**
  Because you are estimating $\sigma$ from a small sample ($s$), there is extra uncertainty. The $t$-curve accounts for this by having **heavier (fatter) tails** than the Standard Normal curve—meaning the critical cutoffs are slightly farther out than $\pm 1.96$.

---

### **Slide 47: Decision Rules for the $t$-Test**
Works the exact same way as the $Z$-test, except all cutoffs and p-values come from the **$t$-distribution with $df = n - 1$**:
* **Two-tailed ($H_a: \mu \neq \mu_0$):** Reject $H_0$ if $|t| > t_{1-\alpha/2,\, n-1}$; $\quad\text{P-value} = 2\,P(T > |t|)$
* **Right-tailed ($H_a: \mu > \mu_0$):** Reject $H_0$ if $t > t_{1-\alpha,\, n-1}$; $\quad\text{P-value} = P(T > t)$
* **Left-tailed ($H_a: \mu < \mu_0$):** Reject $H_0$ if $t < -t_{1-\alpha,\, n-1}$; $\quad\text{P-value} = P(T < t)$

---

### **Slides 48 to 51: Example — Testing Reaction Time (Two-Tailed $t$-Test)**

* **Slide 48 (Setup):**
  * Claimed mean reaction time: $\mu_0 = 1.2\text{ s}$
  * Small sample ($n = 12 < 30$), assumed normal: $\bar{X} = 1.4\text{ s}$, $s = 0.3\text{ s}$
  * $\alpha = 0.05$, and **$df = 12 - 1 = 11$**.
  * Question: Is the mean reaction time **different from $1.2$**?

* **Slide 49 (Steps 1 & 2):**
  * **Hypotheses:** $H_0: \mu = 1.2$ vs. $H_a: \mu \neq 1.2$ *(two-tailed because of "different from")*
  * **Test statistic:**
    $$t = \frac{1.4 - 1.2}{0.3 / \sqrt{12}} = \mathbf{2.309}$$

* **Slides 50 & 51 (Steps 3, 4 & Visual):**
  * **Critical value ($\alpha = 0.05$, two-tailed, $df = 11$):**
    $$t_{0.975,\, 11} = \mathbf{2.201} \quad (\text{Rejection region: } t < -2.201 \text{ or } t > 2.201)$$
  * **Decision:**
    * *Critical value:* $|t| = 2.309 > 2.201$ (lands past $+2.201$ in the upper red tail) $\implies$ **Reject $H_0$**.
    * *P-value:* $2 \cdot P(T_{11} > 2.309) = \mathbf{0.0413} < 0.05 \implies$ **Reject $H_0$**.
  * **Conclusion:** Sufficient evidence at the $5\%$ level that the true mean reaction time differs from $1.2$ seconds.

---

### **Slide 52: R Code**
Notice it follows the same pattern as $Z$-test R code, just replacing `qnorm`/`pnorm` with **`qt(..., df)`** and **`pt(..., df)`**:

```r
mu0 <- 1.2; xbar <- 1.4; s <- 0.3; n <- 12
alpha <- 0.05; df <- n - 1                           # df = 11

# 1. Calculate t-statistic
t_stat <- (xbar - mu0) / (s / sqrt(n))               # 2.309

# 2. Critical value and two-tailed p-value
t_crit <- qt(1 - alpha / 2, df)                      # 2.201
p_value <- 2 * pt(abs(t_stat), df, lower.tail = FALSE) # 0.0413

cat("t-statistic:", sprintf("%.3f", t_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", abs(t_stat) > t_crit)
```
* **Output:**
  * `t-statistic: 2.309`
  * `P-value: 0.0413`
  * `Reject H0: TRUE`


Here is the explanation for **Slides 58 to 61**, which introduce **Hypothesis Testing for One Population Proportion ($p$)** (yes/no or percentage data):

---

### **Slide 58: Introduction & Assumptions**
* **Goal:** Compare what you observed in your sample (**$\hat{p}$**) against the claimed population proportion (**$p_0$**) to see if the difference is statistically significant.
* **Assumptions required before running the test:**
  1. **Independent binary observations** (each item/person is a random "yes/no" or "success/failure" trial; if sampling without replacement, the sample is a small fraction of the whole population).
  2. **Success–Failure Condition (using $p_0$):**
     $$n p_0 \ge 10 \quad\text{and}\quad n(1 - p_0) \ge 10$$
     *(Notice: In Confidence Intervals we checked this with $\hat{p}$, because we didn't have a claim. In Hypothesis Testing, we assume $H_0$ is true, so we use **$p_0$**!)*

---

### **Slide 59: Test Statistic for One Proportion**
For testing $H_0: p = p_0$, use the large-sample **$Z$-statistic**:

$$z = \frac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1 - p_0)}{n}}}$$

* **$\hat{p} = \dfrac{x}{n}$:** Sample proportion ($x =$ number of successes, $n =$ sample size).
* **$p_0$:** Claimed population proportion from $H_0$.

> ⚠️ **Important Exam Trap (CI vs. Hypothesis Test):**
> * **Confidence Interval:** Standard error uses **$\hat{p}(1 - \hat{p})$**.
> * **Hypothesis Test:** Standard error uses **$p_0(1 - p_0)$**, because the entire test assumes $H_0$ ($p = p_0$) is true!

---

### **Slide 60: From Counts to a Sample Proportion**
This 100-dot grid previews the next example ($n = 100$ voters):
* **$55$ teal dots** = supporters, **$45$ empty circles** = other voters.
* Turn the count into a sample proportion: $\hat{p} = \dfrac{55}{100} = \mathbf{0.55}$.
* Compare that observed $\hat{p} = 0.55$ against the claimed $p_0 = 0.60$.

---

### **Slide 61: Decision Rules for Proportion Z-Test**
Because the test statistic is still **$Z$**, the decision rules are identical to the $Z$-test for means:

* **Two-tailed ($H_a: p \neq p_0$):** Reject $H_0$ if $|Z| > Z_{1-\alpha/2}$; $\quad\text{P-value} = 2\,P(Z > |z|)$
* **Right-tailed ($H_a: p > p_0$):** Reject $H_0$ if $Z > Z_{1-\alpha}$; $\quad\text{P-value} = P(Z > z)$
* **Left-tailed ($H_a: p < p_0$):** Reject $H_0$ if $Z < -Z_{1-\alpha}$; $\quad\text{P-value} = P(Z < z)$

**Key Point:** The smaller the p-value, the stronger the evidence against $H_0$ (and we reject $H_0$ whenever $\text{p-value} < \alpha$).



Here is the explanation for **Slides 62 to 66**, which walk through a full **two-tailed proportion $Z$-test** example:

---

### **Slide 62: Example — Testing Voter Support (Setup)**
* **Problem:** A survey claims **$60\%$** of voters support a candidate ($p_0 = 0.60$). A random sample of $n = 100$ voters has $55$ supporters ($\hat{p} = \frac{55}{100} = 0.55$). Test at $\alpha = 0.05$ whether the claim holds.
* **Condition check:** $np_0 = 100(0.60) = 60 \ge 10$ and $n(1 - p_0) = 100(0.40) = 40 \ge 10$ ✅ (Normal approximation is valid).

---

### **Slide 63: Solution — Steps 1 & 2**

#### **Step 1: State Hypotheses**
$$H_0 : p = 0.60$$
$$H_a : p \neq 0.60$$
* **Why two-tailed ($\neq$)?** Testing whether the claim "holds" checks for any deviation from $60\%$ in either direction.

#### **Step 2: Calculate Test Statistic**
$$Z = \frac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1 - p_0)}{n}}} = \frac{0.55 - 0.60}{\sqrt{\dfrac{0.60 \cdot 0.40}{100}}} = \frac{-0.05}{0.04899} \approx \mathbf{-1.02}$$
*(Notice again: the denominator uses **$p_0 = 0.60$** and $1 - p_0 = 0.40$, NOT $\hat{p} = 0.55$!)*

---

### **Slide 64: Solution — Steps 3 & 4**

#### **Step 3: Find Critical Value ($\alpha = 0.05$, two-tailed)**
* $Z_{1-\alpha/2} = Z_{0.975} = \mathbf{1.96}$
* **Rejection region:** $Z < -1.96$ or $Z > 1.96$.

#### **Step 4: Make Decision (Both methods agree!)**
* **Using Critical Value:** $|Z| = |-1.02| = 1.02 < 1.96$ $\implies$ **Fail to reject $H_0$**.
* **Using P-value:** $\text{P-value} = 2 \cdot P(Z > 1.02) = \mathbf{0.3074} > \alpha = 0.05$ $\implies$ **Fail to reject $H_0$**.
* **Conclusion:** There is **not enough evidence** to refute the claim that $60\%$ of voters support the candidate (getting $55\%$ in a sample of $100$ could easily happen by random chance even if the true rate is $60\%$).

---

### **Slide 65: Visual Graph**
* The teal line at **Observed $z = -1.02$** sits comfortably inside the middle white region between $-1.96$ and $+1.96$, nowhere near the red rejection tails $\implies$ **Fail to reject $H_0$** ($p = 0.3074$).

---

### **Slide 66: R Code**
```r
p0 <- 0.60; phat <- 0.55; n <- 100
alpha <- 0.05

# 1. Calculate Z-statistic (using p0 in denominator!)
z_stat <- (phat - p0) / sqrt((p0 * (1 - p0)) / n)    # -1.02

# 2. Two-tailed critical value and p-value
z_crit <- qnorm(1 - alpha / 2)                       # 1.96
p_value <- 2 * pnorm(abs(z_stat), lower.tail = FALSE) # 0.3074

cat("Z-statistic:", sprintf("%.2f", z_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", abs(z_stat) > z_crit)
```
* **Output:**
  * `Z-statistic: -1.02`
  * `P-value: 0.3074`
  * `Reject H0: FALSE`


Here is the explanation for **Slides 78 to 81**, which introduce **Hypothesis Testing for the Difference Between Two Proportions ($p_1 - p_2$)** (comparing percentages across two independent groups):

---

### **Slide 78: Introduction & Assumptions**
* **Goal:** Compare two sample proportions ($\hat{p}_1$ and $\hat{p}_2$) to test whether there is a statistically significant difference between the two populations ($p_1 - p_2$).
* **Assumptions:**
  1. The two samples are **independent** of each other.
  2. Within each sample, observations are random and binary (yes/no).
  3. **Pooled Success–Failure Condition:** Expected successes and failures in both groups (using the pooled proportion) are **at least $10$ each**.

---

### **Slide 79: Test Statistic for Two Proportions**
When testing **$H_0 : p_1 = p_2$** (or $H_0 : p_1 - p_2 = 0$), use the large-sample **$Z$-statistic**:

$$z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1 - \hat{p})\left(\dfrac{1}{n_1} + \dfrac{1}{n_2}\right)}}$$

where:
* $\hat{p}_1 = \dfrac{x_1}{n_1}$ and $\hat{p}_2 = \dfrac{x_2}{n_2}$ are the two sample proportions.
* **$\hat{p} = \dfrac{x_1 + x_2}{n_1 + n_2}$** is the **pooled proportion** (combining both groups into one big sample).

> ⚠️ **Important Exam Trap (CI vs. Hypothesis Test for 2 Proportions):**
> * **Confidence Interval:** Does **NOT** pool—uses $\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1} + \frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$ separately.
> * **Hypothesis Test ($H_0: p_1 = p_2$):** **DOES pool**—because under $H_0$, we assume both groups share **one common proportion**, so we combine all successes and sample sizes into $\hat{p}$!

---

### **Slide 80: How Pooling Counts Works**
This visual illustrates pooling with two schools of different sizes:
* **School A:** $90$ of $150$ pass ($60\%$)
* **School B:** $120$ of $200$ pass ($60\%$)
* **Pooled proportion:**
  $$\hat{p} = \frac{90 + 120}{150 + 200} = \frac{210}{350} = \mathbf{0.60}$$

*(Tip: Always pool by adding the **counts** $\frac{x_1 + x_2}{n_1 + n_2}$—do NOT just take a 50/50 average of $\hat{p}_1$ and $\hat{p}_2$, because the larger group should have more weight!)*

---

### **Slide 81: Decision Rules for Two Proportions**
Once you have your $z$-statistic, the rules are the exact same $Z$-test rules:
* **Two-tailed ($H_a: p_1 - p_2 \neq 0$):** Reject $H_0$ if $|Z| > Z_{1-\alpha/2}$; $\quad\text{P-value} = 2\,P(Z > |z|)$
* **Right-tailed ($H_a: p_1 - p_2 > 0$):** Reject $H_0$ if $Z > Z_{1-\alpha}$; $\quad\text{P-value} = P(Z > z)$
* **Left-tailed ($H_a: p_1 - p_2 < 0$):** Reject $H_0$ if $Z < -Z_{1-\alpha}$; $\quad\text{P-value} = P(Z < z)$

**Key Point:** Smaller p-value = stronger evidence against $H_0$ (reject $H_0$ whenever $\text{p-value} < \alpha$).


Here is the explanation for **Slides 82 to 87**, which walk through a full **two-tailed, two-proportion $Z$-test** example (Notice: this is the exact school pass-rate scenario previewed on Slide 80!):

---

### **Slide 82: Example — School Pass Rates (Setup)**
* **Problem:** Test at $\alpha = 0.05$ whether there is a significant difference in pass rates between two schools:
  * **School A:** $n_1 = 150$, $x_1 = 90$ passes $\implies \hat{p}_1 = \dfrac{90}{150} = \mathbf{0.60}$
  * **School B:** $n_2 = 200$, $x_2 = 120$ passes $\implies \hat{p}_2 = \dfrac{120}{200} = \mathbf{0.60}$

---

### **Slide 83: Solution — Steps 1 & 2**

#### **Step 1: State Hypotheses**
$$H_0 : p_1 - p_2 = 0 \quad (\text{No difference})$$
$$H_a : p_1 - p_2 \neq 0 \quad (\text{There is a difference})$$
* **Two-tailed test** because we are checking for *any* difference in either direction.

#### **Step 2: Calculate Pooled Proportion & Test Statistic**
1. **Pooled proportion ($\hat{p}$):**
   $$\hat{p} = \frac{x_1 + x_2}{n_1 + n_2} = \frac{90 + 120}{150 + 200} = \frac{210}{350} = \mathbf{0.6}$$
2. **$Z$-statistic:**
   $$Z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1 - \hat{p})\left(\dfrac{1}{n_1} + \dfrac{1}{n_2}\right)}} = \frac{0.6 - 0.6}{\sqrt{0.6 \cdot 0.4 \cdot \left(\dfrac{1}{150} + \dfrac{1}{200}\right)}} = \mathbf{0}$$
   *(Since both schools had the exact same $60\%$ pass rate, the numerator is $0$, making $Z = 0$!)*

---

### **Slides 84, 85 & 86: Steps 3, 4 & Visual**

#### **Step 3: Find Critical Value (Slide 84)**
* For $\alpha = 0.05$ (two-tailed): $Z_{0.975} = \mathbf{1.96}$.
* **Rejection region:** $Z < -1.96$ or $Z > 1.96$.

#### **Step 4: Make Decision (Slides 85 & 86)**
* **Using Critical Value:** $Z = 0$ is dead center—nowhere near the red rejection tails ($\pm 1.96$) $\implies$ **Fail to reject $H_0$**.
* **Using P-value:**
  $$\text{P-value} = 2 \cdot P(Z > 0) = 2 \cdot (0.5) = \mathbf{1.0000}$$
  Since $1.0000 > \alpha = 0.05$ $\implies$ **Fail to reject $H_0$**.
* **Conclusion:** There is insufficient evidence to suggest any difference in pass rates between the two schools.

*(Why is the p-value $1.0000$? As Slide 86 shows, $z = 0$ sits right in the middle of the bell curve, so "at least as extreme as $0$ in both directions" covers $50\% + 50\% = 100\%$ of the curve!)*

---

### **Slide 87: R Code**
```r
n1 <- 150; x1 <- 90; p1_hat <- x1 / n1
n2 <- 200; x2 <- 120; p2_hat <- x2 / n2
alpha <- 0.05

# 1. Pooled proportion
p_hat <- (x1 + x2) / (n1 + n2)

# 2. Z-statistic
z_stat <- (p1_hat - p2_hat) /
          sqrt(p_hat * (1 - p_hat) * (1/n1 + 1/n2))     # 0

# 3. Critical value and two-tailed p-value
z_crit <- qnorm(1 - alpha / 2)                          # 1.96
p_value <- 2 * pnorm(abs(z_stat), lower.tail = FALSE)   # 1.0000

cat("Z-statistic:", sprintf("%.2f", z_stat), "\n")
cat("P-value:", sprintf("%.4f", p_value), "\n")
cat("Reject H0:", abs(z_stat) > z_crit)
```
* **Output:**
  * `Z-statistic: 0.00`
  * `P-value: 1.0000`
  * `Reject H0: FALSE`


Here is the complete summary of **Hypothesis Testing (Slides 1–93)**—covering **Introduction**, **One Mean**, **One Proportion**, and **Difference Between Two Proportions**—along with **all rules**, **all formulas**, and **all R code**.

---

## 1. Core Concepts & Steps (Slides 3–12)

### **The Hypotheses**
* **Null Hypothesis ($H_0$):** The starting claim or status quo. Always uses the boundary **$=$** in formulas (even if logically $\le$ or $\ge$).
* **Alternative Hypothesis ($H_a$):** What you are trying to find evidence for. **Never** contains "$=$", and sets the direction of the test:
  * **Two-tailed ($\neq$):** *"differs from"*, *"is not"*, *"false"*, *"needs adjustment"*
  * **Right-tailed ($>$):** *"greater than"*, *"more than"*, *"exceeds"*, *"increases"*
  * **Left-tailed ($<$):** *"less than"*, *"lower"*, *"shorter"*, *"decreases"*

### **The 6 Steps (Slide 8)**
1. State $H_0$ and $H_a$ *(from the question wording, before looking at data)*.
2. Choose significance level $\alpha$ *(usually $0.05$ or $0.01$)*.
3. Select the test statistic ($Z$ or $t$).
4. Find the critical value(s) / rejection region.
5. Calculate the test statistic (and p-value).
6. Decide (**Reject $H_0$** or **Fail to reject $H_0$**) and write the conclusion.

### **Universal Decision Rules**
* **P-value rule:** Reject $H_0$ if **`p_value < alpha`**. *(Smaller p-value = stronger evidence against $H_0$.)*
* **Critical value rule:** Reject $H_0$ if your test statistic lands past the cutoff (inside the rejection region).

---

## 2. Quick Decision Guide: Which Test Statistic Formula?

| What are you testing? | Condition | Test Type | Formula |
| :--- | :--- | :--- | :--- |
| **1 Mean ($\mu$)** | **Known** $\sigma$ (Normal pop. or large $n$) | **$Z$-test** | $Z = \dfrac{\bar{X} - \mu_0}{\sigma / \sqrt{n}}$ |
| **1 Mean ($\mu$)** | **Unknown** $\sigma$ (only $s$), **$n \ge 30$** | **$Z$-test** | $Z = \dfrac{\bar{X} - \mu_0}{s / \sqrt{n}}$ |
| **1 Mean ($\mu$)** | **Unknown** $\sigma$ (only $s$), **$n < 30$** (Normal pop.) | **$t$-test** ($df=n-1$) | $t = \dfrac{\bar{X} - \mu_0}{s / \sqrt{n}}$ |
| **1 Proportion ($p$)** | $np_0 \ge 10$ and $n(1-p_0) \ge 10$ | **$Z$-test** | $Z = \dfrac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}}$ |
| **2 Proportions ($p_1 - p_2$)** | Independent samples; pooled expected counts $\ge 10$ | **Pooled $Z$-test** | $Z = \dfrac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})\left(\dfrac{1}{n_1}+\dfrac{1}{n_2}\right)}}$ |

---

## 3. Formulas & R Code by Section

### **A. One Population Mean ($\mu$) — Slides 13–56**

* **Case 1 (Known $\sigma$) & Case 2 (Unknown $\sigma$, $n \ge 30$):**
  ```r
  # Use sigma if known, or s if unknown & n >= 30
  z_stat <- (xbar - mu0) / (sigma_or_s / sqrt(n))
  ```
* **Case 3 (Unknown $\sigma$, $n < 30$, Normal pop.):**
  ```r
  df <- n - 1
  t_stat <- (xbar - mu0) / (s / sqrt(n))
  ```

---

### **B. One Population Proportion ($p$) — Slides 57–76**
* **Check:** $n p_0 \ge 10$ and $n(1 - p_0) \ge 10$.
* **Sample proportion:** $\hat{p} = \dfrac{x}{n}$.
* **R Code:**
  ```r
  phat <- x / n
  z_stat <- (phat - p0) / sqrt((p0 * (1 - p0)) / n)   # Uses p0 in denominator!
  ```

---

### **C. Difference Between Two Proportions ($p_1 - p_2$) — Slides 77–93**
* **Hypotheses:** $H_0: p_1 - p_2 = 0$ vs. $H_a: p_1 - p_2 \neq 0$ (or $> 0$, or $< 0$).
* **Pooled proportion:** $\hat{p} = \dfrac{x_1 + x_2}{n_1 + n_2}$ *(add the counts, don't average $\hat{p}_1$ and $\hat{p}_2$!)*.
* **R Code:**
  ```r
  p1_hat <- x1 / n1
  p2_hat <- x2 / n2
  p_hat <- (x1 + x2) / (n1 + n2)                      # Pooled proportion

  z_stat <- (p1_hat - p2_hat) /
            sqrt(p_hat * (1 - p_hat) * (1/n1 + 1/n2))
  ```

---

## 4. Critical Values & P-Values in R (By Tail Type)

Once you have `z_stat` (or `t_stat` with `df <- n - 1`), choose the row matching your $H_a$:

### **For Any $Z$-Test** (1 Mean Cases 1–2, 1 Proportion, 2 Proportions)
| Tail ($H_a$) | Critical Value & Reject Check | P-Value Formula in R |
| :--- | :--- | :--- |
| **Two-tailed ($\neq$)** | `z_crit <- qnorm(1 - alpha/2)`<br>Reject if: `abs(z_stat) > z_crit` | `2 * pnorm(abs(z_stat), lower.tail = FALSE)` |
| **Right-tailed ($>$)** | `z_crit <- qnorm(1 - alpha)`<br>Reject if: `z_stat > z_crit` | `pnorm(z_stat, lower.tail = FALSE)` |
| **Left-tailed ($<$)** | `z_crit <- qnorm(alpha)` *(or `-qnorm(1 - alpha)`)*<br>Reject if: `z_stat < z_crit` | `pnorm(z_stat)` |

### **For $t$-Test** (1 Mean Case 3, with `df <- n - 1`)
| Tail ($H_a$) | Critical Value & Reject Check | P-Value Formula in R |
| :--- | :--- | :--- |
| **Two-tailed ($\neq$)** | `t_crit <- qt(1 - alpha/2, df)`<br>Reject if: `abs(t_stat) > t_crit` | `2 * pt(abs(t_stat), df, lower.tail = FALSE)` |
| **Right-tailed ($>$)** | `t_crit <- qt(1 - alpha, df)`<br>Reject if: `t_stat > t_crit` | `pt(t_stat, df, lower.tail = FALSE)` |
| **Left-tailed ($<$)** | `t_crit <- qt(alpha, df)` *(or `-qt(1 - alpha, df)`)*<br>Reject if: `t_stat < t_crit` | `pt(t_stat, df)` |

---

## 5. Top Exam & R Traps to Avoid (Slides 1–93)
1. **1-Proportion Denominator ($p_0$ vs. $\hat{p}$):** Hypothesis Testing uses **$p_0(1-p_0)$** under the square root (unlike Confidence Intervals, which use $\hat{p}(1-\hat{p})$).
2. **2-Proportion Pooling:** Hypothesis Testing ($H_0: p_1 = p_2$) **pools** both samples into $\hat{p} = \frac{x_1+x_2}{n_1+n_2}$ (unlike Confidence Intervals, which do *not* pool).
3. **One-tailed vs. Two-tailed $\alpha$:**
   * Divide $\alpha$ by $2$ (`1 - alpha/2`) and double the tail (`2 *`) **ONLY** for **two-tailed ($\neq$)** tests.
   * For **one-tailed ($<$ or $>$)** tests, use `alpha` / `1 - alpha` and **do NOT multiply the p-value by $2$**.
4. **Negative left-tail cutoffs:** Remember $-2.10 > -2.326$ (so $-2.10$ is to the *right* of $-2.326$ and does **not** enter the left rejection region).
5. **Variance vs. Standard Deviation:** If $\sigma^2$ is given, take $\sqrt{\sigma^2}$ to get $\sigma$ before plugging into $\sigma / \sqrt{n}$.


**Yes, you can!** For `pnorm()`, `pt()`, and `pchisq()`, using **`1 - ...`** gives the **exact same answer** as `lower.tail = FALSE`.

Here is how to rewrite them:

### **1. Right-Tailed Tests**
* **$Z$-test:**
  ```r
  pnorm(z_stat, lower.tail = FALSE)
  # Same as:
  1 - pnorm(z_stat)
  ```
* **$t$-test:**
  ```r
  pt(t_stat, df, lower.tail = FALSE)
  # Same as:
  1 - pt(t_stat, df)
  ```

---

### **2. Two-Tailed Tests (⚠️ Watch the Parentheses!)**
When multiplying by `2`, you **must put parentheses** around `1 - ...`:

* **$Z$-test:**
  ```r
  2 * pnorm(abs(z_stat), lower.tail = FALSE)
  # Same as:
  2 * (1 - pnorm(abs(z_stat)))
  ```
* **$t$-test:**
  ```r
  2 * pt(abs(t_stat), df, lower.tail = FALSE)
  # Same as:
  2 * (1 - pt(abs(t_stat), df))
  ```

> ⚠️ **Common R Mistake:**
> * **Wrong:** `2 * 1 - pnorm(abs(z_stat))` $\rightarrow$ R calculates `2 - pnorm(...)` (which gives a number $> 1$, impossible for a p-value!).
> * **Right:** `2 * (1 - pnorm(abs(z_stat)))`

---

### **Why do the slides use `lower.tail = FALSE`?**
For normal test statistics (like $Z = 2$ or $3$), both give the **exact same result**. The only time `lower.tail = FALSE` is technically better is for *extreme* values (like $Z = 10$), where `1 - pnorm(10)` rounds to `0` in R, whereas `pnorm(10, lower.tail = FALSE)` keeps the exact tiny scientific-notation value (`7.62e-24`). For normal course problems, **`1 - pnorm(...)` works great**.



# MID 2:
Here is your **Master Exam Study Guide** covering everything from the beginning up to **Hypothesis Testing for Two Proportions**—with **keywords**, **when to use each rule**, **every formula**, **R code**, and **must-memorize exam facts**.

---

## 1. How to Spot Which Chapter a Question Is From (Keywords)

| If the question asks... | Keywords to look for | Go to... |
| :--- | :--- | :--- |
| **"Find the probability / cutoff"** | *"What is the probability..."*, *"What proportion..."*, *"getting at least/at most..."*, *"find warranty hours for 5% failure"* | **Section 2: Special Distributions** |
| **"Estimate a range / interval"** | *"Construct a 95% confidence interval..."*, *"99% CI for the mean / difference / proportion / variance"* | **Section 3: Confidence Intervals** |
| **"Test a claim / verify"** | *"Test the claim..."*, *"Test at $\alpha = 0.05$ (5% significance level)..."*, *"Is there sufficient evidence..."*, *"Verify whether..."* | **Section 4: Hypothesis Testing** |

---

## 2. Special Distributions (Probabilities & Cutoffs)

### **A. Binomial Distribution — $X \sim B(n, p)$**
* **When to use:** Fixed **$n$** independent trials, only **2 outcomes** (success/failure), same **$p$** each trial.
* **Keywords:** *"out of 10 flips"*, *"7 of 10 patients recover"*, *"exactly / at most / at least / between"* (whole numbers).
* **Formulas:**
  $$P(X = k) = \binom{n}{k}p^k(1-p)^{n-k} \qquad \mathbb{E}(X) = np \qquad \sigma^2 = np(1-p) \qquad \sigma = \sqrt{np(1-p)}$$
* **R Code (⚠️ Remember the `- 1` rule for discrete whole numbers!):**
  * **Exactly $k$** ($=$): `dbinom(k, n, p)`
  * **At most $k$** ($\le$): `pbinom(k, n, p)`
  * **At least $k$** ($\ge$): `1 - pbinom(k - 1, n, p)`
  * **Between $a$ and $b$** ($a \le X \le b$): `pbinom(b, n, p) - pbinom(a - 1, n, p)`

### **B. Normal Distribution — $X \sim N(\mu, \sigma)$ & $Z \sim N(0,1)$**
* **When to use:** **One single** continuous measurement (time, height, radiation).
* **Keywords:** *"normally distributed"*, *"randomly selected product"*, *"less than"*, *"more than"*, *"between"*, *"only 5% fail before..."*
* **Formulas:** $z = \dfrac{x - \mu}{\sigma}$ $\qquad$ Reverse: $x = \mu + z\cdot\sigma$
* **R Code (⚠️ NO `- 1` rule because continuous!):**
  * **Less than $x$** ($<$): `pnorm(x, mean = mu, sd = sigma)` *(or `pnorm(z)`)*
  * **More than $x$** ($>$): `1 - pnorm(x, mean = mu, sd = sigma)` *(or `1 - pnorm(z)`)*
  * **Between $a$ and $b$:** `pnorm(b, mean = mu, sd = sigma) - pnorm(a, mean = mu, sd = sigma)`
  * **Find cutoff $x$ from left-tail prob $p$:** `qnorm(p, mean = mu, sd = sigma)`

### **C. Sampling Distribution of Sample Mean ($\bar{X}$) & Proportion ($\hat{p}$)**
* **Keywords for $\bar{X}$:** *"sample mean"*, *"average of 36 drinks / 49 bulbs"*
  * **$\sigma$ known (or unknown & $n > 30$):** $Z = \dfrac{\bar{X} - \mu}{\sigma/\sqrt{n}}$ *(replace $\sigma$ with $s$ if $\sigma$ unknown)* $\rightarrow$ `pnorm(xbar, mean = mu, sd = sigma / sqrt(n))`
  * **$\sigma$ unknown & $n < 30$ (Normal):** $T = \dfrac{\bar{X} - \mu}{s/\sqrt{n}}$, $df = n - 1$ $\rightarrow$ `pt(t_stat, df = n - 1)` *(or `1 - pt(...)`)*
* **Keywords for $\hat{p}$:** *"at least 65% of a sample of 100 people"* (Check $np \ge 10$ and $n(1-p) \ge 10$)
  * **Formula:** $\hat{p} = \dfrac{x}{n}$, $\;z = \dfrac{\hat{p} - p}{\sqrt{p(1-p)/n}}$ $\rightarrow$ `pnorm(p_hat, mean = p, sd = sqrt(p * (1 - p) / n))`

---

## 3. Confidence Intervals (Chapter 5)

* **General Idea:** $\text{Point Estimate} \pm (\text{Critical Value}) \times (\text{Standard Error})$
* **Always use `1 - alpha/2`** (where $\alpha = 1 - \text{Confidence Level}$).
* **What changes width:** **Higher confidence** $\Rightarrow$ **Wider** | **Larger $n$** $\Rightarrow$ **Narrower**.

| Parameter | When to Use | Formula | R Critical Value |
| :--- | :--- | :--- | :--- |
| **1 Mean ($\mu$)** | **Known $\sigma$** | $\bar{X} \pm Z_{1-\alpha/2}\dfrac{\sigma}{\sqrt{n}}$ | `qnorm(1 - alpha/2)` |
| **1 Mean ($\mu$)** | **Unknown $\sigma$, $n \ge 30$** | $\bar{X} \pm Z_{1-\alpha/2}\dfrac{s}{\sqrt{n}}$ | `qnorm(1 - alpha/2)` |
| **1 Mean ($\mu$)** | **Unknown $\sigma$, $n < 30$** (Normal) | $\bar{X} \pm t_{1-\alpha/2,\,n-1}\dfrac{s}{\sqrt{n}}$ | `qt(1 - alpha/2, df = n - 1)` |
| **2 Means ($\mu_1-\mu_2$)** | **Known $\sigma_1^2, \sigma_2^2$** | $(\bar{X}_1-\bar{X}_2) \pm Z_{1-\alpha/2}\sqrt{\dfrac{\sigma_1^2}{n_1}+\dfrac{\sigma_2^2}{n_2}}$ | `qnorm(1 - alpha/2)` |
| **2 Means ($\mu_1-\mu_2$)** | **Unknown $\sigma$, $n_1\ge 30$ AND $n_2\ge 30$** | $(\bar{X}_1-\bar{X}_2) \pm Z_{1-\alpha/2}\sqrt{\dfrac{s_1^2}{n_1}+\dfrac{s_2^2}{n_2}}$ | `qnorm(1 - alpha/2)` |
| **2 Means ($\mu_1-\mu_2$)** | **Unknown EQUAL $\sigma$**, $n_1<30$ OR $n_2<30$ | $(\bar{X}_1-\bar{X}_2) \pm t_{1-\alpha/2,\,n_1+n_2-2}\cdot s_p\sqrt{\dfrac{1}{n_1}+\dfrac{1}{n_2}}$<br>where $s_p^2 = \dfrac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$ | `qt(1 - alpha/2, df = n1 + n2 - 2)` |
| **1 Prop ($p$)** | $x \ge 10$ & $n - x \ge 10$ | $\hat{p} \pm Z_{1-\alpha/2}\sqrt{\dfrac{\hat{p}(1-\hat{p})}{n}}$ | `qnorm(1 - alpha/2)` |
| **2 Props ($p_1-p_2$)** | Both groups $\ge 10$ succ. & fail. (**No pooling!**) | $(\hat{p}_1-\hat{p}_2) \pm Z_{1-\alpha/2}\sqrt{\dfrac{\hat{p}_1(1-\hat{p}_1)}{n_1}+\dfrac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$ | `qnorm(1 - alpha/2)` |
| **Variance ($\sigma^2$)** | **Normal pop. strictly required** | $\dfrac{(n-1)s^2}{\chi^2_{1-\alpha/2,\,n-1}} < \sigma^2 < \dfrac{(n-1)s^2}{\chi^2_{\alpha/2,\,n-1}}$<br>*(Take $\sqrt{\cdot}$ of both bounds for $\sigma$)* | `qchisq(1 - alpha/2, df = n - 1)` *(lower)*<br>`qchisq(alpha/2, df = n - 1)` *(upper)* |

* **Raw data vector in R:** `mean(data)`, `sd(data)`, `length(data)` (for $n$).
* **Interpreting Difference CIs:** All $>0$ $\Rightarrow$ Group 1 bigger | All $<0$ $\Rightarrow$ Group 1 smaller | Contains $0$ $\Rightarrow$ No significant difference (doesn't prove equal).

---

## 4. Hypothesis Testing (Chapter 6, up to Two Proportions)

### **A. Keywords for Choosing $H_a$ (Tail Direction)**
*Always put "$=$" in $H_0$. $H_a$ NEVER has "$=$":*
* **Two-tailed ($\neq$):** *"differs from"*, *"not equal"*, *"false"*, *"changed"*, *"needs adjustment"*, *"whether the claim holds"*
* **Right-tailed ($>$):** *"greater than"*, *"more than"*, *"exceeds"*, *"increases"*, *"higher"*, *"above"* (or testing if an *"at most"* claim is broken)
* **Left-tailed ($<$):** *"less than"*, *"lower"*, *"shorter"*, *"decreases"*, *"below"*, *"smaller"* (or testing if an *"at least"* claim is broken)

### **B. Test Statistic Formulas & R Code**
1. **1 Mean — Known $\sigma$ (or Unknown $\sigma$ & $n \ge 30$):**
   $$Z = \frac{\bar{X} - \mu_0}{\sigma/\sqrt{n}} \quad\text{(use } s \text{ if } \sigma \text{ unknown)}$$
   `z_stat <- (xbar - mu0) / (sd_val / sqrt(n))`
2. **1 Mean — Unknown $\sigma$ & $n < 30$ (Normal):**
   $$t = \frac{\bar{X} - \mu_0}{s/\sqrt{n}} \quad (df = n - 1)$$
   `df <- n - 1; t_stat <- (xbar - mu0) / (s / sqrt(n))`
3. **1 Proportion ($np_0 \ge 10$ and $n(1-p_0) \ge 10$):**
   $$Z = \frac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1 - p_0)}{n}}} \qquad \text{(⚠️ Uses } p_0 \text{ in denominator!)}$$
   `phat <- x / n; z_stat <- (phat - p0) / sqrt((p0 * (1 - p0)) / n)`
4. **2 Proportions ($H_0: p_1 - p_2 = 0$):**
   $$\hat{p} = \frac{x_1 + x_2}{n_1 + n_2} \qquad Z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1 - \hat{p})\left(\dfrac{1}{n_1} + \dfrac{1}{n_2}\right)}} \qquad \text{(⚠️ Uses pooled } \hat{p}\text{!)}$$
   ```r
   p1_hat <- x1 / n1; p2_hat <- x2 / n2
   p_hat <- (x1 + x2) / (n1 + n2)
   z_stat <- (p1_hat - p2_hat) / sqrt(p_hat * (1 - p_hat) * (1/n1 + 1/n2))
   ```

### **C. Critical Values, P-values & Decisions in R**
* **Decision Rule:** Reject $H_0$ if **`p_value < alpha`** (or if test statistic lands in the rejection region).

| Tail ($H_a$) | $Z$-Test Critical & P-Value (R) | $t$-Test Critical & P-Value (R, `df <- n - 1`) |
| :--- | :--- | :--- |
| **Two-tailed ($\neq$)** | `z_crit <- qnorm(1 - alpha/2)`<br>`abs(z_stat) > z_crit`<br>`2 * (1 - pnorm(abs(z_stat)))` | `t_crit <- qt(1 - alpha/2, df)`<br>`abs(t_stat) > t_crit`<br>`2 * (1 - pt(abs(t_stat), df))` |
| **Right-tailed ($>$)** | `z_crit <- qnorm(1 - alpha)`<br>`z_stat > z_crit`<br>`1 - pnorm(z_stat)` | `t_crit <- qt(1 - alpha, df)`<br>`t_stat > t_crit`<br>`1 - pt(t_stat, df)` |
| **Left-tailed ($<$)** | `z_crit <- qnorm(alpha)`<br>`z_stat < z_crit`<br>`pnorm(z_stat)` | `t_crit <- qt(alpha, df)`<br>`t_stat < t_crit`<br>`pt(t_stat, df)` |

*(Note: `1 - pnorm(...)` and `pnorm(..., lower.tail = FALSE)` give the exact same answer—just remember parentheses around `(1 - ...)` when multiplying by `2`!)*

---

## 5. MUST-MEMORIZE Before the Exam (Cheat Sheet & Traps)

### **Numbers Worth Memorizing by Heart**
* **95% CI / 5% Two-tailed test:** $Z = \mathbf{1.96}$
* **99% CI / 1% Two-tailed test:** $Z = \mathbf{2.576}$
* **90% CI / 5% One-tailed test:** $Z = \mathbf{1.645}$ (left-tailed: $-1.645$)
* **1% One-tailed test:** $Z = \mathbf{2.326}$ (left-tailed: $-2.326$)

### **Top 8 Exam Traps**
1. **The `- 1` rule:** Use `k - 1` or `a - 1` **ONLY** in Binomial (`pbinom`), **NEVER** in Normal (`pnorm`).
2. **Variance ($\sigma^2, s^2$) vs. SD ($\sigma, s$):** Always check if the problem gives variance or standard deviation! Don't forget to take $\sqrt{\cdot}$ or square when needed.
3. **Single item ($X$) vs. Sample Mean ($\bar{X}$):** If it asks about the *average* of $n$ items, you **must** divide SD by $\sqrt{n}$.
4. **1-Proportion Test vs. CI:** CI uses **$\hat{p}(1-\hat{p})$**; Hypothesis Test uses **$p_0(1-p_0)$**.
5. **2-Proportion Test vs. CI:** CI does **NOT** pool; Hypothesis Test **DOES pool** ($\hat{p} = \frac{x_1+x_2}{n_1+n_2}$).
6. **$\alpha$ vs. $\alpha/2$:** Use `1 - alpha/2` for **CIs** and **two-tailed ($\neq$)** tests. Use `1 - alpha` or `alpha` (and **NO `2 *`**) for **one-tailed ($>, <$)** tests.
7. **Chi-Square ($\chi^2$) CI Flip:** Larger $\chi^2_{1-\alpha/2}$ goes under the **lower** bound; smaller $\chi^2_{\alpha/2}$ goes under the **upper** bound. Take $\sqrt{\cdot}$ at the end for $\sigma$.
8. **Writing the Conclusion:**
   * Reject $H_0$ $\rightarrow$ *"There **is sufficient evidence** that [state $H_a$]."*
   * Fail to reject $H_0$ $\rightarrow$ *"There is **insufficient evidence** that [state $H_a$]."* (Never say *"we proved $H_0$ is true"*!)

Good luck on your exam! You've got every formula, rule, and R command right here.


In Question 12, we are **not** doing normal rounding to the nearest whole number. Instead, we are checking **which whole numbers actually fall inside the interval**:

$$7.76 \le X \le 12.24$$

Since $X$ is a binomial random variable (a count), $X$ can only take whole-number values ($0, 1, 2, \dots, 20$). Look at the endpoints one by one:

1. **Why $7.76$ goes up to $8$:**
   The inequality says $X \ge 7.76$.
   * $X = 7$ is **outside** the interval because $7 < 7.76$.
   * $X = 8$ is **inside** the interval because $8 \ge 7.76$.
   
   So the smallest whole number inside the interval is **$8$**. (For a lower bound with `≤`, you always go **up** to the next whole number.)

2. **Why $12.24$ goes down to $12$ (and not $13$):**
   The inequality says $X \le 12.24$.
   * $X = 12$ is **inside** the interval because $12 \le 12.24$.
   * $X = 13$ is **outside** the interval because $13 > 12.24$.
   
   So the largest whole number inside the interval is **$12$**. (For an upper bound with `≤`, you always go **down** to the previous whole number.)

---

### Summary on a number line
```text
   7       [7.76 .................. 12.24]      13
 (out)       8     9    10    11    12         (out)
```
The only whole numbers inside $[7.76,\; 12.24]$ are **$8, 9, 10, 11, 12$**, which gives:

$$P(8 \le X \le 12) = P(X \le 12) - P(X \le 7)$$

*(Note: That's why we subtract `pbinom(7, ...)`—because $7$ is the largest whole number that is excluded below $8$.)*


Here is the step-by-step explanation for **Question 25** (page 13):

### 1. Write down what is given
* Weight of a bag $X \sim N(\mu, \sigma)$
* Standard deviation: $\sigma = 5\text{ g}$
* Mean $\mu$: **unknown** (this is what we want to find)
* Condition: *"only $2\%$ of the bags weigh less than $500\text{ g}$"* means:
  $$P(X < 500) = 0.02$$

**Quick intuition check:** Since only $2\%$ of bags are lighter than $500\text{ g}$, $500\text{ g}$ is in the far **left tail** (below the average). So the mean $\mu$ must be **bigger than $500$**. *(This immediately eliminates D: $489.73$.)*

---

### 2. Find the $z$-score for the bottom $2\%$
We want the $z$-value that has an area of $0.02$ to its **left**:
$$P(Z < z) = 0.02$$

In R:
```r
qnorm(0.02)
# [1] -2.053749
```
So $z \approx -2.0537$.  
*(It is negative because $500$ is below the mean $\mu$.)*

---

### 3. Solve for $\mu$ using the $z$-score formula
Start with the standard $z$-score formula:
$$z = \frac{x - \mu}{\sigma}$$

Plug in $x = 500$, $\sigma = 5$, and $z = -2.053749$:
$$-2.053749 = \frac{500 - \mu}{5}$$

Multiply both sides by $5$:
$$-10.2687 = 500 - \mu$$

Rearrange to solve for $\mu$:
$$\mu = 500 + 10.2687 = 510.2687 \approx \mathbf{510.27}$$

So the correct answer is **B ($510.27$)**.

---

### Watch out for the common traps in the choices
* **Trap D ($489.73$):** Happens if you use $x + z\sigma$ instead of $x - z\sigma$. Always remember: $x = \mu + z\sigma \implies \mu = x - z\sigma$. Since $z$ is negative, subtracting a negative adds to $500$.
* **Trap A ($509.80$):** Happens if you use $z = -1.96$ (which is for $2.5\%$ in the left tail, not $2\%$).



Here is the step-by-step explanation for **Question 35** (page 17):

### 1. Understand the notation $t_{0.975,\, 15}$
As defined on page 2, $t_{q,\,\text{df}}$ stands for the value on the $t$-distribution that has:
* **Area to the left:** $q = 0.975$ (so $P(T < t) = 0.975$, leaving $0.025$ in the right tail)
* **Degrees of freedom:** $\text{df} = 15$

---

### 2. Find the value using R
Because you are **given the area (probability)** and need to **find the $t$-value**, use the `qt()` function:
* First argument: area to the **left** (`0.975`)
* Second argument: degrees of freedom (`df = 15`)

```r
qt(0.975, df = 15)
# [1] 2.13145
```

Rounding to three decimal places gives **$2.131$**, so the correct answer is **B**.

---

### Why the other choices are wrong (common exam traps)
* **A ($1.753$):** Uses left area $0.95$ ($t_{0.95,\, 15}$) instead of $0.975$.
* **C ($1.96$):** Uses the standard normal $Z_{0.975}$ (`qnorm(0.975)`) instead of the $t$-distribution. Remember that $t$ critical values are always slightly larger than $Z$ values because the $t$-distribution has heavier tails.
* **D ($2.120$):** Uses $\text{df} = 16$ ($t_{0.975,\, 16}$) instead of $\text{df} = 15$. *(Note: Here the problem directly gives $\text{df} = 15$, so you do **not** subtract $1$.)*


Careful—`1 - pt(0.975, df = 15)` is **incorrect** for Question 35 because of two common mix-ups: **`pt` vs. `qt`**, and **`1 - ...`**.

### 1. `pt` vs. `qt` (What goes in vs. what comes out)
As shown in the table on **page 2** of your packet:

* **`pt(t, df)`** takes a **$t$-value** and returns a **probability (area to the left)** $= P(T < t)$.
  * **`1 - pt(t, df)`** gives the **area to the right** $= P(T > t)$ (used when finding a **p-value**, like in Chapter 6 Questions 86 & 88).
* **`qt(q, df)`** takes an **area to the left ($q$)** and returns the **$t$-value** $= t_{q,\,\text{df}}$.

---

### 2. What `1 - pt(0.975, df = 15)` actually computes
Writing `1 - pt(0.975, df = 15)` tells R:
> *"Take the $t$-score $t = 0.975$ (with $\text{df} = 15$) and find the probability $P(T > 0.975)$."*

That gives a **probability** (an area between $0$ and $1$), **not** the $t$-value $t_{0.975,\,15}$.

---

### 3. Why Question 35 uses `qt(0.975, df = 15)` (with NO `1 -`)
* Question 35 says: *"Find $t_{0.975,\,15}$, the value ... that has **area $0.975$ to its left**."*
* Since you **know the area to the left** ($0.975$) and **want the $t$-value**, you use `qt()` directly with the left area:
  ```r
  qt(0.975, df = 15)
  # [1] 2.13145
  ```

### Quick rule of thumb
* Know the **$t$-value**, want a **probability/p-value** $\rightarrow$ use **`pt(...)`** (or **`1 - pt(...)`** for right-tail area).
* Know the **area to the left**, want the **$t$-value** $\rightarrow$ use **`qt(...)`**. *(If you are only given a right-tail area like $0.025$, subtract inside: `qt(1 - 0.025, df = 15)`.)*


Assuming you are asking for explanations of **Questions 41, 42, 54, 48, 56, and 68** from the practice PDF, here is each one step by step:

---

### Question 41 (page 20) — Center of a confidence interval
A confidence interval for $\mu$ has the form $(\bar{x} - E,\; \bar{x} + E)$, so the sample mean $\bar{x}$ is always the **exact midpoint** of the interval:
$$\bar{x} = \frac{\text{lower} + \text{upper}}{2} = \frac{52.3 + 67.7}{2} = \frac{120}{2} = \mathbf{60}$$
* **Correct answer: A**

---

### Question 42 (page 21) — Margin of error from an interval
The total width of $(\bar{x} - E,\; \bar{x} + E)$ is $2E$, so the margin of error $E$ is **half the width**:
$$E = \frac{\text{upper} - \text{lower}}{2} = \frac{67.7 - 52.3}{2} = \frac{15.4}{2} = \mathbf{7.7}$$
*(Quick check: $60 \pm 7.7 = (52.3,\; 67.7)$.)*
* **Correct answer: A**

---

### Question 54 (page 25) — Point estimate of $p_1 - p_2$
A **point estimate** is just the sample version of the population parameter. Here, find both sample proportions and subtract in the exact order asked ($p_1 - p_2$):
* Factory A: $\hat{p}_1 = \frac{30}{200} = 0.15$
* Factory B: $\hat{p}_2 = \frac{25}{250} = 0.10$
* Difference: $\hat{p}_1 - \hat{p}_2 = 0.15 - 0.10 = \mathbf{0.05}$

*(Watch out for **D ($-0.05$)**, which flips the subtraction order.)*
* **Correct answer: B**

---

### Question 48 (page 23) — Point estimate of $\mu_1 - \mu_2$
Just like Question 54, the point estimate of the difference between two population means $\mu_1 - \mu_2$ is the difference of the two sample means:
$$\bar{x}_1 - \bar{x}_2 = 85 - 80 = \mathbf{5}$$
* **Correct answer: A**

---

### Question 56 (page 26) — Chi-square critical values
For a $99\%$ confidence interval for variance $\sigma^2$ with $n = 16$:
1. **Find the areas:** Confidence $99\% \implies \alpha = 0.01$, so $\alpha/2 = 0.005$ and $1 - \alpha/2 = 0.995$.
2. **Degrees of freedom:** $\text{df} = n - 1 = 16 - 1 = 15$.
3. **Use R (`qchisq`):** Unlike $Z$ and $t$, the $\chi^2$ distribution is **not symmetric** and is always positive, so you must look up both critical values:
   ```r
   qchisq(c(0.995, 0.005), df = 15)
   # [1] 32.801321  4.600916
   ```
*(Tip: Choice B has a negative number $-2.576$, which is impossible for $\chi^2$.)*
* **Correct answer: C** ($32.801$ and $4.601$)

---

### Question 68 (page 32) — $t$ confidence interval from raw data
Data: $4, 6, 8, 10, 12$ ($n = 5$). Because $\sigma$ is unknown and $n$ is small (from a normal population), use the **$t$-interval**: $\bar{x} \pm t_{1-\alpha/2,\, n-1}\frac{s}{\sqrt{n}}$.

1. **Sample mean ($\bar{x}$):**
   $$\bar{x} = \frac{4 + 6 + 8 + 10 + 12}{5} = \frac{40}{5} = 8$$
2. **Sample standard deviation ($s$):**
   Subtract $\bar{x}=8$ from each value: $-4, -2, 0, 2, 4$. Square and sum them: $16 + 4 + 0 + 4 + 16 = 40$. Divide by $n - 1 = 4$:
   $$s^2 = \frac{40}{4} = 10 \implies s = \sqrt{10} \approx 3.162$$
3. **Critical value:** For $95\%$ confidence and $\text{df} = 5 - 1 = 4$:
   `qt(0.975, df = 4)` $= 2.776$.
4. **Interval:**
   $$8 \pm 2.776 \times \frac{3.162}{\sqrt{5}} = 8 \pm 3.926 \implies \mathbf{(4.07,\; 11.93)}$$

In R:
```r
x <- c(4, 6, 8, 10, 12)
n <- length(x)
mean(x) + c(-1, 1) * qt(0.975, df = n - 1) * sd(x) / sqrt(n)
# [1] 4.073514 11.926486
```
* **Correct answer: A**

*(If you meant `41 42 54 48 56 68` as a dataset for a calculation rather than question numbers, let me know what you want computed for it!)*



Here are the step-by-step explanations for **Questions 80, 81, 82, 84, 86, and 87** (Chapter 6):

---

### Quick guide for p-values (Questions 80–82)
The direction of $H_a$ tells you which tail area to find:
* **Right-tailed ($>$):** area to the right $\rightarrow$ `1 - pnorm(z)`
* **Left-tailed ($<$):** area to the left $\rightarrow$ `pnorm(z)`
* **Two-tailed ($\ne$):** **double** one tail $\rightarrow$ `2 * pnorm(-abs(z))`

---

### Question 80 (page 37) — Right-tailed $Z$ p-value
* $H_a : \mu > \mu_0$ (right-tailed) with $Z = 1.875$.
* We want the area to the **right** of $1.875$:
  $$\text{p-value} = P(Z > 1.875)$$
  ```r
  1 - pnorm(1.875)
  # [1] 0.03039636
  ```
* **Correct answer: D ($0.0304$)** *(Trap C, $0.9696$, is the area to the left `pnorm(1.875)`.)*

---

### Question 81 (page 37) — Two-tailed $Z$ p-value
* $H_a : \mu \ne \mu_0$ (two-tailed) with $Z = -2$.
* Take the tail beyond $-2$ (area to the left of $-2$) and **multiply by $2$**:
  $$\text{p-value} = 2\,P(Z < -2)$$
  ```r
  2 * pnorm(-2)
  # [1] 0.04550026
  ```
* **Correct answer: D ($0.0455$)** *(Trap A, $0.0228$, forgot to multiply by $2$.)*

---

### Question 82 (page 37) — Left-tailed $Z$ p-value
* $H_a : \mu < \mu_0$ (left-tailed) with $Z = -2.10$.
* We want the area to the **left** of $-2.10$:
  $$\text{p-value} = P(Z < -2.10)$$
  ```r
  pnorm(-2.10)
  # [1] 0.01786442
  ```
* **Correct answer: B ($0.0179$)** *(Trap C, $0.0357$, wrongly doubled it as if it were two-tailed.)*

---

### Question 84 (page 38) — Right-tailed $Z$ critical value
* Here you are **given the area** ($\alpha = 0.10$ in the right tail) and asked to **find the cutoff $c$**, so use **`qnorm()`** (not `pnorm`).
* Since `qnorm()` takes the area to the **left**, subtract the right-tail area from $1$:
  $$\text{area to the left} = 1 - 0.10 = 0.90 \implies c = Z_{0.90}$$
  ```r
  qnorm(0.90)
  # [1] 1.281552
  ```
* **Correct answer: A ($1.282$)** *(Trap C, $1.645$, uses $\alpha/2 = 0.05$ as if it were two-tailed.)*

---

### Question 86 (page 39) — Two-tailed $t$ p-value
* Two-tailed $t$ test with $\text{df} = 9$ and $t = 2.5$.
* Because $t = 2.5$ is positive, one tail is the area to its **right**, `1 - pt(2.5, df = 9)`, and because it is **two-tailed**, multiply by $2$:
  $$\text{p-value} = 2\,P(T_9 > 2.5)$$
  ```r
  2 * (1 - pt(2.5, df = 9))
  # [1] 0.03386183
  ```
* **Correct answer: C ($0.0339$)**  
  *(Traps: **B ($0.0169$)** forgot to multiply by $2$; **D ($0.0124$)** used `pnorm` instead of `pt`.)*

---

### Question 87 (page 39) — $Z$ statistic for one proportion
* Null value: $p_0 = 0.30$.
* Sample proportion: $\hat{p} = \dfrac{30}{120} = 0.25$.
* **Important rule:** In a hypothesis test, the denominator (standard error) uses **$p_0$**, **not** $\hat{p}$:
  $$Z = \frac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1 - p_0)}{n}}} = \frac{0.25 - 0.30}{\sqrt{\dfrac{0.30 \times 0.70}{120}}} = \frac{-0.05}{0.04183} = \mathbf{-1.20}$$
* **Correct answer: D ($-1.20$)**  
  *(Traps: **A ($-1.26$)** wrongly used $\hat{p} = 0.25$ inside the square root; **C ($1.20$)** has the wrong sign.)*
s