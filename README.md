# Kal – Moje kalorické tabulky

Český osobní kalorický deník. Webová verze běží na Renderu a Android APK se automaticky sestavuje přes GitHub Actions.

## Funkce

- Denní jídelníček rozdělený na snídani, oběd, večeři a svačiny.
- Přehled energie a makroživin.
- Vyhledávání potravin přes Open Food Facts a hledání podle EAN.
- Načtení čárového kódu z fotografie / fotoaparátu (podle podpory zařízení).
- Ruční zadávání vlastních potravin a ukládání oblíbených položek.
- Vlastní recepty s výpočtem energie a živin na porci.
- Profilový odhad BMR/TDEE a nastavení kalorických a makro cílů.
- Záznam pohybu, pitného režimu a hmotnosti.
- Týdenní přehled příjmu.
- Export a import lokální zálohy JSON.
- PWA režim; Android aplikace používá stejnou webovou aplikaci zabalenou v Capacitoru.

## Online aplikace

https://kaloricke-tabulky-cxdk.onrender.com

## Android APK

Každá změna souborů aplikace v `www/`, `package.json` nebo `capacitor.config.json` spustí workflow **Build Android APK**.

Po dokončení sestavení:
1. Otevři záložku **Actions** v tomto repozitáři.
2. Vyber poslední běh **Build Android APK**.
3. V části **Artifacts** stáhni `Kal-Android-APK`.
4. Rozbal ZIP a nainstaluj `app-debug.apk` do telefonu Android. Při instalaci může být nutné povolit instalaci aplikací z daného zdroje.

Jde o debug APK podepsaný testovacím klíčem Android Gradle Pluginu, vhodný pro přímou instalaci a testování. Není to publikovaná verze pro Google Play.

## Data a soukromí

Jídelníček, profil, recepty, hmotnost, aktivity a pitný režim se ukládají lokálně v daném zařízení/prohlížeči. Automatická synchronizace mezi zařízeními ani uživatelské účty zatím nejsou součástí aplikace. Pravidelně používej export zálohy. Vyhledávání potravin odesílá dotaz na veřejnou databázi Open Food Facts.

## Vývoj

- Web: HTML, CSS a JavaScript bez serverové databáze.
- Android obal: Capacitor 6.
- Hosting webu: Render Static Site.
- Android build: GitHub Actions + JDK 17 + Node 20.


## Databáze potravin

Aplikace obsahuje také místní katalog 7 795 potravin s nutričními hodnotami na 100 g, uložený v `foods-db.json` (pro Android kopie v `www/foods-db.json`). Katalog je odvozen z projektu [TempoLife Food Nutrition Dataset](https://github.com/tempolife-app/tempo-food-db), licence CC-BY-4.0. Povinné uvedení zdroje: „Food nutrition data from TempoLife (tempolife.app), CC-BY-4.0.“ Část hodnot vychází z USDA FoodData Central. Katalog doplňuje online vyhledávání značkových výrobků přes Open Food Facts; nejde o úplnou českou produktovou databázi.
