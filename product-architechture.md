




## OBJECTIVES

1)show valid time


2)cost


3)portability


4)automatic


5)availability of materials


## ASSIGNING WEIGHTS TO THE OBJECTIVES



|SL.no|OBJECTIVES|WEIGHTAGE|
|--|--|--|
|1|SHOW VALID TIME|8|
|2|COST|7|
|3|PORTABILITY|5|
|4|AUTOMATIC|6|
|5|AVAILABILITY OF MATERIALS|5|












## Pugh chart


|OBJECTIVES|LINEAR CLOCK|PLOT-CLOCK|ELECTRO-MECHANICAL CLOCK|SPLIT-FLAP CLOCK|
|--|--|--|--|--|
|SHOW VALID TIME(8)|++|+|DATUM|+|
|COST(7)|++|+|DATUM|+|
|PORTABILITY(5)|+++|++|DATUM|+|
|AUTOMATIC(6)|++|++|DATUM|+|
|AVAILABILITY OF MATERIALS(5)|++|+|DATUM|+|
|SCORE(+)|67|42|0|29|
|SCORE(-)|0|0|0|0|
|TOTAL|67|42|0|29|

### The best selected idea is LINEAR MECHANICAL CLOCK
![img](https://raw.githubusercontent.com/D-Division-2019-2020-Odd/Repo-08/master/linear%202.jpg)

## Function tree for selected design

![img](![img](https://raw.githubusercontent.com/D-Division-2019-2020-Odd/Repo-08/master/f%20tree.JPG))

## JUSTIFICATIONS

## DESIGN IDEA 1(linear clock)


|OBJECTIVES|SCORE GIVEN|JUSTIFICATION|
|--|--|--|
|SHOW VALID TIME|16|comparatively,due to simplified programming it shows valid time even due to presence of limit and momentary switches accuracy in time can be expected|
|COST|14|the materials used are light and small in size also not much parts are required compared to other designs|
| PORTABILITY|15|as above mentioned since the parts used are light,small and also few in number portability is easier compared to other designs|
|AUTOMATIC |12|since the clock is based on usage of arduino,once the programming is done it will show time automatically since the programming is easier compared to other design so it gains more points when compared to others|
|AVAILABILITY OF MATERIALS|10|since the parts used are commonly heard nowadays ,compared to other designs the patrs can be easily available in the market|



## DESIGN IDEA 2(plot clock)


|OBJECTIVES|SCORES GIVEN|JUSTIFICATIONS|
|--|--|--|
|SHOW VALID TIME|8|compared to linear clock,programming in plot clock is little complicated and also to write numbers like 0 it is tough|
|COST|7|the cost of materials used in plot clock is near to linear clock but comparatively in plot clock cost is little more |
|PORTABILITY|10|again the materials are light in weight and easily available in market but compared to linear clock ,parts used in linear clock can be achieved easily|
|AUTOMATIC|12|plot clock is also automatic once the particular programming is done exactly like in linear clock so same score is given|
|AVAILABILITY OF MATERIALS|5|materials used in used are easily available in market but compared to linear clock parts are little complicated|




##  DESIGN IDEA 3(electro-mechanical clock)

|OBJECTIVES|SCORE GIVEN|JUSTIFICATION|
|--|--|--|
|SHOW VALID TIME|0|in electromechanical clock displaying of time is complicated comparatively due to presence of hand and complicated mechanism|
|COST|0| the materials or parts used are very complicated and huge in size therefore cost is high|
|PORTABILITY|0|since the parts are  very huge and complicated it is very difficult transport|
|AUTOMATIC|0|it is automatic but it is very difficult to handle due to complicated mechanism and very bulky in nature|
|AVAILABILITY OF MATERIALS|0|Since due to complicated mechanism the parts used also are very complex hence its availability in market is difficult|


## DESIGN IDEA 4 (split-flap clock)

|OBJECTIVES|SCORE GIVEN|JUSTIFICATIONS|
|--|--|--|
|SHOW VALID TIME|8|display of time is very clear but mechanism involved in it is complex comparatively|
|COST|7|the parts used are complicated when compared to others|
|PORTABILITY|6|parts are normal in size but when compared parts of other designs are more easy |
|AUTOMATIC|5|It is automatic but the resetting of time band is complex|
|AVAILABILITY OF MATERIALS|6|the materials used are complicated when  compared to other designs| 



![img](https://raw.githubusercontent.com/D-Division-2019-2020-Odd/Repo-08/master/asubs.JPG)




## SUBSYSTEM INTERACTION


## SUBSYSTEM 1:INDICATION OF MINUTES


|-|Subsystem 2|subsystem 3|
|--|--|--|
|energy interaction|1|1|
|data interaction|1|1|
|material interaction|0|0|
|spatial interaction|0|0|


## EXPLANATION:
There will be exchange of energy i.e electrical energy is converted into mechanical energy(movement)
there will be exchange of data i.e since we are using arduino it sends signals to limit and momentary switch 
there will be any material interaction and no spatial interaction since there is no common geometrical design,constraint
 and degree of freedom 


## SUBSYSTEM 2 :INDICATION OF HOURS

|-|subsystem 1|sub system 3|
|--|--|--|
|energy interaction|1|1|
|data interaction|1|1|
|material interaction|0|0|
|spatial interaction|0|0|


## EXPLANATION:
there will be exchange of energy i.e mechanical movements.there will be exchange of data commands with arduino There will be no material interaction since no exchange of material takes place



## SUBSYSTEM 3:RESETTING  OF TIME

|-|subsystem 1|subsystem 2|
|--|--|--|
|energy interaction|1|1|
|data interaction|1|1|
|material interaction|0|0|
|spatial interaction|0|0|

## EXPLANATION:
all these three subsystem are interdependent on each other . for example limit switch and momentary switch dependent on each other in two different  sub system one stops the bar at desired time where as another enables the time bar to move forward after completion of particular time
Component hirarchey
1.Limit switch 
2.Momentary switch
3.Servomotors
4.stepper motors
5.bars or slides
6.arduino
7.wiers



