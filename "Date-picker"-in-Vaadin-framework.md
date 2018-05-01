## 1. "Date-picker" ar noklusētu sākuma datumu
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
"Schreenshot" no izveidotā koda:

<img width="878" alt="capture" src="https://user-images.githubusercontent.com/31922091/39471025-a13caf56-4d49-11e8-8a2c-98442f3789df.PNG">

Nospiežot uz "date-picker" izvēlnes, pirmais datums, kas tiek piedāvāts, ir 2018. gada 1. jūnijs:

<img width="256" alt="cap" src="https://user-images.githubusercontent.com/31922091/39471097-fa581080-4d49-11e8-8348-906d268f67d8.PNG">



## 2. "Date-picker" ar nedēļu numerāciju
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
"Schreenshot" no izveidotā koda:

<img width="799" alt="capture1" src="https://user-images.githubusercontent.com/31922091/39471244-d10ea2f6-4d4a-11e8-8727-d570f1399bcd.PNG">

"Date-picker" izvēlnē tiek attēlota nedēļu numerācija:

<img width="257" alt="cap1" src="https://user-images.githubusercontent.com/31922091/39471297-1b02d418-4d4b-11e8-8cc8-92855f84f488.PNG">

## 3. "Date-picker" ar iespēju datus ievadīt manuāli (ar klaviatūru)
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

"Date-picker" izvēlnes lodziņā var ievadīt frāzes "5/13/2014", "today", "in 20 days", "three months from now", "last year", "in half a year", "next week Thursday". Dažās no tām:

<img width="242" alt="picker1" src="https://user-images.githubusercontent.com/31922091/39470627-669ffbb6-4d47-11e8-8aca-93b8da424b4d.PNG">

<img width="242" alt="picker2" src="https://user-images.githubusercontent.com/31922091/39470624-6651bc8a-4d47-11e8-9ad1-5a445d77649d.PNG">

<img width="242" alt="picker3" src="https://user-images.githubusercontent.com/31922091/39470625-66836668-4d47-11e8-935c-303a6abe6e6f.PNG">

