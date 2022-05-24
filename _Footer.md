This is for FOIL:
# I. Basic knowledge 
    1.[mathematical-logical-connectives](https://www.tutorialspoint.com/mathematical-logical-connectives)
      Help understanding (Av¬B) ≡ (B→A)     
![math1(1)](https://user-images.githubusercontent.com/90511158/169761833-e1f20668-c52b-4576-8997-9e656021d856.jpg) 
      
      The algorithm description is poor, just pseudocode.
    
    2. [A chinese version for FOIL](https://blog.csdn.net/weixin_45459356/article/details/116019830) This version is more detailed.
       (notice, example:Father(x,y) in this page means x is y's father, but for example in 1, it means the opposite way)
       An example to calculate FOIL_Gain: (Let's choose part3 Mother(z,y) to see how to get 0.32):
![1](https://user-images.githubusercontent.com/90511158/170017640-2a4e9afc-38c7-401c-b2f1-edd4f9ec82e2.jpg)

    3. Advantage and disadvantage for FOIL. Related link: https://zhuanlan.zhihu.com/p/74816820
       FOIL can be roughly regarded as a transition between propositional rule learning and inductive logic programming. Its top-down
       rule generation process cannot support nesting of functions and logical expressions, so its rule expression ability is still 
       inadequate.  However, it directly transforms the propositional rule learning process into first-order rule learning through 
       variable substitution, so it is more efficient than general inductive logic programming techniques.  

## II. Some related work.
