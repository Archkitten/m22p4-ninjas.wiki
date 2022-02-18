# Arch AP MCQ Practice Exam Test Corrections

## Question 20

### A local router is configured to limit the bandwidth of guest users connecting to the Internet. Which of the following best explains the result of this configuration as compared to a configuration in which the router does not limit the bandwidth?

I chose: (A) The amount of time it takes guest users to send and receive large files is likely to decrease. \
Correct Answer: (D) Guest users will be restricted in the maximum amount of data that they can send and receive per second.

Limiting bandwidth indeed restricts the travel speed of data across the Internet. I don't know why I selected (A), must have read it wrong. Perhaps I read too fast and saw 'The amount of...large files is likely to decrease'.

## Question 30

### Which of the following best explains how data is transmitted on the Internet?

I chose: (A) Data is broken into packets, which are all sent to the recipient in a specified order along the same path. \
Correct Answer: (B) Data is broken into packets, which can be sent along different paths.

I actually didn't know about this, I thought the data would stick together in something like TCP. I guess UDP might send packets wherever.

## Question 56

Each student at a school has a unique student ID number. A teacher has the following spreadsheets available.
* Spreadsheet I contains information on all students at the school. For each entry in this spreadsheet, the student name, the student ID, and the student’s grade point average are included.
* Spreadsheet II contains information on only students who play at least one sport. For each entry in this spreadsheet, the student ID and the names of the sports the student plays are included.
* Spreadsheet III contains information on only students whose grade point average is greater than 3.5. For each entry in this spreadsheet, the student name and the student ID are included.
* Spreadsheet IV contains information on only students who play more than one sport. For each entry in this spreadsheet, the student name and the student ID are included.
### The teacher wants to determine whether students who play a sport are more or less likely to have higher grade point averages than students who do not play any sports. Which of the following pairs of spreadsheets can be combined and analyzed to determine the desired information?

I chose: (C) Spreadsheets II and III \
Correct Answer: (A) Spreadsheets I and II

I did not realize Spreadsheet I also contained the grade point average. In this case, my answer is worse because using Spreadsheet III will only give students with GPA higher than 3.5, while using Spreadsheet I will give all students and their GPA. This will allow a better analysis of whether students who play a sport are more or less likely to have a higher GPA than students who do not play any sports.

## Question 57

A certain computer has two identical processors that are able to run in parallel. The following table indicates the amount of time it takes to execute each of four processes on a single processor. Assume that none of the processes is dependent on any of the other processes.
<table>
  <tr>
    <th>Process</th>
    <th>Execution Time on Either Processor</th>
  </tr>
  <tr>
    <td>P</td>
    <td>30 seconds</td>
  </tr>
  <tr>
    <td>Q</td>
    <td>10 seconds</td>
  </tr>
  <tr>
    <td>R</td>
    <td>20 seconds</td>
  </tr>
  <tr>
    <td>S</td>
    <td>15 seconds</td>
  </tr>
</table>

### Which of the following parallel computing solutions would minimize the amount of time it takes to execute all four processes?

I chose: (B) Running processes P and R on one processor and processes Q and S on the other processor \
Correct Answer: (A) Running processes P and Q on one processor and processes R and S on the other processor

A misunderstanding on my part. There are only two processors, and the processes will run one after another. In other words, if I ran P and R on one processor, it would run P first (30 seconds), then run R (20 seconds), making the entire processor take 50 seconds to run. Since we have two processors, we'd want to make the runtime for both of them as similar as possible, that way one processor isn't waiting for the other to complete its calculations. Answer A is the best for this, making processor 1 run P+Q (30+10=40) and processor 2 run R+S (20+15=35). That way, the time it takes to complete all processes is 40 seconds, the larger of the two runtimes.

## Question 68

The following code segment is intended to remove all duplicate elements in the list myList. The procedure does not work as intended.
```
j ← LENGTH(myList)
REPEAT UNTIL(j = 1)
{
  IF(myList[j] = myList[j - 1])
  {
  REMOVE(myList, j)
  }
  j ← j - 1
}
```
### For which of the following contents of myList will the procedure NOT produce the intended results?

I chose: (C) [30, 50, 40, 10, 20, 40] \
Correct Answers: (A) [10, 10, 20, 20, 10, 10] and (C) [30, 50, 40, 10, 20, 40]

I forgot it was multiple choice... Anyways, the 'remove duplicates' program is in fact not a 'remove duplicates' algorithm, but a 'remove consecutive duplicates' algorithm. It only removes a number if the element to the left of it is the same, meaning it will leave duplicates if they aren't consecutive. In this case, C is correct because the 40s are apart, meaning the program wouldn't work as intended and would leave both 40s in the list. A is also correct because it would only remove the rightmost 10 of both pairs, leaving the final list to be [10, 20, 10]. Since there is still a duplicate 10, the program doesn't work as intended.