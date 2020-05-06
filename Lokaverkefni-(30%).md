1. Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2 og svaraðu eftirfarandi spurningum (svör)

i) Það sem sínt er á myndinni er Onboard Power Supply sem hefur það hlutverk að vera straum breitir frá allt að 20V  yfit í niður í 5V

ii)Það sem er sérstakt við gagnapina 13 er að hann er teingdur við L LED í arduino og hveikir og slekur á L LED eftir því 
sem hann fær straum

iii)Munurinn er sá að analog pinarnir gétta lesið skilaboð frá skinjurum sem tölur á meðan að digtial géfur alltaf bara on of signaæ sem fer eftir hvort spenann sé há eða lág

iv)PWM pinar eru digtial pinar getta líkt eftir analog pinum meða því að kveikja og slökva á fullum straum til að skappa bylgju hreifingu af orku sem líkir eftir lægri straum


2. Pushbutton (Digital Input) í TinkerCad Projects

i)Peran logar stöðugt hvort sem þú ýttir á takkan eða ekki því þú ert búinn að búa til beina laið fyrir spenu í kringum takkan

ii)Því ef hann er ekki teingdur við G þá er stiðsa leiðinn í G beint í gégnuperuna og hunsar því takkan

iii)Það er gért með því að breita if (buttonState == HIGH) í   if (buttonState == LOW)

[linkur á tinkercad lausn fyrir part 2](https://www.tinkercad.com/things/hdxo790joOp)

[linkur á Youtube af byggðu lausninni fyrir part 2 (A)](https://youtu.be/Mns2lb9X4bY)

[linkur á Youtube af byggðu lausninni fyrir part 2 (B)](https://youtu.be/pZbDdxL2y-o)

[linkur á Youtube af simulation lausninni fyrir part 2](https://youtu.be/SMOV--6oIyk)

3. Potentiometer (Analog Input) í TinkerCad Projects

i)ADC er leið til að breita spennu í formi volta yfir í heiltölu gildi á bilinu 0-1023 með því að takka mældan spennu og deila með 1024 og géfa honum gildi eftir hversu of hámarks straumur tækis (5V í þessu tilfelli) deilt með 1024 geingur upp í (námundað að næstu heiltölu)

ii)Þar sem digital mælir hvor það sé líttil eða mikkil spenna á kerfinu og géfur true eða false gildi mundi það að teingja digital output við analog input géfa annað hvort hára tölur eða lágar tölur eftir stöðu digital out put sins en ekki neinar tölur fyrir miðju saklans

[linkur á tinkercad lausn fyrir part 3](https://www.tinkercad.com/things/2yKOCkPtD1h)

[linkur á Youtube af byggðu lausninni fyrir part 3](https://youtu.be/YMOJrkYtqjI)

[linkur á Youtube af simulation lausninni fyrir part 3](https://youtu.be/XjhSMp4q4sE)

4. Using the Serial Monitor í TinkerCad Projects

i) Serial.begin(9600) er hversu oft á sekúndu Arduino og tölfan sem hann er teingdur við sendir skilaboð á milli sín, nánar til tekið hversu mörg 0 og 1 í binery kóðum eru send á milli. Með því að hækka töluna aukum við hraðan sem þau reina að sinna samskiptum og minkum þann hraða með því að minka töluna

[linkur á tinkercad lausn fyrir part 4](https://www.tinkercad.com/things/kiETJelTaVA)

[linkur á Youtube af byggðu lausninni fyrir part 4 (A)](https://youtu.be/-TioiOOuObI)

[linkur á Youtube af byggðu lausninni fyrir part 4 (B)](https://youtu.be/9FoxfeyASto)

[linkur á Youtube af simulation lausninni fyrir part 4](https://youtu.be/Y6enxMqOwZs)


5. Photoresistor (Analog Input) í TinkerCad Projects 

i) Í map fallinu í dæminu eru 5 filkki, first er hvaðan inputið kemur, annað er hvað er lægsta input sem má búast við, þriðja er hvað er hægsta input sem má búast við, fjórða er hvað er lægsta output sem á að senda út og fimmta er hæðsta output sem á að senda út. Fallið aðlagar svo input tölurnar að output tölum á viðeignandi billi. Ástæðan fyrir 0-255 bilinu er að LED sem eru notaðar í þessu tilfelli hafa 256 stillingar frá núll verandi slögt og 255 alveg kveikt

[linkur á tinkercad lausn fyrir part 5](https://www.tinkercad.com/things/ftuTHde2sQA)

[linkur á Youtube af byggðu lausninni fyrir part 5 (A)](https://youtu.be/wrkPz7s63S0)

[linkur á Youtube af byggðu lausninni fyrir part 5 (B)](https://youtu.be/B6uNdz0E9Ic)

[linkur á Youtube af simulation lausninni fyrir part 5](https://youtu.be/O5D9DSaFcxY)


6. Ultrasonic Distance Sensor í TinkerCad Projects

i) Þar sem upprunalegi kóðinn vinur með cm sem gruninn að útreikningum þarf aðeins að breita kóðanum frá:

>{  
 // set threshold distance to activate LEDs  
distanceThreshold = 350;  
// measure the ping time in cm  
  cm = 0.01723 * readUltrasonicDistance(7, 6);  
  // convert to inches by dividing by 2.54  
  inches = (cm / 2.54);  
  Serial.print(cm);  
  Serial.print("cm, ");  
  Serial.print(inches);  
  Serial.println("in");  

í

> distanceThreshold = 350;  
  cm = 0.01723 * readUltrasonicDistance(7, 6);  
  Serial.println(cm);  
  Serial.print("cm");  


ii)timeout í þessu falli er hve margar millí sekíntur Arduinoinn bíður eftir að skinjarinn klára að senda inn gögnin og géfur gildið núll ef hann nær því ekki innan tíma

[linkur á tinkercad lausn fyrir part 6](https://www.tinkercad.com/things/4itH5JzdE3D)

[linkur á Youtube af byggðu lausninni fyrir part 6](https://youtu.be/4nWi4G0ITto)

[linkur á Youtube af simulation lausninni fyrir part 6](https://youtu.be/Uy_kXe-G2zY)


7. Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects

i)"duty cycle" er hlutfall tíma sem signall er í ganagi og teingist tíðni á þá vegu að það skapar sveiplur sem hægt er að mæla sem frequency með því að telja topa (signal í gangi) á fyrir fram áhveðnum tíma eins og einni sekúndu 

ii)Þar sem frequency er hve oft að hlutur gérist á tilteknum tíma eing og hve oft tölva senir út bitt á meðann forrit er í gangi og er hægt að breita því í herts með því að deila eða margfalda með mismuninum á tímanumnum í frequency og sekúndu til að fynna hve oft þaða gérðist á sekúndu

[linkur á tinkercad lausn fyrir part 7](https://www.tinkercad.com/things/0genZGkwjNR)

[linkur á Youtube af byggðu lausninni fyrir part 7](https://youtu.be/rt9eiic29Zc)

[linkur á Youtube af simulation lausninni fyrir part 7](https://youtu.be/s_um1ScxYx8)

