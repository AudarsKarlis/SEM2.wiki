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
Kods ar komentāriem, lai izveidotu prasīto "date-picker":

```javascript
<base href="https://raw-dot-custom-elements.appspot.com/vaadin/vaadin-date-picker/v3.0.0-beta3/vaadin-date-picker/">
<script src="../webcomponentsjs/webcomponents-lite.js"></script>
<link rel="import" href="vaadin-date-picker.html">
<vaadin-date-picker label="Event starts" id="weeks" show-week-numbers></vaadin-date-picker>
<script>
  window.addEventListener('WebComponentsReady', function() {
    // Async call needed here for IE11 compatibility.
    Polymer.Base.async(function() {
      var datepicker = document.querySelector('vaadin-date-picker#weeks');
      datepicker.set('i18n.firstDayOfWeek', 1);
    });
  });
</script>
```
"Schreenshot" no izveidotā koda un "date-picker" izpildes:

<img width="1080" alt="date-picker22" src="https://user-images.githubusercontent.com/31922091/39470310-95e37468-4d45-11e8-9aa3-c1f3b0f89ae5.PNG">


## "Date-picker" ar iespēju datus ievadīt manuāli (ar klaviatūru)
Kods ar komentāriem, lai izveidotu prasīto "date-picker":

```javascript
<base href="https://raw-dot-custom-elements.appspot.com/vaadin/vaadin-date-picker/v3.0.0-beta3/vaadin-date-picker/">
<script src="../webcomponentsjs/webcomponents-lite.js"></script>
<link rel="import" href="vaadin-date-picker.html">

<vaadin-date-picker label="Birthday" id="keyboard-input">
</vaadin-date-picker>
<script>
  window.addEventListener('WebComponentsReady', function() {
    // Async call needed here for IE11 compatibility.
    Polymer.Base.async(function() {
      var datepicker = document.querySelector('vaadin-date-picker#keyboard-input');
      datepicker.set('i18n.parseDate', function(dateString) {
        // See if we get exactly 1 match from the month names
        var matches = datepicker.i18n.monthNames.filter(function(monthName) {
          return monthName.toLowerCase().startsWith(dateString.trim().toLowerCase());
        });
        dateString = matches.length === 1 ? matches[0] : dateString;
        // Parse the date (using a 3rd party library)
        const date = Sugar.Date.create(dateString);
        return {
          day: date.getDate(),
          month: date.getMonth(),
          year: date.getFullYear()
        };
      });
    });
  });
</script>
```
"Schreenshot" no izveidotā koda:

<img width="780" alt="date-picker3" src="https://user-images.githubusercontent.com/31922091/39470458-8495d524-4d46-11e8-896d-b0a57db6126b.PNG">

"Date-picker" strādā šādi:

<img width="242" alt="picker1" src="https://user-images.githubusercontent.com/31922091/39470627-669ffbb6-4d47-11e8-8aca-93b8da424b4d.PNG">

<img width="242" alt="picker2" src="https://user-images.githubusercontent.com/31922091/39470624-6651bc8a-4d47-11e8-9ad1-5a445d77649d.PNG">

<img width="242" alt="picker3" src="https://user-images.githubusercontent.com/31922091/39470625-66836668-4d47-11e8-935c-303a6abe6e6f.PNG">

