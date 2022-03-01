[Our video](https://youtu.be/QqZtllgqJjk )

Written responses

**3a. Provide a written response that does all three of the following:**
**i. Describes the overall purpose of the program:**
* The program is used to calculate whether or not you are more of the sun or moon.
* There will be 7 questions asked that require a reply on a scale from 1 to 5, 1 being more of a moon while 5 being more of a sun.
* The user can not put a number lower than 1 or higher than 5; if they do they will receive an error.

**ii. Describes what functionality of the program is demonstrated in the video:**
* The python program uses for loops to call the given variables in the html which are then sent to another for loop which adds them all together which creates a total that can be divided and referenced in conditionals later that will determine what the users message will say. This message is stored in a list and the conditionals will reference a random list item and send it back to the html to be displayed

**iii. Describes the input and output of the program demonstrated in the video:**
* The input is the numbers inputted by the user
* The outputs are the percentages of sun and moon and the response of whether you are more of sun or moon, followed by a pun following your outcome.

**3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.**

**i. The first program code segment must show how data have been stored in the list:**
```
    pun = ["You're so sunny",
           "Going to space? Been there, sun that!",
           "Going to space? Been there, sun that!",
           "The sun has loads of degrees, but it's never even been to university!"
           ]
    mpun = [
        "What did scientists say when they discovered a skeleton on the surface of the moon? The cow didn't make it.",
        "What does Buzz Aldrin say when he meets people? I am the second person to land on the moon. Neil before me.",
        "What does Dwayne Johnson become when he lands on the moon? A moon rock.",
        "Why was the moon landing fake? Because the moon is still up there. It did not land anywhere."
```
List is stored in two categories ("pun" and "mpun"), where "pun" represents sun puns and "mpun" represents moon puns.

**ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose:**
```
    if request.form:
        for i in range(7):
            reqformval = "ques" + str(i+1)
            ques[i] = request.form.get(reqformval)
            print(ques[i])
        #calculates percentage moon
        if ques[0] != "":
            resultpy = calculate(ques)
            percentagemoon = 100 - resultpy
        else:
            resultpy = 9999
            #gives message based on whether sun or moon(random item from list)
        if resultpy > percentagemoon:
            msg = "You are more like the sun!!!!" + " " + (random.choice(pun))
        else:
            msg = "You are more like the moon!!!!" + " " + (random.choice(mpun))
```
After the percentages are calculated, if and else statements are used to determine which list of puns should be used.

**iii. Identifies the name of the list being used in this response:**
* "pun" and "mpun"

**iv. Describes what the data contained in the list represent in your program:**
* The data stored in our lists are sun and moon puns

**v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list:**

* If the selected lists were not written in my program, then the puns will randomly come out and will not be categorized as two lists. The sun and moon puns would be mixed up.

**3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure:**
**The first program code segment must be a student-developed procedure that:**

□ Defines the procedure’s name and return type (if necessary)

□ Contains and uses one or more parameters that have an effect on the functionality of the procedure

□ Implements an algorithm that includes sequencing, selection, and iteration

```
def calculate(ques):
    total = 0
    for i in range(7):
            total = total + int(ques[i])
    percentagesun = round((total/ 35)*100)
    return 
```

**ii. The second program code segment must show where your student-developed procedure is being called in your program**

```
 if request.form:
        for i in range(7):
            reqformval = "ques" + str(i+1)
            ques[i] = request.form.get(reqformval)
            print(ques[i])
        #calculates percentage moon
        if ques[0] != "":
            resultpy = calculate(ques)
            percentagemoon = 100 - resultpy
        else:
            resultpy = 9999
```

**iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program**

* It adds together the responses and divides it and gets a percentage that can be compared and used to see which planet the user is more like

**iv. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.**

* The algorithm adds the totals together and then assigns the total to a variable. This variable is then divided by 35 because that is the max number that can be given and this divided total is then multiplied by 100 and rounded to the nearest 1 for the percentage like the sun.

**3d. Provide a written response that does all three of the following:**

**i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.**

**First call:**
```
def sunormoon():
    # possible messages depending on what you get
    pun = ["Youre so sunny",
           "Going to space? Been there, sun that!",
           "Going to space? Been there, sun that!",
           "The sun has loads of degrees, but it's never even been to university!"
           ]
    mpun = [
        "What did scientists say when they discovered a skeleton on the surface of the moon? The cow didn't make it.",
        "What does Buzz Aldrin say when he meets people? I am the second person to land on the moon. Neil before me.",
        "What does Dwayne Johnson become when he lands on the moon? A moon rock.",
        "Why was the moon landing fake? Because the moon is still up there. It did not land anywhere."
    ]
    msg = "FINISH THE TEST FIRST"
    ques = []
```

**Second call:**
```
if request.form:
        for i in range(7):
            reqformval = "ques" + str(i+1)
            ques[i] = request.form.get(reqformval)
            print(ques[i])
        #calculates percentage moon
        if ques[0] != "":
            resultpy = calculate(ques)
            percentagemoon = 100 - resultpy
        else:
            resultpy = 9999
            #gives message based on whether sun or moon(random item from list)
        if resultpy > percentagemoon:
            msg = "You are more like the sun!!!!" + " " + (random.choice(pun))
        else:
            msg = "You are more like the moon!!!!" + " " + (random.choice(mpun))

    return render_template("sunormoon.html", result=resultpy, moonp=percentagemoon, mesg=msg)
```
* calls resultpy

**Describes what condition(s) is being tested by each call to the procedure Condition(s) tested**

**First call:**
```
   if request.form:
        for i in range(7):
            reqformval = "ques" + str(i+1)
            ques[i] = request.form.get(reqformval)
            print(ques[i])
```
* The condition is that there has to be a request form for the variables to be received

**Second call:**
```
        if resultpy > percentagemoon:
            msg = "You are more like the sun!!!!" + " " + (random.choice(pun))
        else:
            msg = "You are more like the moon!!!!" + " " + (random.choice(mpun))
```
* second condition tested is this where it tests if the moon percentage is less than the sun or not

**iii. Identifies the result of each call**

**First call:**
* The results for the first call are getting the user inputs from the HTML

**Second call:**
* The second results are the random message from the list (the puns)


The create task is a original code that includes:
1.  One of the following:
* the user (including user actions that trigger events) The user will input the scores their answers to the quiz questions.
* a device
* an online data stream
* a file
2.  A list The list will be a list of quotes and messages based on the score.
3.  A procedure or function The procedure will be compare the scores and answers to see what is more similar to the user.
4.  An algorithm for this I will create a way for the page to calculate the scores leaning towards whichever planet

After this a video will be made that must include
* Input to your program
* At least one aspect of the functionality of your program
* Output produced by your program 

And finally a written response to multiple different questions

Example of list:
```
list1 = [
    "1",
    "2",
    "3",
    "4",
    "5",

]
```

Example of procedure:
Example of an algorithm:
```
if score >= 90:
    import random
    print(random.choice(list1))
elif score >= 80:
    import random
    print(random.choice(list2))
elif score >= 70:
    import random
    print(random.choice(list3))
elif score >= 60:
    import random
    print(random.choice(list4))
else:
    if score >= 0:
        import random
        print(random.choice(list5))
```

List: list of possible messages
algorithm: Adding and dividing for percentage scores
Function: Function to solve for percentage like the un and return it to be used later
user input: User will put in their scores and  thoughts on each question.