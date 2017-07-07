To begin the "Hack Me" challenge you will need 3 things
* The expression code below
* Time
* Simple problem solving skills

The code:

    @name Hack Me Challenge
    @persist SignalName:string
    interval(100)
    if(first()){
        SignalName = "Your guess" #Change this string to what you think the answer is. Change it to Problem to get the problem

       #Do not edit below this line
        dsJoinGroup(SignalName)
        dsSetScope(2)
    }

    if(dsClk()){
        print(dsGetString())   
    }

After pasting the expression into game you will have to solve a problem to get the "SignalName" for the chip.
Once you think you have completed the challenge there will be a stand with an expression and a button, Press the button to test if you have the correct answer for the signal. The first person to tell me what the answer is will get the prize. Good Luck 😄 