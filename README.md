# Operating-System-Lab---Scheduling-Programs-
fcfs - without arrival time: 
<img width="740" height="379" alt="image" src="https://github.com/user-attachments/assets/d45cab1a-b254-4feb-8256-4b40cf0e822b" />
sjf without at :
SJF (Shortest Job First) without Arrival Time works just like FCFS without Arrival Time, except you sort the processes by their Burst Time (BT) from smallest to largest before calculating anything.
Since all processes arrive at time 0, there is never any CPU idle time.

1. The Rule (How It Works)

1. Sort all processes in ascending order of Burst Time (BT) (shortest job goes first; if two have the same BT, keep their original order).
2. Calculate CT, TAT, and WT using the exact same formulas as FCFS without AT:
	• CT = Previous CT + BT
	• TAT = CT (since AT = 0)
	• WT = TAT - BT

2. Example Walkthrough (The Math)

Suppose we have 4 processes that all arrive at time 0:

Process	Burst Time (BT)
P1	6
P2	2
P3	8
P4	3

2. Example Walkthrough (The Math)Export to Sheets

Step 1: Sort by Burst Time (Smallest → Largest)

• P2 (2) → P4 (3) → P1 (6) → P3 (8)

Step 2: Gantt Chart & Calculations

\(\text{Gantt\ Chart:\ }\quad [P2:0\text{--}2]\rightarrow [P4:2\text{--}5]\rightarrow [P1:5\text{--}11]\rightarrow [P3:11\text{--}19]\)

Process (Sorted Order)	BT	CT	TAT (= CT)	WT (= TAT - BT)
P2	2	\(0 + 2 = \mathbf{2}\)	2	\(2 - 2 = \mathbf{0}\)
P4	3	\(2 + 3 = \mathbf{5}\)	5	\(5 - 3 = \mathbf{2}\)
P1	6	\(5 + 6 = \mathbf{11}\)	11	\(11 - 6 = \mathbf{5}\)
P3	8	\(11 + 8 = \mathbf{19}\)	19	\(19 - 8 = \mathbf{11}\)

Step 2: Gantt Chart & CalculationsExport to Sheets
• Average TAT: \(\frac{2 + 5 + 11 + 19}{4} = \frac{37}{4} = \mathbf{9.25}\)
• Average WT: \(\frac{0 + 2 + 5 + 11}{4} = \frac{18}{4} = \mathbf{4.50}\)

3. The Program (C Implementation)

Notice how this is almost identical to FCFS without AT—the only addition is Step 1 (sorting by bt):
c
#include <stdio.h>

int main() {
    int n = 4;
    int pid[] = {1, 2, 3, 4};
    int bt[]  = {6, 2, 8, 3};
    int ct[4], tat[4], wt[4];

    // Step 1: Sort processes by Burst Time (Bubble Sort)
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (bt[j] > bt[j + 1]) {
                int temp = bt[j]; bt[j] = bt[j + 1]; bt[j + 1] = temp;
                temp = pid[j]; pid[j] = pid[j + 1]; pid[j + 1] = temp;
            }
        }
    }

    // Step 2: Calculate CT, TAT, and WT
    int current_time = 0;
    float total_tat = 0, total_wt = 0;

    for (int i = 0; i < n; i++) {
        ct[i] = current_time + bt[i];
        current_time = ct[i];

        tat[i] = ct[i];          // Since AT = 0
        wt[i] = tat[i] - bt[i];

        total_tat += tat[i];
        total_wt += wt[i];
    }

    // Step 3: Print Results
    printf("PID\tBT\tCT\tTAT\tWT\n");
    for (int i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\n", pid[i], bt[i], ct[i], tat[i], wt[i]);
    }

    printf("\nAverage TAT: %.2f\n", total_tat / n);
    printf("Average WT: %.2f\n", total_wt / n);

    return 0;
}
fcfs with at :

• See this SJF code in Python, Java, or C++

