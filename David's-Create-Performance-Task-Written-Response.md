3a. Provide a written response that does all three of the following:

i. Describes the overall purpose of the program

* The overall purpose of the program is to quiz users on the astronomers that I have placed in my Astronomers Database.
* When run, it will present ten randomized multiple choice questions about the astronomers in my database.
* After submitting the responses, the user will receive their score out of 10 and an answer key for the non-randomized questions.
* However, if the user does not answer all of the questions, they will receive an error

ii. Describes what functionality of the program is demonstrated in the video

* In the astronomertrivia.py program, it starts with a dictionary with the keys being the questions and the values being the answer choices. The correct answer choice is always first to make the scoring() function easier. The shuffle() function starts with an empty list until the sequence of the function randomly selects keys from a dictionary and fills the list up with them. The astronomertrivia() function calls the shuffle() function to shuffle the keys in the questions_options dictionary and get their respective values, also shuffled by the astronomertrivia() function. And the scoring() function scores the user's answers. If the response matches the first option in the list of options in the dictionary value, then the function will add 1 to the user's score.
* The astronomertrivia.html program simply sets up the URL for the scoring page
* The trivia_scored_answers.html page presents the output of the program: the user's score out of 10 and an answer key for the user to check his/her work

iii. Describes the input and output of the program demonstrated in the video

* The input of the program is the user's response to the randomized multiple choice questions
* The output of the program is the user's score out of 10 and an answer key for the non-randomized questions

3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.

i. The first program code segment must show how data have been stored in the list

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
* A dictionary is technically not a list, but there are lists inside this dictionary to store the answer choices

ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose.

```
def shuffle(q):
    """
    This function is for shuffling the dictionary keys, which are the questions.
    Input q is not a list, but a dictionary
    """
    # selected_keys is a list of the shuffled questions
    selected_keys = []
    i = 0
    while i < len(q):
        current_selection = random.choice(list(q.keys()))
        if current_selection not in selected_keys:
            selected_keys.append(current_selection)
            i = i+1
    return selected_keys
```
* This function uses the keys in the list to shuffle them, since shuffling the questions is a part of the program's purpose

Then, provide a written response that does all three of the following:

iii. Identifies the name of the list being used in this response

* The name of the dictionary is original_questions_options_dict, and the list contained within it is called questions_options

iv. Describes what the data contained in the list represent in your program

* The dictionary contains the questions in their non-shuffled order as the keys and a list of option choices as the values

v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list

* My program code could not be written because the dictionary is required to properly organize the data in the form of keys and values for their questions.
* The lists in the dictionaries are to properly organize the answer choices so that they don't get randomly jumbled

3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure

i. The first program code segment must be a student-developed procedure that:
□ Defines the procedure’s name and return type (if necessary)
□ Contains and uses one or more parameters that have an effect on the functionality of the procedure
□ Implements an algorithm that includes sequencing, selection, and iteration

```
def shuffle(q):
    """
    This function is for shuffling the dictionary keys, which are the questions.
    Input q is not a list, but a dictionary
    """
    # selected_keys is a list of the shuffled questions
    selected_keys = []
    i = 0
    while i < len(q):
        current_selection = random.choice(list(q.keys()))
        if current_selection not in selected_keys:
            selected_keys.append(current_selection)
            i = i+1
    return selected_keys
```
* This procedure is called shuffle() and it returns the selected_keys, which are the shuffled questions in a list.
* The parameter is the q, which are the keys in the dictionary
* Sequencing is used in the selected_keys.append(current_selection) line, which appends the current_selection. Selection is used in the current_selection = random.choice(list(q.keys))) line, which randomly selects questions from the dictionary. And iteration is used in the while loop, which sets the condition of while i is less than the length of q

ii. The second program code segment must show where your student-developed procedure is being called in your program

```
def astronomertrivia():
    questions_shuffled = shuffle(questions_options)
    for q in questions_options.keys():
        random.shuffle(questions_options.get(q))
    return render_template('astronomertrivia.html', q = questions_shuffled, o = questions_options)
```
* This function calls the shuffle() function and uses it for the dictionary

Then, provide a written response that does both of the following:

iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program

* The identified procedure shuffles the questions in the dictionary and it contributes to the overall functionality of the program because shuffling the questions is a necessary part of the program

iv.  Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.

* First, the shuffled() function starts with an empty list and sets i = 0
* Then, while i is still less than the length of the items in the dictionary, it randomly selects a key from the dictionary.
* If the current selection is not in the selected keys, the function will append the current selection
* Then, we add 1 to i
* The last step is to return the selected keys

