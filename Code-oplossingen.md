# Handig voor e-mailvalidatie

Ik heb met behulp van regex een e-mailvalidatie-oplossing gemaakt voor een klant. Deze klant kreeg namelijk neppe donaties binnen door een te zwakke e-mailvalidatie (zo was er bijvoorbeeld een donatie gedaan met het e-mailadres e******@gmail.com). In dit project werden al andere validaties gedaan met regex, bijvoorbeeld voor het bedrag van de donatie.

Ik heb gekeken naar de bestaande setup, waarin pristine.addValidator wordt gebruikt in combinatie met een regex. Om de invoer beter te controleren, ben ik op zoek gegaan naar een strakkere regex. De nieuwe code die ik nu gebruik, biedt de volgende oplossingen:

* Geen spaties of vreemde tekens: Het e-mailadres mag geen spaties of gekke leestekens (zoals <, *, etc.) bevatten. Alleen letters, cijfers en specifiek toegestane tekens zoals _, %, + en - worden geaccepteerd.

* Strikte punt-regels: Punten zijn toegestaan voor het @-teken, maar het adres mag niet met een punt beginnen of eindigen, en mag ook geen twee punten direct achter elkaar bevatten.

* Ondersteuning voor (sub)domeinen: Het e-mailadres mag dubbele domeinen of subdomeinen bevatten (zoals @mail.bedrijf.nl).

* Verplichte domeinextensie: De domeinnaam moet eindigen op een punt gevolgd door minimaal twee letters (zoals .nl, .com of .org), wat voorkomt dat mensen onvolledige domeinen invullen.

Dit heb ik vervolgens toegevoegd aan mijn TypeScript/JavaScript-code, wat heeft geleid tot de volgende e-mailvalidator:

```
pristine.addValidator('email', function(value: any) {
    const regex = /^[a-zA-Z0-9_%+-]+(?:\.[a-zA-Z0-9_%+-]+)*@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*\.[a-zA-Z]{2,}$/;
    return FormValidationService.isOptional(this, value) || regex.test(value);
}, 'Vul een geldig e-mailadres in');
```

Daarnaast gebruiken we deze code in Twig om het invoerveld aan de logica te koppelen. Deze code stond er al, maar triggert nu onze verbeterde validator dankzij het data-pristine-email attribuut:

```
{% macro email(id, name, label, hint, required, placeholder, value, style, validators) %} 
    <input id="{{ id }}" name="{{ name }}" type="email" {# Vertelt de browser dat dit een email is #} 
           {% if required %}required{% endif %} 
           data-pristine-email {# Dit koppelt onze TS-validator aan dit veld #} 
    > 
{% endmacro %}
```



#  Ternary Operator

Voor een oud code probleem die ik heb opgelost met een if / ifelse heb ik dat na feedback aangepast naar een Ternary Operator. Dit is een functie die je kan gebruiken om simpele if / ifelse blokken die maar 1 ding checken aan te passen naar simpelere code.

### Oude code:

```
foreach ( $authors as $author_row ) {
            $author_post = null;

            if ( is_array($author_row) ) {
                $author_post = $author_row['author'] ?? null;
            } else if ( is_object($author_row) ) {
                $author_post = $author_row;
            }

            if ($author_post) {
                $author_schemas[] = self::get_person_schema($author_post);
            }
}
```

### Nieuwe code

```
foreach ($authors as $author_row) {
            $author_post = is_array($author_row) ? $author_row['author'] ?? null : $author_row;

            if ($author_post) {
                $author_schemas[] = self::get_person_schema($author_post);
            }
}
```