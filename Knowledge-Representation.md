#### Logic requirements for knowledge representation  
It should be  
* expressive
* concise  
* unambiguous  
* independent of context and  
* it should have an inference procedure  

Our choice of language tends to lead to two important commitments  
* Ontological commitments: what does the world consist of?  
* Epistemological commitments: what are the allowable states of knowledge?   

[Source](https://www.cl.cam.ac.uk/teaching/0910/ArtIntII/notes1-10-small.pdf)  

#### Situation Calculus  
Situation calculus uses a function:  

    Result(action, situation)   

to denote the new situation arising as a result of performing the specified action in the specified situation. 

    Result(Grab, S1) = S2  
    Result(Turn(left), S2) = S3
    Result(Shoot, S3) = S4 
    Result(Forward, S4) = S5 

#### Effects of actions  
Given that an action results in a new situation, we then specify the properties of the new situation.  

**effect axioms** - describe the way the world changes  
**frame axioms** - describe the way the world stays the same  




#### Resources   
[Symbolic Knowledge Representation](https://www.cl.cam.ac.uk/teaching/0910/ArtIntII/notes1-10-small.pdf) - Lecture notes, Sean Holden, U. Cambridge  

  