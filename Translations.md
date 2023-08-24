Here you can find translations of the plugin‘s messages that you can paste into your `config.yml` in the `messages` section. The translations are updated to the latest plugin version and may be incompatible with old versions. The translations may contain language errors or be inaccurate. If you find mistakes or would like to contribute a language, please feel free to do so.

<details>
<summary>

## Norwegian Bokmål (Norsk bokmål) `nb`</summary>

```yml
command-usage: '<yellow>(!) Bruk:</yellow> <white>/<command> <arguments></white>'
errors:
  no-accounts: <red>(!) Du har ingen bankkontoer.</red>
  no-permission: <red>(!) Du har ikke tillatelse til å bruke denne kommandoen.</red>
  account-not-found: <red>(!) Konto ikke funnet.</red>
  unknown-command: <red>(!) Ukjent kommando. Prøv <click:suggest_command:/bank help><gray>/bank help</gray></click>.</red>
  max-accounts: <red>(!) Du kan ikke åpne mer enn <limit> <type> kontoer.</red>
  rename-personal: <red>(!) Du kan ikke gi nytt navn til personlige kontoer.</red>
  not-account-owner: <red>(!) Du er ikke eieren av denne kontoen.</red>
  frozen: <gold>(!) <account-type> konto <gray><account> (<account-id>)</gray> er frosset. Denne kontoen kan ikke starte eller motta transaksjoner.</gold>
  same-from-to: <red>(!) Fra- og til-kontoene må være forskjellige.</red>
  transfer-self-only: <red>(!) Du kan kun gjøre overføringer mellom dine egne kontoer.</red>
  transfer-other-only: <red>(!) Du kan ikke foreta en overføring mellom dine egne kontoer.</red>
  invalid-number: '<red>(!) Ugyldig nummer: <gray><number></gray></red>'
  negative-transfer: <red>(!) Beløpet som skal overføres må være større enn null.</red>
  insufficient-funds: <red>(!) Kontoen din har ikke nok midler. Du har <gray><balance-formatted></gray></red>
  closing-balance: <red>(!) Du kan ikke lukke en konto som har en saldo som ikke er null. Denne kontoen har <gray><balance-formatted></gray></red>
  closing-personal: <red>(!) Du kan ikke lukke din siste personlige konto.</red>
  player-only: <red>(!) Du må være en spiller for å bruke denne kommandoen.</red>
  player-not-found: <red>(!) Spiller ikke funnet.</red>
  instrument-requires-item: <red>(!) Du må ha <gray>x1 <material></gray> i inventaret for å lage et bankkort.</red>
  target-inventory-full: <red>(!) Inventaret til <gray><player></gray> er fullt.</red>
  block-too-far: <red>(!) Den målrettede blokken er for langt unna.</red>
  pos-already-exists: <red>(!) Det finnes allerede et salgssted på dette stedet.</red>
  pos-not-chest: <red>(!) Den målrettede blokken er ikke en kiste.</red>
  pos-empty: <red>(!) Kisten er tom. Salgsstedet er kansellert.</red>
  pos-invalid-card: <red>(!) Du trenger et gyldig bankkort for å bruke et utsalgssted..</red>
  pos-no-permission: <red>(!) Du har ikke tillatelse til å bruke et salgssted..</red>
  card-no-permission: <red>(!) Du kan ikke bruke bankkortet ditt her.</red>
  no-card: <red>(!) Du må ha bankkortet ditt for å bruke dette.</red>
  pos-items-changed: <red>(!) Gjenstandene i kisten har endret seg. Salgsstedet er kansellert.</red>
  pos-create-business-only: <red>(!) Du kan bare opprette et salgssted med en bedriftskonto.</red>
  disallowed-characters: <red>(!) Den angitte teksten inneholder ugyldige tegn: <gray><characters></gray></red>
balance: |-
  <green><account></green> <gray>(<account-type> konto)</gray>
  <green>Saldo:</green> <white><balance-formatted></white>
  <white><i>Eid av <account-owner></i></white>
  <i><gray><click:copy_to_clipboard:<account-id>><hover:show_text:'Klikk for å kopiere konto-ID'><account-id></hover></click></gray></i>
list-accounts:
  header: <green>Bank accounts</green>
  entry: <dark_gray>*</dark_gray> <gray><click:run_command:/bank balance <account-id>><hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray><account-id></gray><newline><gray>Klikk for å se'><account></hover></click><dark_gray>:</dark_gray> <white><balance-short></white></gray>
reload: <green>(!) Plugin-konfigurasjonen er lastet inn på nytt</green>
account-created: <green>(!) Vellykket opprettet <account-type> konto: <account></green><click:run_command:/bank balance <account-id>><gray>Klikk for å se</gray></click>
balance-set: <green>(!) Saldoen for <white><account></white> <gray>(<account-type>, <account-id>)</gray> ble vellykket satt til <white><balance-formatted></white></green>
name-set: <green>(!) Omdøpt konto <white><account></white>
account-deleted: <green>(!) Slettet konto <white><account></white>
confirm-transfer: |-
    <green><bold>BEKREFT OVERFØRING</bold></green>
    <green>Fra:</green> <white><from-account></white> <gray>(<from-account-type> konto til <from-account-owner>, <from-account-id>)</gray>
    <green>Til:</green> <white><to-account></white> <gray>(<to-account-type> konto til <to-account-owner>, <to-account-id>)</gray>
    <green>Bbeløp:</green> <white><amount-formatted></white>
    <green>Beskrivelse:</green> <white><description></white>
    
    <click:run_command:<confirm-command>><hover:show_text:'<green>Klikk for å bekrefte overføringen</green>'><green>[JEG BEKREFTER]</green></hover></click>
transfer-sent: <green>(!) Sendte <white><amount-formatted></white> fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> til <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover></green> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klikk for å kopiere transaksjons-ID'><gray>#<transaction-id></gray></hover></click>
transfer-received: <green>(!) Du har mottatt <white><amount-formatted></white> fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> på din <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> konto:</green> <white><description></white> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klikk for å kopiere transaksjons-ID'><gray>(#<transaction-id>)</gray></hover></click>
history:
  header: <green>Transaksjonshistorikk</green> <gray>(<hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Eiet av <account-owner></gray><newline><gray><account-id></gray>'><account></hover>)</gray>
  entry: <hover:show_text:'<full_date>'><gray>#<transaction-id></gray></hover> <#4ade80><amount-formatted></#4ade80> <white><hover:show_text:'<white><other-account></white><newline><gray><other-account-type></gray><newline><gray>Eiet av <other-account-owner></gray><newline><gray><other-account-id></gray>'><other-account></hover>: <description></white> <gray>(<instrument>)</gray>
  footer: <click:run_command:<cmd-prev>><hover:show_text:'<white>Forrige side</white>'><green>← Forrige</green></hover></click> <gray>Side <page>/<max-page></gray> <click:run_command:<cmd-next>><hover:show_text:'<white>Neste side</white>'><green>Neste →</green></hover></click>
  no-transactions: <gray>(!) Ingen transaksjoner å vise.</gray>
instrument-created: "<green>(!) Betalingsinstrumentet ble opprettet.</green>"
pos-created: "<green>(!) POS ble opprettet med pris <white><price-formatted></white> for mottak i konto <hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Eiet av <account-owner></gray><newline><gray><account-id></gray>'><white><account></white></hover>:</green> <gray><description></gray>"
pos-removed: "<gold>(!) POS-en ble fjernet.</gold>"
pos-purchase: "<green>(!) Kjøpet av <white><items-formatted></white> fra <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> for <white><amount-formatted></white> var vellykket. Betalingen ble gjort fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover>:</green> <gray><description></gray>"
pos-purchase-seller: "<green>(!) Solgte <white><items-formatted></white> til <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> for <white><amount-formatted></white> ved POS <gray><pos></gray>. Midlene er i konto <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <gray><description></gray>"
whois: |-
    <green>Konto</green> <white><account></white>
    <gray>Eiet av:</gray> <white><account-owner></white>
    <gray>Type:</gray> <white><account-type></white>
    <gray>ID: <click:copy_to_clipboard:<account-id>><hover:show_text:'<white>Kopier til utklippstavlen</white>'><white><account-id></white></hover></click></gray>
update-available: "<hover:show_text:'<white>Klikk for å se oppdatering</white><newline><gray> - Endringslogg og utgivelsesnotater<newline> - Nedlastingslenker'><click:open_url:https://modrinth.com/plugin/bankaccounts/version/<version>><dark_gray>[<green>BankAccounts</green>]</dark_gray> <white>En ny versjon <green><version></green> er tilgjengelig.</white><newline><gray>Vennligst oppdater for å få de siste feilrettelsene og funksjonene.</gray><newline> <green>> Klikk for å se oppdatering<green></click></hover>"
```
</details>