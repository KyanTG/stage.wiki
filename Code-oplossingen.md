# Handig voor email validatie

Ik heb met behulp van regex een email validatie oplossing gemaakt voor een klant, deze klant kreeg namelijk donaties binnen die nep waren door slechte email validatie zo was er een donatie gedaan met de email e******@gmail.com. In dit project werden er ook al andere validaties gemaakt met regex zoals voor het bedrag van donatie.

Ik heb toen gekeken waar het mee werd gemaakt en hun gebruiken pristine.addValidator met daarin een regix, ik heb toen gekeken naar regix en kwam een stuk code tegen die de volgende oplossingen bieden:

* The email couldn't start or finish with a dot
* The email shouldn't contain spaces into the string
* The email shouldn't contain special chars (<:, *,ecc)
* The email could contain dots in the middle of mail address before the @
* The email could contain a double doman ( '.de.org' or similar rarity)

Ik heb toen gekeken naar welke code erbij stond en dat was dit:

/^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)+$/;

Dit heb ik vervolgens toegevoegd aan mijn code en daaruit is dit gekomen voor de email validatie

        pristine.addValidator('email', function(value: any) {
            const regex = /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-].{0,61}[a-zA-Z0-9])?)+$/;
            return FormValidationService.isOptional(this, value) || regex.test(value);
        }, 'Vul een geldig e-mailadres in', 1, true);

Daarbij wordt ook nog deze code gebruikt in twig om dit door te linken, deze code stond er al maar de validator heb ik gemaakt:

   {% macro email(id, name, label, hint, required, placeholder, value, style, validators) %}
        <input id="{{ id }}"
               name="{{ name }}"
               type="email"             {# Vertelt de browser dat dit een email is #}
               {% if required %}required{% endif %}
               data-pristine-email       {# Dit koppelt onze TS-validator aan dit veld #}
        >
   {% endmacro %}