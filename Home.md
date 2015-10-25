# 1dv608-Projekt
Projekt i PHP

##Vision
Projektet ska vara ett ganska simpelt sten sax påse spel. Till att börja med ska det att bara simpelt gå att köra mot datorn i tre eller fem rundor. 

Efter det så ska om tid finns implementeras andra svårighetsgrader där datorn inte längre bara slumpar vad de väljer utan kollar på chanser vad som väljs beroende på statistik som fåtts.

Om även detta gick att implementera snabbt så ska man kunna logga on och därmed se hur många man förlorat och hur många man vunnit.

##Krav
Först och främst ska man överhuvud taget kunna spela sten sax påse mot datorn utan några restriktioner. -> Klart

Efter det så ska man kunna spela försten till 3 och försten till 5.  -> klart

Sedan ska man kunna logga in där man kan se hur många vinster och hur många förluster man har. Denna funktionalitet tar jag från assignment 4 men ändrar hur det ser ut när man är inloggad och behöver även ändra databasen att innehålla mer information. -> klart

Om tid finns så ska man kunna:
- spela mot en smartare bot -> Klart(boten känner nu igen vissa mönster och kontrar dem korrekt. Går alltid lägga till så den ser fler och mer komplexa mönster om man vill)

##Manuella tester
 - Väljer man först till 3 eller 5 så ska detta visas på spelplanen
 - När man loggat in ser man vem man är inloggad som samt hur många vinster och förluster man har
 - Man ska kunna trycka på länken "play casual" för att köra med oändligt antal rundor.
Tester för extrakraven
 - Trycker man alla valen klockvis (sten->sax->påse->sten->sax->påse...) så ska datorn till slut kontra det.
 - Trycker man samma val hela tiden ska datorn kontra det.
 - Trycker man alternativt mellan två ska datorn kontra det.
 - Trycker man på alla tre men varannan gång väljer man alltid samma så ska datorn kontra det.