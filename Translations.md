> [!WARNING]
> These translations are outdated. We have planned a better way to handle translations. See [#76](https://github.com/cloudnode-pro/BankAccounts/issues/76).

Here you can find translations of the plugin‘s messages that you can paste into your `config.yml` in the `messages` section. The translations are updated to the latest plugin version and may be incompatible with old versions. The translations may contain language errors or be inaccurate. If you find mistakes or would like to contribute a language, please feel free to do so.

The languages are listed in alphabetical order.

<details>
<summary>

## Bulgarian (Български) `bg`</summary>

```yaml
command-usage: "<yellow>(!) Употреба:</yellow> <white>/<command> <arguments></white>"
types:
    0: Лична
    1: Бизнес
errors:
    no-accounts: "<red>(!) Нямате банкови сметки.</red>"
    no-permission: "<red>(!) Нямате право да използвате тази команда.</red>"
    account-not-found: "<red>(!) Сметката не е намерена.</red>"
    unknown-command: "<red>(!) Непозната команда. Опитайте <click:suggest_command:/bank help><gray>/bank help</gray></click>.</red>"
    max-accounts: "<red>(!) Не може да отворите повече от <limit> сметки тип <type>.</red>"
    rename-personal: "<red>(!) Не можете да преименувате лични сметки.</red>"
    not-account-owner: "<red>(!) Вие не сте собственик на тази сметка.</red>"
    frozen: "<gold>(!) Сметката от тип <account-type> <gray><account> (<account-id>)</gray> е замразена. Тази сметка не може да изпраща или получава средства.</gold>"
    same-from-to: "<red>(!) Отправната и целевата сметки трябва да са различни.</red>"
    transfer-self-only: "<red>(!) Можете да извършвате преводи само между собствените си сметки.</red>"
    transfer-other-only: "<red>(!) Не можете да извършвате преводи между собствените си сметки.</red>"
    invalid-number: "<red>(!) Невалидно число: <gray><number></gray></red>"
    negative-transfer: "<red>(!) Сумата за превод трябва да бъде по-голяма от нула.</red>"
    insufficient-funds: "<red>(!) Вашата сметка няма достатъчно средства. Имате <gray><balance-formatted></gray></red>"
    closing-balance: "<red>(!) Не можете да затворите сметка с ненулев баланс. Тази сметка има баланс <gray><balance-formatted></gray></red>"
    closing-personal: "<red>(!) Не можете да затворите последната си лична сметка.</red>"
    player-only: "<red>(!) Трябва да сте играч, за да използвате тази команда.</red>"
    player-not-found: "<red>(!) Играчът не е намерен.</red>"
    instrument-requires-item: "<red>(!) Трябва да имате <gray>x1 <material></gray> в инвентара си, за да създадете банкова карта.</red>"
    target-inventory-full: "<red>(!) Инвентарът на <gray><player></gray> е пълен.</red>"
    block-too-far: "<red>(!) Избраният блок е твърде далече.</red>"
    pos-already-exists: "<red>(!) Вече съществува точка за продажба на тази позиция.</red>"
    pos-not-chest: "<red>(!) Избраният блок не е сандък.</red>"
    pos-empty: "<red>(!) Сандъкът е празен. Точката за продажба е отменена.</red>"
    pos-invalid-card: "<red>(!) За да използвате точка за продажба, трябва да имате валидна банкова карта.</red>"
    pos-no-permission: "<red>(!) Нямате право да използвате точка за продажба.</red>"
    card-no-permission: "<red>(!) Не можете да използвате картата си тук.</red>"
    no-card: "<red>(!) Трябва да държите банковата си карта, за да използвате това.</red>"
    pos-items-changed: "<red>(!) Предметите в сандъка бяха променени. Точката за продажба е отменена.</red>"
    pos-create-business-only: "<red>(!) Можете да създавате точки за продажба само с бизнес сметка.</red>"
    disallowed-characters: "<red>(!) Подаденият текст съдържа недопустими символи: <gray><characters></gray></red>"
balance: |-
    <green><account></green> <gray>(сметка от тип <account-type>)</gray>
    <green>Баланс:</green> <white><balance-formatted></white>
    <white><i>Собственик: <account-owner></i></white>
    <i><gray><click:copy_to_clipboard:<account-id>><hover:show_text:'Копиране на идентификатора на сметката'><account-id></hover></click></gray></i>
list-accounts:
    header: "<green>Банкови сметки</green>"
    entry: "<dark_gray>*</dark_gray> <gray><click:run_command:/bank balance <account-id>><hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray><account-id></gray><newline><gray>Кликнете за преглед'><account></hover></click><dark_gray>:</dark_gray> <white><balance-short></white></gray>"
reload: "<green>(!) Конфигурацията на плъгина е презаредена</green>"
account-created: "<green>(!) Успешно създадена <account-type> сметка: <account></green> <click:run_command:/bank balance <account-id>><gray>Кликнете за преглед</gray></click>"
balance-set: "<green>(!) Успешно зададен балансът на <white><account></white> <gray>(<account-type>, <account-id>)</gray> на <white><balance-formatted></white></green>"
name-set: "<green>(!) Успешно преименувана сметка: <white><account></white>"
account-deleted: "<green>(!) Успешно изтрита сметка: <white><account></white>"
confirm-transfer: |-
    <green><bold>ПОТВЪРЖДЕНИЕ НА ПРЕВОД</bold></green>
    <green>От:</green> <white><from-account></white> <gray>(<from-account-type> сметка на <from-account-owner>, <from-account-id>)</gray>
    <green>До:</green> <white><to-account></white> <gray>(<to-account-type> сметка на <to-account-owner>, <to-account-id>)</gray>
    <green>Сума:</green> <white><amount-formatted></white>
    <green>Описание:</green> <white><description></white>
    
    <click:run_command:<confirm-command>><hover:show_text:'<green>Кликнете, за да потвърдите превода</green>'><green>[ПОТВЪРЖДАВАМ]</green></hover></click>
transfer-sent: <green>(!) Успешно изпратихте <white><amount-formatted></white> от <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Собственик: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> до <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Собственик: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover></green> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Кликнете, за да копирате идентификатора на транзакцията'><gray>#<transaction-id></gray></hover></click>
transfer-received: <green>(!) Получихте <white><amount-formatted></white> от <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Собственик: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> на вашата <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Собственик: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> сметка:</green> <white><description></white> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Кликнете, за да копирате идентификатора на транзакцията'><gray>(#<transaction-id>)</gray></hover></click>
history:
    header: "<green>История на транзакциите</green> <gray>(<hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Собственик: <account-owner></gray><newline><gray><account-id></gray>'><account></hover>)</gray>"
    entry: "<hover:show_text:'<full_date>'><gray>#<transaction-id></gray></hover> <#4ade80><amount-formatted></#4ade80> <white><hover:show_text:'<white><other-account></white><newline><gray><other-account-type></gray><newline><gray>Собственик: <other-account-owner></gray><newline><gray><other-account-id></gray>'><other-account></hover>: <description></white> <gray>(<instrument>)</gray>"
    footer: "<click:run_command:<cmd-prev>><hover:show_text:'<white>Предходна страница</white>'><green>← Предишна</green></hover></click> <gray>Страница <page>/<max-page></gray> <click:run_command:<cmd-next>><hover:show_text:'<white>Следваща страница</white>'><green>Следваща →</green></hover></click></hover></click>"
    no-transactions: "<gray>(!) Няма налични транзакции.</gray>"
instrument-created: "<green>(!) Успешно създаден платежен инструмент.</green>"
pos-created: "<green>(!) Успешно създадена точка за продажба с цена <white><price-formatted></white> за получаване в сметка <hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Собственик: <account-owner></gray><newline><gray><account-id></gray>'><white><account></white></hover>:</green> <gray><description></gray>"
pos-removed: "<gold>(!) Точката за продажба е премахната.</gold>"
pos-purchase: "<green>(!) Успешно закупени <white><items-formatted></white> предмета от <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Собственик: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> за <white><amount-formatted></white>. Плащането е направено от <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Собственик: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover>:</green> <gray><description></gray>"
pos-purchase-seller: "<green>(!) Продадени са <white><items-formatted></white> предмета на <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Собственик: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> за <white><amount-formatted></white> на точка за продажба <gray><pos></gray>. Средствата са в сметка <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Собственик: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <gray><description></gray>"
whois: |-
    <green>Сметка</green> <white><account></white>
    <gray>Собственик:</gray> <white><account-owner></white>
    <gray>Тип:</gray> <white><account-type></white>
    <gray>ID: <click:copy_to_clipboard:<account-id>><hover:show_text:'<white>Копиране на идентификатора</white>'><white><account-id></white></hover></click></gray>
update-available: "<hover:show_text:'<white>Кликнете, за да видите обновлението</white><newline><gray> - Промени и бележки към версията<newline> - Връзки за изтегляне'><click:open_url:https://modrinth.com/plugin/bankaccounts/version/<version>><dark_gray>[<green>BankAccounts</green>]</dark_gray> <white>Налична е нова версия <green><version></green>.</white><newline><gray>Моля, обновете плъгина, за да получите последните поправки на бъгове и нови функции.</gray><newline> <green>> Кликнете, за да видите обновлението<green></click></hover>"
```
</details>

<details>
<summary>

## German (Deutsch) `de`</summary>

```yaml
command-usage: "<yellow>(!) Verwendung:</yellow> <white>/<command> <arguments></white>"
types:
    0: Privat
    1: Geschäfts
errors:
    no-accounts: "<red>(!) Du hast keine Bankkonten.</red>"
    no-permission: "<red>(!) Du hast keine Berechtigung, diesen Befehl zu verwenden.</red>"
    account-not-found: "<red>(!) Konto nicht gefunden.</red>"
    unknown-command: "<red>(!) Unbekannter Befehl. Versuche <click:suggest_command:/bank help><gray>/bank help</gray></click>.</red>"
    max-accounts: "<red>(!) Du kannst nicht mehr als <limit> <type>konten eröffnen.</red>"
    rename-personal: "<red>(!) Du kannst persönliche Konten nicht umbenennen.</red>"
    not-account-owner: "<red>(!) Du bist nicht der Eigentümer dieses Kontos.</red>"
    frozen: "<gold>(!) Das <account-type>konto <gray><account> (<account-id>)</gray> ist eingefroren. Überweisungen von oder zu diesem Konto sind nicht möglich.</gold>"
    same-from-to: "<red>(!) Die Von- und Bis-Konten müssen unterschiedlich sein.</red>"
    transfer-self-only: "<red>(!) Du kannst nur zwischen deinen eigenen Konten überweisen.</red>"
    transfer-other-only: "<red>(!) Du kannst keine Überweisungen zwischen deinen eigenen Konten durchführen.</red>"
    invalid-number: "<red>(!) Ungültige Nummer: <gray><number></gray></red>"
    negative-transfer: "<red>(!) Der Betrag für die Überweisung muss größer als null sein.</red>"
    insufficient-funds: "<red>(!) Dein Konto hat nicht genügend Guthaben. Du hast <gray><balance-formatted></gray></red>"
    closing-balance: "<red>(!) Du kannst ein Konto mit einem nicht-nullen Guthaben nicht schließen. Dieses Konto hat <gray><balance-formatted></gray></red>"
    closing-personal: "<red>(!) Du kannst dein letztes persönliches Konto nicht schließen.</red>"
    player-only: "<red>(!) Du musst ein Spieler sein, um diesen Befehl zu verwenden.</red>"
    player-not-found: "<red>(!) Spieler nicht gefunden.</red>"
    instrument-requires-item: "<red>(!) Du musst <gray>x1 <material></gray> in deinem Inventar haben, um eine Bankkarte zu erstellen.</red>"
    target-inventory-full: "<red>(!) Das Inventar von <gray><player></gray> ist voll.</red>"
    block-too-far: "<red>(!) Der ausgewählte Block ist zu weit entfernt.</red>"
    pos-already-exists: "<red>(!) An dieser Stelle existiert bereits ein POS.</red>"
    pos-not-chest: "<red>(!) Der ausgewählte Block ist keine Truhe.</red>"
    pos-empty: "<red>(!) Die Truhe ist leer. POS abgebrochen.</red>"
    pos-invalid-card: "<red>(!) Du benötigst eine gültige Bankkarte, um POS zu verwenden.</red>"
    pos-no-permission: "<red>(!) Du hast keine Berechtigung, POS zu verwenden.</red>"
    card-no-permission: "<red>(!) Du kannst deine Karte hier nicht verwenden.</red>"
    no-card: "<red>(!) Du musst deine Bankkarte halten, um dies zu verwenden.</red>"
    pos-items-changed: "<red>(!) Die Gegenstände in der Truhe haben sich geändert. POS abgebrochen.</red>"
    pos-create-business-only: "<red>(!) Du kannst nur mit einem Geschäftskonto ein POS erstellen.</red>"
    disallowed-characters: "<red>(!) Der eingegebene Text enthält unzulässige Zeichen: <gray><characters></gray></red>"
balance: |-
    <green><account></green> <gray>(<account-type>konto)</gray>
    <green>Guthaben:</green> <white><balance-formatted></white>
    <white><i>Im Besitz von <account-owner></i></white>
    <i><gray><click:copy_to_clipboard:<account-id>><hover:show_text:'Klicke, um die Kontonummer zu kopieren'><account-id></hover></click></gray></i>
list-accounts:
    header: "<green>Bankkonten</green>"
    entry: "<dark_gray>*</dark_gray> <gray><click:run_command:/bank balance <account-id>><hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray><account-id></gray><newline><gray>Klicke, um anzuzeigen'></hover></click><dark_gray>:</dark_gray> <white><balance-short></white></gray>"
reload: "<green>(!) Plugin-Konfiguration neu geladen</green>"
account-created: "<green>(!) <account-type>konto erfolgreich erstellt: <account></green> <click:run_command:/bank balance <account-id>><gray>Klicke, um anzuzeigen</gray></click>"
balance-set: "<green>(!) Guthaben von <white><account></white> <gray>(<account-type>konto, <account-id>)</gray> erfolgreich auf <white><balance-formatted></white> gesetzt</green>"
name-set: "<green>(!) Konto erfolgreich umbenannt: <white><account></white>"
account-deleted: "<green>(!) Konto erfolgreich gelöscht: <white><account></white>"
confirm-transfer: |-
    <green><bold>ÜBERWEISUNG BESTÄTIGEN</bold></green>
    <green>Von:</green> <white><from-account></white> <gray>(<from-account-type>konto von <from-account-owner>, <from-account-id>)</gray>
    <green>Zu:</green> <white><to-account></white> <gray>(<to-account-type>konto von <to-account-owner>, <to-account-id>)</gray>
    <green>Betrag:</green> <white><amount-formatted></white>
    <green>Beschreibung:</green> <white><description></white>
    
    <click:run_command:<confirm-command>><hover:show_text:'<green>Klicke, um die Überweisung zu bestätigen</green>'><green>[ICH BESTÄTIGE]</green></hover></click>
transfer-sent: <green>(!) Erfolgreich <white><amount-formatted></white> von <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto<dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Im Besitz von <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> nach <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto</gray><newline><gray>Im Besitz von <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover></green> überwiesen <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klicke, um die Transaktionsnummer zu kopieren'><gray>#<transaction-id></gray></hover></click>
transfer-received: <green>(!) Du hast <white><amount-formatted></white> von <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto</gray><newline><gray>Im Besitz von <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> in dein <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto<dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Im Besitz von <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> Konto erhalten:</green> <white><description></white> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klicke, um die Transaktionsnummer zu kopieren'><gray>(#<transaction-id>)</gray></hover></click>
history:
    header: "<green>Transaktionshistorie</green> <gray>(<hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Im Besitz von <account-owner></gray><newline><gray><account-id></gray>'><account></hover>)</gray>"
    entry: "<hover:show_text:'<full_date>'><gray>#<transaction-id></gray></hover> <#4ade80><amount-formatted></#4ade80> <white><hover:show_text:'<white><other-account></white><newline><gray><other-account-type>konto</gray><newline><gray>Im Besitz von <other-account-owner></gray><newline><gray><other-account-id></gray>'><other-account></hover>: <description></white> <gray>(<instrument>)</gray>"
    footer: "<click:run_command:<cmd-prev>><hover:show_text:'<white>Vorherige Seite</white>'><green>← Vorherige</green></hover></click> <gray>Seite <page>/<max-page></gray> <click:run_command:<cmd-next>><hover:show_text:'<white>Nächste Seite</white>'><green>Nächste →</green></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click></hover></click>"
    no-transactions: "<gray>(!) Keine Transaktionen vorhanden.</gray>"
instrument-created: "<green>(!) Zahlungsinstrument erfolgreich erstellt.</green>"
pos-created: "<green>(!) POS erfolgreich erstellt mit Preis <white><price-formatted></white> zur Gutschrift auf Konto <hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Im Besitz von <account-owner></gray><newline><gray><account-id></gray>'><white><account></white></hover>:</green> <gray><description></gray>"
pos-removed: "<gold>(!) POS entfernt.</gold>"
pos-purchase: "<green>(!) Erfolgreich <white><items-formatted></white> von <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto</gray><newline><gray>Im Besitz von <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> für <white><amount-formatted></white> gekauft. Bezahlung erfolgte von <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto<dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Im Besitz von <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover>:</green> <gray><description></gray>"
pos-purchase-seller: "<green>(!) Erfolgreich <white><items-formatted></white> an <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto</gray><newline><gray>Im Besitz von <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> verkauft für <white><amount-formatted></white> am POS <gray><pos></gray>. Der Betrag ist auf Konto <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto<dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Im Besitz von <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <gray><description></gray>"
whois: |-
    <green>Konto</green> <white><account></white>
    <gray>Im Besitz von:</gray> <white><account-owner></white>
    <gray>Typ:</gray> <white><account-type>konto</white>
    <gray>ID: <click:copy_to_clipboard:<account-id>><hover:show_text:'<white>In die Zwischenablage kopieren</white>'><white><account-id></white></hover></click></gray>
update-available: "<hover:show_text:'<white>Klicke, um das Update anzuzeigen</white><newline><gray> - Änderungsprotokoll & Versionshinweise<newline> - Download-Links'><click:open_url:https://modrinth.com/plugin/bankaccounts/version/<version>><dark_gray>[<green>BankAccounts</green>]</dark_gray> <white>Eine neue Version <green><version></green> wurde veröffentlicht.</white><newline><gray>Bitte aktualisiere, um die neuesten Fehlerbehebungen und Funktionen zu erhalten.</gray><newline> <green>> Klicke, um das Update anzuzeigen<green></click></hover>"
```
</details>

<details>
<summary>

## Norwegian Bokmål (Norsk bokmål) `nb`</summary>

```yml
command-usage: '<yellow>(!) Bruk:</yellow> <white>/<command> <arguments></white>'
types:
    0: Privat
    1: Bedrifts
errors:
  no-accounts: <red>(!) Du har ingen bankkontoer.</red>
  no-permission: <red>(!) Du har ikke tillatelse til å bruke denne kommandoen.</red>
  account-not-found: <red>(!) Konto ikke funnet.</red>
  unknown-command: <red>(!) Ukjent kommando. Prøv <click:suggest_command:/bank help><gray>/bank help</gray></click>.</red>
  max-accounts: <red>(!) Du kan ikke åpne mer enn <limit> <type>kontoer.</red>
  rename-personal: <red>(!) Du kan ikke gi nytt navn til personlige kontoer.</red>
  not-account-owner: <red>(!) Du er ikke eieren av denne kontoen.</red>
  frozen: <gold>(!) <account-type>konto <gray><account> (<account-id>)</gray> er frosset. Denne kontoen kan ikke starte eller motta transaksjoner.</gold>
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
  <green><account></green> <gray>(<account-type>konto)</gray>
  <green>Saldo:</green> <white><balance-formatted></white>
  <white><i>Eid av <account-owner></i></white>
  <i><gray><click:copy_to_clipboard:<account-id>><hover:show_text:'Klikk for å kopiere konto-ID'><account-id></hover></click></gray></i>
list-accounts:
  header: <green>Bank accounts</green>
  entry: <dark_gray>*</dark_gray> <gray><click:run_command:/bank balance <account-id>><hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray><account-id></gray><newline><gray>Klikk for å se'><account></hover></click><dark_gray>:</dark_gray> <white><balance-short></white></gray>
reload: <green>(!) Plugin-konfigurasjonen er lastet inn på nytt</green>
account-created: <green>(!) Vellykket opprettet <account-type>konto: <account></green><click:run_command:/bank balance <account-id>><gray>Klikk for å se</gray></click>
balance-set: <green>(!) Saldoen for <white><account></white> <gray>(<account-type>konto, <account-id>)</gray> ble vellykket satt til <white><balance-formatted></white></green>
name-set: <green>(!) Omdøpt konto <white><account></white>
account-deleted: <green>(!) Slettet konto <white><account></white>
confirm-transfer: |-
    <green><bold>BEKREFT OVERFØRING</bold></green>
    <green>Fra:</green> <white><from-account></white> <gray>(<from-account-type>konto til <from-account-owner>, <from-account-id>)</gray>
    <green>Til:</green> <white><to-account></white> <gray>(<to-account-type>konto til <to-account-owner>, <to-account-id>)</gray>
    <green>Bbeløp:</green> <white><amount-formatted></white>
    <green>Beskrivelse:</green> <white><description></white>
    
    <click:run_command:<confirm-command>><hover:show_text:'<green>Klikk for å bekrefte overføringen</green>'><green>[JEG BEKREFTER]</green></hover></click>
transfer-sent: <green>(!) Sendte <white><amount-formatted></white> fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto<dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> til <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto</gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover></green> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klikk for å kopiere transaksjons-ID'><gray>#<transaction-id></gray></hover></click>
transfer-received: <green>(!) Du har mottatt <white><amount-formatted></white> fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto</gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> på din <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto<dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> konto:</green> <white><description></white> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Klikk for å kopiere transaksjons-ID'><gray>(#<transaction-id>)</gray></hover></click>
history:
  header: <green>Transaksjonshistorikk</green> <gray>(<hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Eiet av <account-owner></gray><newline><gray><account-id></gray>'><account></hover>)</gray>
  entry: <hover:show_text:'<full_date>'><gray>#<transaction-id></gray></hover> <#4ade80><amount-formatted></#4ade80> <white><hover:show_text:'<white><other-account></white><newline><gray><other-account-type>konto</gray><newline><gray>Eiet av <other-account-owner></gray><newline><gray><other-account-id></gray>'><other-account></hover>: <description></white> <gray>(<instrument>)</gray>
  footer: <click:run_command:<cmd-prev>><hover:show_text:'<white>Forrige side</white>'><green>← Forrige</green></hover></click> <gray>Side <page>/<max-page></gray> <click:run_command:<cmd-next>><hover:show_text:'<white>Neste side</white>'><green>Neste →</green></hover></click>
  no-transactions: <gray>(!) Ingen transaksjoner å vise.</gray>
instrument-created: "<green>(!) Betalingsinstrumentet ble opprettet.</green>"
pos-created: "<green>(!) POS ble opprettet med pris <white><price-formatted></white> for mottak i konto <hover:show_text:'<white><account></white><newline><gray><account-type>konto<dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Eiet av <account-owner></gray><newline><gray><account-id></gray>'><white><account></white></hover>:</green> <gray><description></gray>"
pos-removed: "<gold>(!) POS-en ble fjernet.</gold>"
pos-purchase: "<green>(!) Kjøpet av <white><items-formatted></white> fra <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto</gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> for <white><amount-formatted></white> var vellykket. Betalingen ble gjort fra <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto<dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover>:</green> <gray><description></gray>"
pos-purchase-seller: "<green>(!) Solgte <white><items-formatted></white> til <hover:show_text:'<white><from-account></white><newline><gray><from-account-type>konto</gray><newline><gray>Eiet av <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> for <white><amount-formatted></white> ved POS <gray><pos></gray>. Midlene er i konto <hover:show_text:'<white><to-account></white><newline><gray><to-account-type>konto<dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Eiet av <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <gray><description></gray>"
whois: |-
    <green>Konto</green> <white><account></white>
    <gray>Eiet av:</gray> <white><account-owner></white>
    <gray>Type:</gray> <white><account-type>konto</white>
    <gray>ID: <click:copy_to_clipboard:<account-id>><hover:show_text:'<white>Kopier til utklippstavlen</white>'><white><account-id></white></hover></click></gray>
update-available: "<hover:show_text:'<white>Klikk for å se oppdatering</white><newline><gray> - Endringslogg og utgivelsesnotater<newline> - Nedlastingslenker'><click:open_url:https://modrinth.com/plugin/bankaccounts/version/<version>><dark_gray>[<green>BankAccounts</green>]</dark_gray> <white>En ny versjon <green><version></green> er tilgjengelig.</white><newline><gray>Vennligst oppdater for å få de siste feilrettelsene og funksjonene.</gray><newline> <green>> Klikk for å se oppdatering<green></click></hover>"
```
</details>

<details>
<summary>

## Polish (Polski) `pl`</summary>
```yaml
command-usage: "<yellow>(!) Użycie:</yellow> <white>/<command> <arguments></white>"
types:
    0: Osobiste
    1: Firmowe
errors:
    no-accounts: "<red>(!) Nie masz żadnych kont bankowych.</red>"
    no-permission: "<red>(!) Nie masz uprawnień do użycia tej komendy.</red>"
    account-not-found: "<red>(!) Nie znaleziono konta.</red>"
    unknown-command: "<red>(!) Nieznana komenda. Spróbuj <click:suggest_command:/bank help><gray>/bank help</gray></click>.</red>"
    max-accounts: "<red>(!) Nie możesz otworzyć więcej niż <limit> kont <type>.</red>"
    rename-personal: "<red>(!) Nie możesz zmieniać nazwy kont osobistych.</red>"
    not-account-owner: "<red>(!) Nie jesteś właścicielem tego konta.</red>"
    frozen: "<gold>(!) Konto typu <account-type> <gray><account> (<account-id>)</gray> jest zamrożone. To konto nie może inicjować ani odbierać transakcji.</gold>"
    same-from-to: "<red>(!) Konta źródłowe i docelowe muszą być różne.</red>"
    transfer-self-only: "<red>(!) Możesz wykonywać przelewy tylko między swoimi własnymi kontami.</red>"
    transfer-other-only: "<red>(!) Nie możesz wykonywać przelewów między swoimi własnymi kontami.</red>"
    invalid-number: "<red>(!) Nieprawidłowy numer: <gray><number></gray></red>"
    negative-transfer: "<red>(!) Kwota do przelania musi być większa niż zero.</red>"
    insufficient-funds: "<red>(!) Twoje konto nie ma wystarczających środków. Masz <gray><balance-formatted></gray></red>"
    closing-balance: "<red>(!) Nie możesz zamknąć konta z saldem inne niż zero. To konto ma <gray><balance-formatted></gray></red>"
    closing-personal: "<red>(!) Nie możesz zamknąć swojego jedynego konta osobistego.</red>"
    player-only: "<red>(!) Musisz być graczem, aby użyć tej komendy.</red>"
    player-not-found: "<red>(!) Podany gracz nie został znaleziony.</red>"
    instrument-requires-item: "<red>(!) Musisz mieć <gray>x1 <material></gray> w swoim ekwipunku, aby stworzyć z niego kartę bankową.</red>"
    target-inventory-full: "<red>(!) Ekwipunek gracza <gray><player></gray> jest pełny.</red>"
    block-too-far: "<red>(!) Wybrany blok jest zbyt daleko.</red>"
    pos-already-exists: "<red>(!) Punkt sprzedaży (POS) już istnieje na tej pozycji.</red>"
    pos-not-chest: "<red>(!) Wybrany blok nie jest skrzynią.</red>"
    pos-empty: "<red>(!) Skrzynia jest pusta. Punkt sprzedaży (POS) został anulowany.</red>"
    pos-invalid-card: "<red>(!) Aby korzystać z punktu sprzedaży (POS), potrzebujesz prawidłowej karty bankowej.</red>"
    pos-no-permission: "<red>(!) Nie masz uprawnień do korzystania z punktu sprzedaży (POS).</red>"
    card-no-permission: "<red>(!) Nie możesz użyć swojej karty tutaj.</red>"
    no-card: "<red>(!) Musisz trzymać swoją kartę bankową, aby skorzystać z tego.</red>"
    pos-items-changed: "<red>(!) Przedmioty w skrzyni zostały zmienione. Punkt założenia sprzedaży (POS) został anulowany.</red>"
    pos-create-business-only: "<red>(!) Możesz tworzyć punkty sprzedaży (POS) tylko z kontem firmowym.</red>"
    disallowed-characters: "<red>(!) Podany ciąg zawiera niedozwolone znaki: <gray><characters></gray></red>"
balance: |-
    <green><account></green> <gray>(konto typu <account-type>)</gray>
    <green>Saldo:</green> <white><balance-formatted></white>
    <white><i>Właściciel: <account-owner></i></white>
    <i><gray><click:copy_to_clipboard:<account-id>><hover:show_text:'Kliknij, aby skopiować ID konta'><account-id></hover></click></gray></i>
list-accounts:
    header: "<green>Konta bankowe</green>"
    entry: "<dark_gray>*</dark_gray> <gray><click:run_command:/bank balance <account-id>><hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray><account-id></gray><newline><gray>Kliknij, aby zobaczyć'><account></hover></click><dark_gray>:</dark_gray> <white><balance-short></white></gray>"
reload: "<green>(!) Konfiguracja pluginu została przeładowana</green>"
account-created: "<green>(!) Pomyślnie utworzono konto typu <account-type>: <account></green> <click:run_command:/bank balance <account-id>><gray>Kliknij, aby zobaczyć</gray></click>"
balance-set: "<green>(!) Pomyślnie ustawiono saldo konta <white><account></white> <gray>(konto typu <account-type>, <account-id>)</gray> na <white><balance-formatted></white></green>"
name-set: "<green>(!) Pomyślnie zmieniono nazwę konta na <white><account></white>"
account-deleted: "<green>(!) Pomyślnie usunięto konto <white><account></white>"
confirm-transfer: |-
    <green><bold>POTWIERDŹ PRZELEW</bold></green>
    <green>Od:</green> <white><from-account></white> <gray>(konto typu <from-account-type>) <from-account-owner> <from-account-id>)</gray>
    <green>Do:</green> <white><to-account></white> <gray>(konto typu <to-account-type>) <to-account-owner> <to-account-id>)</gray>
    <green>Kwota:</green> <white><amount-formatted></white>
    <green>Opis:</green> <white><description></white>
    
    <click:run_command:<confirm-command>><hover:show_text:'<green>Kliknij, aby potwierdzić przlew</green>'><green>[POTWIERDŹ]</green></hover></click>
transfer-sent: "<green>(!) Pomyślnie wysłano <white><amount-formatted></white> z <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Właściciel: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> do <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Właściciel: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover></green> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Kliknij, aby skopiować identyfikator transakcji'><gray>#<transaction-id></gray></hover></click>"
transfer-received: "<green>(!) Otrzymano <white><amount-formatted></white> od <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Właściciel: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> na swoje konto <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Właściciel: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <white><description></white> <click:copy_to_clipboard:<transaction-id>><hover:show_text:'Kliknij, aby skopiować identyfikator transakcji'><gray>(#<transaction-id>)</gray></hover></click>"
history:
    header: "<green>Historia transakcji</green> <gray>(<hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Właściciel: <account-owner></gray><newline><gray><account-id></gray>'><account></hover>)</gray>"
    entry: "<hover:show_text:'<full_date>'><gray>#<transaction-id></gray></hover> <#4ade80><amount-formatted></#4ade80> <white><hover:show_text:'<white><other-account></white><newline><gray><other-account-type></gray><newline><gray>Właściciel: <other-account-owner></gray><newline><gray><other-account-id></gray>'><other-account></hover>: <description></white> <gray>(<instrument>)</gray>"
    footer: "<click:run_command:<cmd-prev>><hover:show_text:'<white>Poprzednia strona</white>'><green>← Poprzednia</green></hover></click> <gray>Strona <page>/<max-page></gray> <click:run_command:<cmd-next>><hover:show_text:'<white>Następna strona</white>'><green>Następna →</green></hover></click></hover></click>"
    no-transactions: "<gray>(!) Brak transakcji do wyświetlenia.</gray>"
instrument-created: "<green>(!) Pomyślnie utworzono instrument płatniczy.</green>"
pos-created: "<green>(!) Pomyślnie utworzono punkt założenia sprzedaży (POS) o cenie <white><price-formatted></white> do otrzymania na koncie <hover:show_text:'<white><account></white><newline><gray><account-type><dark_gray>:</dark_gray> <green><balance-formatted></green></gray><newline><gray>Właściciel: <account-owner></gray><newline><gray><account-id></gray>'><white><account></white></hover>:</green> <gray><description></gray>"
pos-removed: "<gold>(!) Usunięto punkt założenia sprzedaży (POS).</gold>"
pos-purchase: "<green>(!) Pomyślnie zakupiono <white><items-formatted></white> od <hover:show_text:'<white><to-account></white><newline><gray><to-account-type></gray><newline><gray>Właściciel: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover> za <white><amount-formatted></white>. Zapłacono z <hover:show_text:'<white><from-account></white><newline><gray><from-account-type><dark_gray>:</dark_gray> <green><from-balance-formatted></green></gray><newline><gray>Właściciel: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover>:</green> <gray><description></gray>"
pos-purchase-seller: "<green>(!) Sprzedano <white><items-formatted></white> <hover:show_text:'<white><from-account></white><newline><gray><from-account-type></gray><newline><gray>Właściciel: <from-account-owner></gray><newline><gray><from-account-id></gray>'><white><from-account></white></hover> za <white><amount-formatted></white> w punkcie założenia sprzedaży (POS) <gray><pos></gray>. Środki znajdują się na koncie <hover:show_text:'<white><to-account></white><newline><gray><to-account-type><dark_gray>:</dark_gray> <green><to-balance-formatted></green></gray><newline><gray>Właściciel: <to-account-owner></gray><newline><gray><to-account-id></gray>'><white><to-account></white></hover>:</green> <gray><description></gray>"
whois: |-
    <green>Konto</green> <white><account></white>
    <gray>Właściciel:</gray> <white><account-owner></white>
    <gray>Typ:</gray> <white><account-type></white>
    <gray>ID: <click:copy_to_clipboard:<account-id>><hover:show_text:'<white>Kopiuj do schowka</white>'><white><account-id></white></hover></click></gray>
update-available: "<hover:show_text:'<white>Kliknij, aby zobaczyć aktualizację</white><newline><gray> - Zmiany i notatki do wersji<newline> - Linki do pobierania'><click:open_url:https://modrinth.com/plugin/bankaccounts/version/<version>><dark_gray>[<green>BankAccounts</green>]</dark_gray> <white>Dostępna jest nowa wersja <green><version></green>.</white><newline><gray>Proszę zaktualizować, aby uzyskać najnowsze poprawki błędów i funkcje.</gray><newline> <green>> Kliknij, aby zobaczyć aktualizację<green></click></hover>"
```
</details>