https://codeclimate.com/github/wakr/scheduler/code

# Mitä on testattu?

Kaikki sivuston päätoiminnallisuuden kannalta olevat oleelliset modelit sekä kontrollerit on testattu siltä osin, että ne kattavat niille asetetut toiminnalliset vaatimukset, jotta sivuston käytön aikana ei ilmenisi virhetilanteita. Testaus on ollut kokonaisuudessaan BDD-tyyppistä testausta.

# Mitä ei ole testattu?
Näkymiä ei ole suoraan testattu, vaan testaus on ollut enemmänkin exploratiivista testausta, jossa bugin löytyessä on kirjoitettu kontrolleri/modeli -tason testi. Tämän testin kautta on korjattu havaittu bugi esimerkiksi näkymässä. Myös "triviaalit" liitostaulu-tyyppiset mallit on jätetty pois testauksesta, koska niiden toiminnallisuus on ajateltu olevan niin yksinkertaista.

# Muuta
Jos ohjelma olisi yhtään isompi, olisi testauksen oltava laajempaa. Varsinkin näkymätestejä pitäisi lisätä ja ottaa mukaan myös liitostauluihin kohdistuvat testit. 
