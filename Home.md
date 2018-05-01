Welcome to the SEM2 wiki!
Vismaz trīs date-pickeri ar kodu un schreenshotu.

1. date-pickers:
   * uztaisīt kodu, shreenshotu,
   * ielikt githubā kodu, schreenshotu.
## "Date-picker" ar noklusētu sākuma datumu
Kods ar komentāriem, lai izveidotu prasīto "date-picker":

```javascript
<base href="https://raw-dot-custom-elements.appspot.com/vaadin/vaadin-date-picker/v3.0.0-beta3/vaadin-date-picker/">
<script src="../webcomponentsjs/webcomponents-lite.js"></script>
<link rel="import" href="vaadin-date-picker.html">
<vaadin-date-picker label="Event starts" initial-position="2018-06-01"> <!--Komponenta "vaadin-date-picker" iestatījumi ir sekojoši:
                                                                          1. Komponenta virsraksts ir "Event starts",
                                                                          2. Noklusētā sākuma pozīcija ir 2018. gada 1. jūnijs.-->
</vaadin-date-picker> <!--Izveidot iepriekš definēto "vaadin-date-picker" komponentu.-->

```
"Schreenshot" no izveidotā koda un "date-picker" izpildes:

<img width="1080" alt="date-picker1" src="https://user-images.githubusercontent.com/31922091/39468872-ea4b263e-4d3d-11e8-8935-73676f5d6cef.PNG">

## "Date-picker" ar noklusētu sākuma datumu
Nākamais