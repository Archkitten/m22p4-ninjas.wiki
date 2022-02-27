**3a. Provide a written response that does all three of the following:**

**i. Describes the overall purpose of the program**

* The overall purpose of the program is to quiz users on the astronomers that I have placed in my Astronomers Database.
* When run, it will present ten randomized multiple choice questions with four randomized options about the astronomers in my database.
* After submitting the responses, the user will receive their score out of 10 and an answer key.
* However, if the user does not answer all of the questions, they will receive an error

**ii. Describes what functionality of the program is demonstrated in the video**

* In the astronomertrivia.py program, it starts with a dictionary with the keys being the questions and the values being the answer choices. The correct answer choice is always first to make the scoring() function easier. The shuffle() function starts with an empty list until the sequence of the function randomly selects keys from a dictionary and fills the list up with them. The astronomertrivia() function calls the shuffle() function to shuffle the keys in the questions_options dictionary and get their respective values, which are also shuffled by the astronomertrivia() function. And the scoring() function scores the user's answers. If the response matches the first option in the list of options in the dictionary value, then the function will add 1 to the user's score.
* The astronomertrivia.html program simply sets up the URL for the scoring page
* The trivia_scored_answers.html page presents the output of the program: the user's score out of 10 and an answer key for the user to check his/her work

**iii. Describes the input and output of the program demonstrated in the video**

* The input of the program is the user's response to the randomized multiple choice questions
* The output of the program is the user's score out of 10 and an answer key for the non-randomized questions

**3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.**

**i. The first program code segment must show how data have been stored in the list**

```
original_questions_options_dict = {
    #Format is 'question':[options]
    'What is the name of Nicolaus Copernicus\' idea that the Earth revolves around the sun?':['The Heliocentric Theory of the Universe','The Sun Theory','The Geocentric Theory of the Universe','The Solar System Theory'],
    'How many of Jupiter\'s moons did Galileo Galilei discover?':['4','1','69','79'],
    'Isaac Newton is considered one of the great minds of the Scientific Revolution of which century?':['17th century','14th century','15th century','16th century'],
    'Johannes Kepler discovered that the Earth and other planets revolve around the sun in what-shaped orbits?':['Elliptical','Circular','Parabolic','Hyperbolic'],
    'What field of logic did Aristotle invent?':['Formal logic','Stoic logic','Anviksiki','Informal logic'],
    'How did Michael E. Brown "kill Pluto"?':['He downgraded it to a dwarf planet','He declared that it doesn\'t exist','He found the Roman God of Death himself and beat him to death','He identified it as not a planet but an asteroid'],
    'Albert Einstein\'s theory of relativity led to which astronomical discovery?':['The origin of the universe','The multiverse','How the sun was created','How the constellations were formed'],
    'What did Tycho Brahe\'s astronomical instruments do?':['Measure and fix the positions of the stars','Determine which stars were actually planets','Measure the radius of the earth','Observe faraway planets without traveling to space'],
    'Edwin Hubble proved that nebulae are actually...':['Galaxies beyond the Milky Way','Supernovas','Baby stars','Asteroids being formed'],
    'What radiation did William Herschel discover?':['Infrared radiation','Gamma radiation','Ultraviolet radiation','Microwave radiation']
}
```
* There are lists inside this dictionary to store the answer choices, such as "['The Heliocentric Theory of the Universe','The Sun Theory','The Geocentric Theory of the Universe','The Solar System Theory']" for "What is the name of Nicolaus Copernicus' idea that the Earth revolves around the sun?" The 10 questions and their multiple choice options are stored in the dictionary: original_questions_options_dict

**ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose.**

```
def shuffle(q, t):
    """
    This function is for shuffling the dictionary keys, which are the questions.
    Input q is not a list, but a dictionary
    """
    # selected_keys is a list of the shuffled questions
    selected_keys = []
    i = 0
    if t == "random":
        while i < len(q):
            current_selection = random.choice(list(q.keys()))
            if current_selection not in selected_keys:
                selected_keys.append(current_selection)
                i = i+1
    else:
        selected_keys = sorted(list(q.keys()))
    return selected_keys
```
* This function uses the keys in the list to shuffle them, since shuffling the questions is a part of the program's purpose

Then, provide a written response that does all three of the following:

**iii. Identifies the name of the list being used in this response**

* The name of the list is selected_keys

**iv. Describes what the data contained in the list represent in your program**

