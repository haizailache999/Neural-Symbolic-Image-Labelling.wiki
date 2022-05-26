This is for FOIL:
# I. Basic knowledge 
    1.[inductive logic programming (wiki)](https://en.wikipedia.org/wiki/Inductive_logic_programming)
      [FOIL (wiki)](https://en.wikipedia.org/wiki/First-order_inductive_learner)
    2.[mathematical-logical-connectives](https://www.tutorialspoint.com/mathematical-logical-connectives)
      Help understanding (Av¬B) ≡ (B→A)     
![math1(1)](https://user-images.githubusercontent.com/90511158/169761833-e1f20668-c52b-4576-8997-9e656021d856.jpg) 
      
      The algorithm description is poor, just pseudocode.
    
    3. [A chinese version for FOIL](https://blog.csdn.net/weixin_45459356/article/details/116019830) This version is more detailed.
       (notice, example:Father(x,y) in this page means x is y's father, but for example in 1, it means the opposite way)
       An example to calculate FOIL_Gain: (Let's choose part3 Mother(z,y) to see how to get 0.32):
![1](https://user-images.githubusercontent.com/90511158/170017640-2a4e9afc-38c7-401c-b2f1-edd4f9ec82e2.jpg)

    4. Advantage and disadvantage for FOIL. Related link: https://zhuanlan.zhihu.com/p/74816820
       FOIL can be roughly regarded as a transition between propositional rule learning and inductive logic programming. Its top-down
       rule generation process cannot support nesting of functions and logical expressions, so its rule expression ability is still 
       inadequate.  However, it directly transforms the propositional rule learning process into first-order rule learning through 
       variable substitution, so it is more efficient than general inductive logic programming techniques.  

## II. Some related work.
    1. [Inductive Logic Programming](https://link.springer.com/content/pdf/10.1007/BF03037089.pdf)
       Section 1.3:some disadvantages for previous versions of inductive systems.
    2. [A very good paper for FOIL](https://link.springer.com/content/pdf/10.1007/BF00117105.pdf)
       Section 4 is about FOIL. Let's look at the example in 4.2:
       Want to get can-reach(X1,X2).
       First choose linked-to(x1,x2),
       Then choose linked-to(x1,x3): the - pairs of <2, >,<5, >,<8, > will be eliminated. (explanation: 2,5,8 are the end points and have no outputs, so  
       they cannot link to any other point).
       Then choose can-reach(x3,x2), then get the final result.
       Some explanation for 4.3: gain is negtive (or NA) if the new rules let positive literals less, and small if the new rules can only satify a few 
       couple of positive literals. So our purpose is to choose the max_gain, which means choose a best rule which can satify as much positive literals 
       as possible.
       
