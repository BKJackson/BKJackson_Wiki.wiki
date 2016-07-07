### Bash Tutorials
[Learn Bash in Y Minutes](https://learnxinyminutes.com/docs/bash/)  


### Bash conditionals
To compare strings use: =, !=, <, >  
To compare integers: -eq, -ne, -lt, -gt, -le, -ge  
To compare expressions: !, -a, -o (not, and, or)  
Booleans: 0, 1, (>0 means error occurred)  
Compound expressions: &&, !!  

### Bash Flow Control
#### Bash if/then/else/fi structure
    if [ $Name != $USER ] && [ "$Age" -eq 15 ]
    then
        echo "Your name isn't your username"
    else
        echo "Your name is your username"
    fi

#### Bash case/in/esac (similar to switch in C++ and Java)
    case "$Variable" in
        #List patterns for the conditions you want to meet
        0) echo "There is a zero.";;
        1) echo "There is a one.";;
        *) echo "It is not null.";;  # Default case
    esac

### Bash Loops - Note: many ways to set up loop condition
#### Bash for/do/done loop
    # Traditional for loop
    for ((a=1; a <= 3; a++))
    do
        echo $a
    done

    # Loop over files - This will run the command 'cat' on file1 and file2
    for Variable in file1 file2
    do
        cat "$Variable"
    done

