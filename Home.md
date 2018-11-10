## Welcome to the C_Utils wiki!
Main Targets 3 

**1** Handel any type of network request(Get/Post/...) in one place and and using only one Method ;P 


**2** Handel errors and exemptions and only notify view(activity/fragment/..) with handled result 


**3** Make it  Lifecycle-Aware Component


**------------on Progress----------------------------------------**

(1)

- handling requests is done using Generic Types <T/V/..>  
- successfully wrapped them Up inside cool interface 

**------------ Bugs ----------------------------------------**

(1)

* controlling view Components should be Done  using call_back and handled inside view or i could pass context of view
and handle it remotely 😭 
update 11/10  (fix❤)->using data binding i manged to set all logic inside  Obj extends Base Observable and control all aspect of view 
 
