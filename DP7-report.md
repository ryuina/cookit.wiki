# <p style="text-align: center;">DP7 : User Testing</p>  

<br>
<p style="text-align: right;"> <strong>Team Cookit</strong><br>Ina Ryu, Yongseok Kwon<br>Jaeheon Kim, Jaejin Hwang</p><br>


## 1. Introductions

 In DP7, we set user test in motion with hi-fi prototype which we made. Our target users were self-boarders, so we found self-boarders for users. We gave some tutorial for helping learnability.

 In DP6, we actually implemented web based interface. Our target users were self-boarders, and our POV was that serve to self-boarders fit recipe by making that they can use existing ingredients, and they can optimize recipe by using substitutes. To achieve this goal, we made 3 tasks : Ingredients based menu searching, Recipe filtering, Recipe optimization.  
 During implementation, we considered about classmates’ feedbacks by heuristic evaluation, and we tried to reflect them. We redesigned whole interface grid, and tried to classified each interaction factors and made it more intuitive to use. Also, we chose color code of our interface by pastel tone green and magenta, so we tried to make it more well-polished.  
 At technical parts during implementation, we connected each tasks by data : Ingredients tag user input, or recipe code user finally choose. By this data, we made user can easily find user-fit menu and recipe.


## 2. Written protocol
**Instructions for preparation and setting up the testing environment**:

1. Preparation
    1. Prepare laptop, recording devices (voice recording & pictures & questionnaires paper)
    2. Start https://ryuina.github.io/cookit/index.html
    3. Chrome web browser with mobile size
        1. developer tool
        2. toggle device toolbar
    4. Introduction and consent
    5. give tutorial
    6. give questionnaire

