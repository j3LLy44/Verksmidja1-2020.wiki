# 1.
i: Þetta er 5V onboard power supply, sem verndar arduinoinn frá skemmdum.

ii: Pin 13 er tengdur við led peru á arduinoinu.

iii: digital hefur bara tvö gildi, ON eða OFF. Analog hefur fleiri gildi.

iv: PWN (Pulse Width Modulation) er þegar digital pinni er í rauninni kveikt og slökkt á mjög hratt og er notað til þess að herma eftir analog signali.


# 2.
i: Takkin gerir ekkert ef viðnámið er ekki tengt í jörð.

ii: Til þess að vera viss að það sé engin straumur að fara í gegnum takkan þegar hann er ekki virkur.

iii: Þetta er gert með því að breyta HIGH í LOW í if statementinu í línu 15.

# 3.
i: ADC er notað til þess að lesa analog gildi sem digital gildi (ON/OFF). Þetta þarf að gera af því ef 0V er OFF, og 5V er ON, hvað á forritið að gera þegar það eru 2.5V? 10 bit ADC þýðir að það eru 1024 gildi sem forritið getur lesið til þess að taka ákvarðanir um hvað þau þýða.

ii: Ef þú notfærir þér ADC ætti að vera í lægi að tengja digital skynjara við analog pinna.

# 4.
i: baud rate er hveru hratt það er hægt að færa upplýsingar í porti. 9600 baud þýðir að það er hægt að færa 9600 bits á sekúndu.

# 5.
i: Þetta er af því ADCinn er 10 bit (1023) en PWM er 8 bit (255)

# 6.
i: Þetta gerði ég með því að eyða reikningunum sem breyta cmí inches og línunni þar sem prentað er út gildið í inches. Inches er ekki notað neinstaðar í reikningunum og er eingöngu notað til þess að gera forritið lesanlegt fyrir fólk sem kann ekki á metric kerfið.

ii: Tími í míkrósekúndum sem það á að bíða eftir púlsinum.

# 7.
[Youtube Link](https://youtu.be/UNWLr6SbcsE)

![](https://github.com/j3LLy44/Verksmidja1-2020/blob/master/Annotation%202020-05-08%20223725.png)

i: duty cycle er brot af einu tímabili þar sem merki eða kerfi er virkt. Tíðnin er hverssu oft eitthvað gerist inn í kerfinu.

ii: Til þessa finna hertz á einhverju tekur'u hversu oft eitthvað gerðist á vissu tímabili (í sek) og deilir því með sekúndunum sem það tók.