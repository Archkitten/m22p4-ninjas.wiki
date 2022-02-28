[1 min runtime video (temporarily broken)](https://drive.google.com/file/d/1arVUSuu5T2Ki0YowWZS2923QyfuW7tll/view?usp=sharing) \
[1+ min runtime video](https://drive.google.com/file/d/133athoy0wz14ESAamBjc7DteBIE3sAXi/view?usp=sharing)

My Idea:
I will create an astronomy trivia quiz. User will input a preferred category and number of questions. The program will keep track of the score and ask the number of questions the user inputs. If the user requests a certain category, all the questions will be from that category. 

Written Response:\
3 a. Provide a written response that does all three of the following:
Approx. 150 words (for all subparts of 3a combined)\
i. Describes the overall purpose of the program\
The purpose of the program is to provide a quiz-like trivia game where the user answers a certain user-selected number of questions in one of several chosen categorys, all related to astronomy. The score is calculated and shown at the end.\
ii. Describes what functionality of the program is demonstrated in
the video\
Our program had to be adapted to our MVC format, which includes HTML. The video demonstrates the user-input and final score functionality and the questions asked by the program. We were not able to implement the number of questions.\
iii. Describes the input and output of the program demonstrated in
the video\
The input is for answering the displayed questions. The correctly answered questions are used to calculate the score, which is displayed as an output.\

3 b. Capture and paste two program code segments you developed during
the administration of this task that contain a list (or other collection
type) being used to manage complexity in your program.
Approx. 200 words (for all subparts of 3b combined, exclusive of
program code)\
```
human_space_travel = ["In what year did Neil Armstrong land on the moon?", "Which President cancelled the Apollo program?", "Which President authorized the Apollo program?", "How many space shuttles were built?", "Which space shuttle exploded in 1986?", "What is the name of NASA's first manned spaceflight program?", "Who was the first American in space?", "Which German and former-Nazi rocket scientist led the Apollo program?"]
human_space_answers = ["1969", "Richard Nixon", "John F. Kennedy", "5", "Challenger", "Mercury", "Alan Shepard", "Wernher von Braun"]

```
```
    if category == "Human Space Travel":
      # x = random.randrange(len(human_space_travel))
      print(human_space_travel[i])
      answer = input("Type your answer: ")
      correct = human_space_answers[i]
      if answer == correct:
        print("Correct!")
        score += 1
      else:
        print("Incorrect, moving on")
```
i. The first program code segment must show how data have been
stored in the list.\
ii. The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose.\
Then, provide a written response that does all three of the following:\
iii. Identifies the name of the list being used in this response\
The name of the lists being used are Human Space Travel and Human Space Answers. The program prints the question in each index of Human Space Travel and compares it to the same index of Human Space Answers.\
iv. Describes what the data contained in the list represent in your
program\
Human Space Travel is a list of questions related to human space travel. Human Space Answers is the list of corresponding answers to Human Space Travel.\
v. Explains how the selected list manages complexity in your program
code by explaining why your program code could not be written, or
how it would be written differently, if you did not use the list\
The lists manage complexity by providing a convenient place to store all the questions and answers. Without the list, you would have to write the full question and compare it to the full answer for each question, and you would not be able to choose the number of questions.

3 c. Capture and paste two program code segments you developed during
the administration of this task that contain a student-developed
procedure that implements an algorithm used in your program and a
call to that procedure.
Approx. 200 words (for all subparts of 3c combined, exclusive of
program code)\
```
def trivia(category):
  score = 0
  for i in range(num):
    if category == "Human Space Travel":
      # x = random.randrange(len(human_space_travel))
      print(human_space_travel[i])
      answer = input("Type your answer: ")
      correct = human_space_answers[i]
      if answer == correct:
        print("Correct!")
        score += 1
      else:
        print("Incorrect, moving on")
    elif category == "Unmanned Space Travel":
      # x = random.randrange(len(unmanned_space_travel))
      print(unmanned_space_travel[i])
      answer = input("Type your answer: ")
      correct = unmanned_space_answers[i]
      if answer == correct:
        print("Correct!")
        score += 1
      else:
        print("Incorrect, moving on")
    elif category == "Solar System":
      # x = random.randrange(len(solar_system))
      print(solar_system[i])
      answer = input("Type your answer: ")
      correct = solar_system_answers[i]
      if answer == correct:
        print("Correct!")
        score += 1
      else:
        print("Incorrect, moving on")
  return score
```
```
category = input("Please select a category: Human Space Travel, Unmanned Space Travel, or Solar System\n")
num = int(input("Please select the number of questions\n"))
score = trivia(category)
```
i. The first program code segment must be a student-developed
procedure that:\
□ Defines the procedure’s name and return type (if necessary)\
□ Contains and uses one or more parameters that have an effect
on the functionality of the procedure\
□ Implements an algorithm that includes sequencing, selection,
and iteration\
ii. The second program code segment must show where your
student-developed procedure is being called in your program.\
Then, provide a written response that does both of the following:\
iii. Describes in general what the identified procedure does and how it
contributes to the overall functionality of the program\
The procedure "trivia" accepts the variable "category" as an argument and provides questions from the selected category using if statements and for loops, and then returns the value of score, which is set equal to the variable score.\
iv. Explains in detailed steps how the algorithm implemented in the
identified procedure works. Your explanation must be detailed
enough for someone else to recreate it.\
Score is set at 0 initially. A for loop is used to iterate through each index in the list of questions and corresponding answers. Within the for loop, if statements are used to pull questions from the answers lists for category. The inputs are set as a variable and compared to the items in each index of the answers lists, and if they are equal the score is increased. Score is then returned.\

3 d. Provide a written response that does all three of the following:
Approx. 200 words (for all subparts of 3d combined)\
i. Describes two calls to the procedure identified in written response
3c. Each call must pass a different argument(s) that causes a
different segment of code in the algorithm to execute.\
First call: The user inputs Human Space Travel, which is set equal to the category variable. \
Second call: The user inputs Unmanned Space Travel, which is set equal to the category variable. \
ii. Describes what condition(s) is being tested by each call to the
procedure\
Condition(s) tested by the first call: The program calls the trivia function for Human Space Travel, going to the if statement for that category, which compares whether the inputted category = Human Space Travel, and listing out the questions.\
Condition(s) tested by the second call: The program calls the trivia function for Unmanned Space Travel, going to the if statement for that category, which compares whether the inputted category = Unmanned Space Travel, and listing out the questions.\
iii. Identifies the result of each call\
Result of the first call: Program outputs the questions in each index of the Human Space Travel list up to the index specified by number of questions. \
Result of the second call: Program outputs the questions in each index of the Unmanned Space Travel list up to the index specified by number of questions. \

1. PROGRAM CODE (CREATED INDEPENDENTLY OR COLLABORATIVELY)
Submit one PDF file that contains all of your program code (including
comments). Include comments or acknowledgments for any part of the
submitted program code that has been written by someone other than you
and/or your collaborative partner(s).
IMPORTANT:
If the programming environment allows you to include comments, this is the
preferred way to acknowledge and give credit to another author. However, if the
programming environment does not allow you to include comments, you can add
them in a document editor when you capture your program code for submission.

In your program, you must include student-developed program code that
contains the following:
* □ Instructions for input from one of the following:
* the user (including user actions that trigger events)
* a device
* an online data stream
* a file
* □ Use of at least one list (or other collection type) to represent a collection of data that is stored and used to manage program complexity and help fulfill the program’s purpose 
> IMPORTANT: The data abstraction must make the program easier to develop (alternatives would be more complex) or easier to maintain (future changes to the size of the list would otherwise require significant modifications to the program code).
* □ At least one procedure that contributes to the program’s intended purpose, where you have defined:
* the procedure’s name
* the return type (if necessary)
* one or more parameters
> IMPORTANT:
> Implementation of built-in or existing procedures or language structures, such as
> event handlers or main methods, are not considered student-developed.
* □ An algorithm that includes sequencing, selection, and iteration that is in the
body of the selected procedure
* □ Calls to your student-developed procedure
* □ Instructions for output (tactile, audible, visual, or textual) based on input and
program functionality