URL : [https://ryuina.github.io/cookit/index.html](https://ryuina.github.io/cookit/index.html) (with Chrome web browser - toggle device toolbar)

**Introduction and informed consent** :

1. This is recipe searching service for self-boarders.
2. For self-boarders, there are not enough ingredients.
3. And they have only few cookwares.
4. They eat alone, so they should eat ingredients that they have not to make them rotten.
5. So Cookit gives them recommendations with their ingredients.
6. And also Cookit gives them better way to get the recipe that fit to you, by giving three main tasks.

Cookit services :  

* New searching methods
* Easier recipe filtering
* Recipe optimization by using substitutes

**Tutorial** : 

![사진1](img/revtut001.png)
![사진2](img/revtut002.png)
![사진3](img/revtut003.png)


**Task list & instruction** :

Task1. Input ingredient and search for menu.

1. Click search tab for input ingredient

2. Search menu by input ingredient

3. Scroll page for see whole menu

4. Find menu that you want to cook
 
Task2. Find recipe by using filter.

1. Click filter tab

2. Adjust filter for fix the recipe list

3. Find for recipe
 
Task3. Make recipe that fit to you by select recipe’s substitute.

1. Swipe left or right for move step to step

2. Click red letter for change substitute

3. Click blue letter for see further information 


**Questionnaires, Interview questions** :

- About Tutorial (Easy to understand)
- Overall Question for whole task (design, functionality)
	(appropriateness, convenience, predictable)
- Some specific design detail of each task
	(Ex. slider, filter, search box… etc)

Question about Tutorial

* Is there any ambiguous explanation during tutorial? (hard to understand point)

Question about Overall Part.

* Is home button (& back button)  intuitively predictable?
	→ if no, why?

* Can you undo or redo something easily?
	→ if no, why?
 
* Please give convenience score.
	→ ?/7 (1 for bad 7 for good)

Task 1

* Are ingredient box enough big?

* Is search box too small?
 
* Anything uncomfortable or improvement point for task 1?
 
Task 2

* Is this UI easily predictable? (Can you feel comfortable for understanding meaning of these information?)

* Is filter appear option natural?

* Anything uncomfortable or improvement point for task 2?

Task 3

* Does slider bar help to inform where you are, which step you need ?

* Is pink text (for substitution) awareble?
 
* Anything uncomfortable or improvement point for task 3?

**Debrief prompt** :

---  
Thanks for applying test. Your answering data will affect positive to our project "Cookit". Our project "Cookit" makes services which can help self-boarder who doesn't have many ingredients and cookwares. Again, Thanks for applying these user test.

---	

## 3. Session observations 

### Participant 1 

* Occupation : Student
* Gender :  Male
* Age :  23
* Location :  Daejeon
* Experience :  1 year
* Brief description :   ID department, UI expert, have cooked Fried Rice.

![사진13](img/P1.jpeg)  

**summary**  

Participant 1(P1) easily used this interface. P1 is expert of UI. P1 thought Cookit is helpful for cooking beginners. But P1 thought it can be hard for first-time users to know what Cookit is for.

### Participant 2 

* Occupation : Student
* Gender :  Male
* Age :  22
* Location :  Daejeon
* Experience :  3 monthes
* Brief description :  ID and ME department, UI intermediate, have cooked Kimchi Ziggae. 

![사진14](img/P2.jpeg)  

**summary**  

Participant 2(P2) used this interface but sometimes failed. P2 didn't know the existency of filter button. And P2 felt Cookit needs more data to test well.

### Participant 3 

* Occupation : MS Student
* Gender :  Male
* Age : 25  
* Location :  Daejeon
* Experience : 1.5 years  
* Brief description : Engineering Department, no relation with UI design.     

![사진15](img/P3.png)  

**summary**  

Participant 3(P3) used this interface not that familiarly. But P3 felt Cookit is helpful for cooking beginners. P3 didn't need filters.


## 4. Usability lessons

**Overall issue :**   

* Additional system
	* Saving the user’s recipe. 
	* **It is hard for first-time user to know what system is.**  
-> Provide Guide page for each task  
* UI  
	* Home button is not familiar.
	* Not using back button in ui, use phone’s back button  
 
**Task 1 :**

* Search Bar
	* Complete the ingredient not only with plus icon, with enter
	* **May not know the specific alphabet of ingredient.**
* System
	* **Separate to ingredient only or ingredient include.**  
	-> Prefer ingredient include.
	* **It is confuse that input ingredient but there are menu image in below.**
 
**Task 2 :**

* UI
	* Try to click title, instead of home button for go home.
	* **Difficulty icon is hard to recognize.**
* Filter Button
	* **Filter may not useful for less recipes.**
	* Miss the filter button.
	* **Filter’s apply button is ‘filter’**
 
**Task 3 :** 
	
* Usability
	* **Substitute tab from the step 0.**
	* Picture in step will help.
	* It is not go up when swipe to next step.
* Functionality
	* **It is not indicated to be swipe.**
	* **Progress bar swipe is not working.**
* UI
	* Substitute looks like explanation of ingredient.
	* **Video for difficult part.**
	* **It was hard to recognize substitute is clickable.** 


## 5. Plan for iteration
### Furthermore implementation issues for task #1
 
1. Matching functions of ‘+’ button in interface and enter button on keyboard in iphone do.
	* During user test, we found that user who used iphone for test could not input ingredients by enter button on keyboard, so he input by touching ‘+’ button in interface. So we will fix it.
 
2. When user inputs some ingredients, show all menus using those ingredients.
	* After user test, many user gave feedback that when user input ingredient, they want to see all menus using that ingredient. So we will change menu recommending algorithm to show all menus using input ingredient.
 
* By these implementations, we want to make a interface of task #1 to  
	* *improve ‘ingredients input experience’ be easier and more comfortable.*
 
 
### Furthermore implementation issues for task #2
 
1. Make information indicators be more intuitive.
	* Actually personal understanding was different, but it was clear that user could not understand our information indicator fully. So we will change their design to be more intuitive.
 
2. Change filter interface fit to each filtering factor.
	* There were some feedbacks that filtering interface is not clearly and effective, even filter interface is not useful. Also, one participant could not find filter button. So we will redesign filter interface.
 
3. By these implementations, we want to make a interface of task #2 to
	* *make user can get information of each recipes clearly by their indicators.*
	* *make ‘filter using experience’ be more useful and intuitive.*
 
 
### Furthermore implementation issues for task #3
 
1. Making substitutes tab be more clickable and changeable.
	* In all user test session, user gave feedback that they were confused that what is clickable, and what is changeable. So we will redesign UI factors to show clickable and changeable things clearly.
 
2. Adding more visual aids for each steps and preparation phase.
	* During user test, some user said that “helping video is very nice idea, but I also want each step’s photo to understand each step easier”. So we will add more photo to help users to use our interface.
 
3. Comparing between swipe and button to move to next step.
	* After user test, we got a feedback that user is worried that when user is cooking, it will be hard to swipe screen, and he may feel it’s dirty. So we will discuss about ‘Comparing between swipe and button to move to next step’ issue and fix interface to be a better way.
 
4. By these implementations, we want to make a interface of task #3 to	
	* *make user can understand and use function of substitutes tab.*
	* *make user can understand each step of recipe in real using scenario.*
	* *make user can use our interface easier and cleaner in real scenario.*

![사진15](img/plan.png)

## 6. Studio reflextion

Feedback #1)  

Your recording strategy especially taking screenshots is good because it's easy to see bugs.


Feedback #2)  

Instructions are written in functions. I wish it is written in user word. And tutorials should be defined perfectly for the normal users who are not expert of UI.


- Thanks, so we re-defined our tutorials to fit to normal users. 


Feedback #3)  

I like the recording way that uses Google Forms.


Feedback #4)  

Tutorials are so specific that make users just do like the tutorial. What if make tutorials in higher level.

- Thanks, we also thought about that issue, and we fixed our tutorials more briefly (and also in user words).


Feedback #5)  

How will you gather the users? I wish to gather not only expert users but also novice users.

- Thanks, our target users are self-boarders. And we also need various level of users. That's why we gathered those three users from expert to novice, and within various experiences.



