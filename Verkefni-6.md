# Verkefni 6

# 6.1

1.
i: Skrefmótorar snúast í skrefum (steps) eftir því hvernig rafmagni er skipt á milli coilana.

ii: Servo motorar eru stjornaðir af microcontroller, snúningur þeirra er oft takmarkaður en mun nákvæmari en DC motorar.

iii: Áttin sem DC motor snýr fer eftir hvoru megin rafmagnið kemur í gegn.

iv: Transistor tekur lítið afl og magnar það upp.

v: Í NPN transistor er átt straumsins stjórnað með afli sem flæðir inn í "baseið" en í PNP transistor er því stjórnað með afli sem flæðir út úr "baseinu"

2.
[Linkur í Tinkercad lesson 13](https://www.tinkercad.com/things/emxYuDQ7s6y)

3.
i: PWM er notað fyrir motora af þvi það er hægt að minnka og auka aflið auðveldlega með kóða.

ii: Það þarf að nota transistor af því ef við tengdum DC motorinn beint við arduinoinn myndi það líklega skemma arduinoinn. Díóðan verndar arduinoinn líka með því að stoppa allt rafmagn sem fer í vitlausa átt. Viðnámið er síðan notað til þess að takmarka aflið sem fer í gegnum transistorinn.

4. 
![](https://github.com/j3LLy44/Verksmidja1-2020/blob/master/Verkefni6/DC.jpg)
# 6.2

2.
i: [Tinkercad Linkur fyrir Lesson 14](https://www.tinkercad.com/things/7btepW13PB7)

ii: Verklegt: ![](https://github.com/j3LLy44/Verksmidja1-2020/blob/master/Verkefni6/Servo.PNG)

3.
i: Þéttarinn virkar sem rafgeymir fyrir mótorinn til að nota, þannig að þegar hann ræsir sig tekur hann hleðslu frá þéttinum.

ii: Rafhlaða geymir raforku í formi efnaorku en þétti geymir raforku á segulsviði.

iii:
* a) **Hefðbundinn DC motor:** Góður í hluti sem þurfa að hreyfast hratt, eins og dekk á leikfangabíl.
* b) **Skrefmótor:** Góður í nákvæmumum hreyfingum og hröðum, t.d. 3d prenturum.
* c) **Stýrimótor:** Eins og skrefmótorar en eru oftast takmarkaðir í snúningi, mikið notaðir í alls kyns róbotum.