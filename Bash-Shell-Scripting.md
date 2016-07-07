#### Bash Tutorials
[Learn Bash in Y Minutes](https://learnxinyminutes.com/docs/bash/)  


#### Bash Conditionals
To compare strings use: =, !=, <, >  
To compare integers: -eq, -ne, -lt, -gt, -le, -ge  
To compare expressions: !, -a, -o (not, and, or)  
Booleans: 0, 1, (>0 means error occurred)  
Compound expressions: &&, !!  

#### Bash Flow Control: if/then/else/fi 
    if [ $Name != $USER ] && [ "$Age" -eq 15 ]
    then
        echo "Your name isn't your username"
    else
        echo "Your name is your username"
    fi

#### Bash Flow Control: case/in/esac 
Similar to switch in C++ and Java  

    case "$Variable" in
        #List patterns for the conditions you want to meet
        0) echo "There is a zero.";;
        1) echo "There is a one.";;
        *) echo "It is not null.";;  # Default case
    esac

#### Bash Loops: for/do/done 
Note the many evaluation expressions to set up a loop 
Bash for loops iterate for each of the arguments given in the evaluation expression.

    # Traditional for loop
    for ((a=1; a <= 3; a++))
    do
        echo $a
    done

    # Loop over files 
    # Run the command 'cat' on file1 and file2
    for Variable in file1 file2
    do
        cat "$Variable"
    done

    # The contents of $Variable is printed three times.
    for Variable in {1..3}
    do
        echo "$Variable"
    done

    # This takes the output from a command
    # This will cat the output from ls
    for Output in $(ls)
    do
        cat "$Output"
    done

#### Bash Loops: while/do/done loop
    while [ true ]
    do
        echo "loop body here..."
        break
    done

#### Bash Functions
With or without the keyword "function."    
Note that an integer is returned like in C++ and no semicolons are used to terminate statements.  
The functions below are called with simply "foo" or "bar."

    # With the function keyword
    function foo ()
    {
        echo "Arguments work just like script arguments: $@"
        echo "And: $1 $2..."
        echo "This is a function"
        return 0    
    }

    # Without the function keyword
    bar ()
    {
        echo "Another way to declare functions"
        return 0
    }