3d. Provide a written response that does all three of the following:

i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.

First call:

```
def astronomertrivia():
    questions_shuffled = shuffle(questions_options)
    for q in questions_options.keys():
        random.shuffle(questions_options.get(q))
    return render_template('astronomertrivia.html', q = questions_shuffled, o = questions_options)
```
* In the first call, the astronomertrivia() function calls the shuffle() function to shuffle the questions and options in the dictionary

Second call:

```
def quiz_tester():
    # Defining Score variables
    score = 0
    shuffled_questions = shuffle(questions_options)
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
* In the second call, the quiz_tester() function calls the shuffle() function to randomly shuffle the questions and options in the dictionary to be presented when the astronomertrivia.py program is run.

ii. Describes what condition(s) is being tested by each call to the procedure

Condition(s) tested by the first call:

* Starts with an empty list to be filled with the keys in the dictionary. It also gets the keys in the dictionary, which returns the shuffled values

Condition(s) tested by the second call:

* Starts with an empty list to be filled with the keys in the dictionary. It also gets the keys in the dictionary, which returns the shuffled values

iii. Identifies the result of each call

Result of the first call:

* The questions and options from the dictionary shuffled in a random order

Result of the second call:

* The questions and options from the dictionary presented one by one in a random order

Code:
* astronomertrivia.py: 92 lines of code
```
from flask import Flask, Blueprint, render_template, request
import random, copy

# app = Flask(__name__)
app_astronomertrivia = Blueprint('createtask', __name__,
                     url_prefix='/createtask',
                     template_folder='templates/',
                     static_folder='static',
                     static_url_path='assets')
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

questions_options = copy.deepcopy(original_questions_options_dict)


def shuffle(q):
    """
    This function is for shuffling the dictionary keys, which are the questions.
    Input q is not a list, but a dictionary
    """
    # selected_keys is a list of the shuffled questions
    selected_keys = []
    i = 0
    while i < len(q):
        current_selection = random.choice(list(q.keys()))
        if current_selection not in selected_keys:
            selected_keys.append(current_selection)
            i = i+1
    return selected_keys

@app_astronomertrivia.route('/astronomertrivia/')
def astronomertrivia():
    questions_shuffled = shuffle(questions_options)
    for q in questions_options.keys():
        random.shuffle(questions_options.get(q))
    return render_template('astronomertrivia.html', q = questions_shuffled, o = questions_options)

@app_astronomertrivia.route('/scoring/', methods=['POST'])
def scoring():
    # This is a function that does the scoring of the user's answers
    correct = 0
    for i in questions_options.keys():
        answered = request.form[i]
        if original_questions_options_dict[i][0] == answered:
            correct = correct+1
    # return '<h1>Final Score: <u>'+str(correct)+'</u> out of 10</h1>'
    return render_template('trivia_scored_answers.html', s = correct, q = questions_options.keys(),o = original_questions_options_dict)

def quiz_tester():
    # Defining Score variables
    score = 0
    shuffled_questions = shuffle(questions_options)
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
* astronomertrivia.html: 23 lines of code
```
<!DOCTYPE html>
<html lang="en">
{% include "layouts/base.html" %}
<head>
    <meta charset="UTF-8">
    <title>Astronomer Trivia</title>
</head>
<body>
<h1>Astronomer Trivia</h1>
<form action={{url_for('createtask.scoring')}} method='POST'>
    <ol>
        {% for i in q %}
            <li> <u>{{i}}</u> </li>
            {% for j in o.get(i) %}
                <input type='radio' value='{{j}}' name='{{i}}' />
                <label> {{j}}</label><br>
            {% endfor %}
        {% endfor %}
    </ol>
    <input type="submit" value="submit" />
</form>
</body>
</html>
```
* trivia_scored_answers.html: 18 lines of code
```
<!DOCTYPE html>
<html lang="en">
{% include "layouts/base.html" %}
<head>
    <meta charset="UTF-8">
    <title>Astronomer Trivia Answers</title>
</head>
<body>
<h1>Final Score: <u>{{ s }}</u> out of 10</h1>
<ol>
    {% for i in q %}
        <b>Question:</b> <u>{{i}}</u><br>
         <b>Answer:</b> {{o.get(i)[0]}} <br><br>

    {% endfor %}
</ol>
</body>
</html>
```