* At the end of the procedure, the selected_keys list contains the questions in the dictionary in a shuffled order

**v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list**

* My program code would be much more complicated if it were written without the list because the questions need to be written in a random order.
* Without the list, the questions would always have to be in the same order every time.

**3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure**

**i. The first program code segment must be a student-developed procedure that:**

□ Defines the procedure’s name and return type (if necessary)

□ Contains and uses one or more parameters that have an effect on the functionality of the procedure

□ Implements an algorithm that includes sequencing, selection, and iteration


```
def shuffle(q, t):
    """
    This function is for shuffling the dictionary keys, which are the questions.
    Input q is not a list, but a dictionary
    """
    # selected_keys is a list of the shuffled questions
    selected_keys = []
    i = 0
    if t == "random":
        while i < len(q):
            current_selection = random.choice(list(q.keys()))
            if current_selection not in selected_keys:
                selected_keys.append(current_selection)
                i = i+1
    else:
        selected_keys = sorted(list(q.keys()))
    return selected_keys
```
* This procedure is called shuffle() and it returns the selected_keys, which are the shuffled questions in a list.
* The parameter is the q, which are the keys in the dictionary
* Sequencing is used in the selected_keys.append(current_selection) line, which appends the current_selection. Selection is used in the current_selection = random.choice(list(q.keys))) line, which randomly selects questions from the dictionary. And iteration is used in the while loop, which sets the condition of while i is less than the length of q

**ii. The second program code segment must show where your student-developed procedure is being called in your program**

```
def astronomertrivia():
    questions_shuffled = shuffle(questions_options)
    for q in questions_options.keys():
        random.shuffle(questions_options.get(q))
    return render_template('astronomertrivia.html', q = questions_shuffled, o = questions_options)
```
* This function calls the shuffle() function and uses it for the dictionary

Then, provide a written response that does both of the following:

**iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program**

* The identified procedure shuffles the questions in the dictionary and it contributes to the overall functionality of the program because shuffling the questions is a necessary part of the program

**iv.  Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.**

* First, the shuffled() function starts with an empty list and sets i = 0
* Then, while i is still less than the length of the items in the dictionary, it randomly selects a key from the dictionary.
* If the current selection is not in the selected keys, the function will append the current selection
* Then, we add 1 to i
* The last step is to return the selected keys

**3d. Provide a written response that does all three of the following:**

**i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.**

First call:

```
def astronomertrivia():
    questions_shuffled = shuffle(questions_options, "random")
    for q in questions_options.keys():
        random.shuffle(questions_options.get(q))
    return render_template('astronomertrivia.html', q = questions_shuffled, o = questions_options)
```
* In the first call, the astronomertrivia() function calls the shuffle() function to shuffle the questions and options in the dictionary randomly

Second call:

```
def quiz_tester():
    # Defining Score variables
    score = 0
    shuffled_questions = shuffle(questions_options, "sorted")
    # print(questions_options.values())
    # print(shuffled_questions)
    # print(questions_options.keys())


    counter = 1
    for i in shuffled_questions:
        print(counter, i)
        counter = counter + 1
        random.shuffle(questions_options.get(i))
        options_dict = {'a': questions_options.get(i)[0], 'b': questions_options.get(i)[1],
                        'c': questions_options.get(i)[2], 'd': questions_options.get(i)[3]}
        for j in options_dict.keys():
            print(j + ')', options_dict.get(j))
        answer = input()

        if options_dict.get(answer.lower()) == original_questions_options_dict.get(i)[0]:
            print("Correct")
            score = score + 1
        else:
            print("Incorrect, the correct answer is", original_questions_options_dict.get(i)[0])


    print("Final Score = ", score, "out of 10")

if __name__ == '__main__':
    # app.run(debug=True)
    quiz_tester()
```
* In the second call, the quiz_tester() function calls the shuffle() function to shuffle the questions in a sorted order and shuffle the options in a random order in the dictionary to be presented when the astronomertrivia.py program is run.

**ii. Describes what condition(s) is being tested by each call to the procedure**

Condition(s) tested by the first call:

* The shuffled options, t, is "random", so the astronomer questions are shuffled randomly

Condition(s) tested by the second call:

* The shuffled options, t, is "sorted", so the astronomer questions are shuffled in a sorted order

**iii. Identifies the result of each call**

Result of the first call:

* The questions from the dictionary are shuffled in a random order

Result of the second call:

* The selected questions from the dictionary are presented one by one in a sorted order