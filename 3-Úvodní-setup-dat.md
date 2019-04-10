## SQL databáze

### Vytvoření SQL databáze

_Poznámka: Historicky byla SQL databáze pojmenována "Firmy", což zůstalo v aktuálním instalačním scriptu zachováno._

1. Spusťte (v [SQL Management Studiu](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017) či příkazové řádce) tento script: https://github.com/HlidacStatu/HlidacStatu/blob/master/_install/SQL%20DB/firmy%20create%20db.sql
Tím vytvoříte potřebnou strukturu databáze a SQL skriptů, bez dat.

2. Spusťte (stejným způsobem) script https://github.com/HlidacStatu/HlidacStatu/blob/master/_install/SQL%20DB/firmy%20db%20data%20datoveschranky.sql
To je obsah tabulky DatoveSchranky obsahující datové schránky ke konci roku 2018.

3.  Spusťte (opět stejným způsobem) script https://github.com/HlidacStatu/HlidacStatu/blob/master/_install/SQL%20DB/firmy%20db%20data.sql
Ten obsahuje ostatní fragmenty dat a pár demo dat Hlídače. Plný obsah databáze z licenčních důvodů nemůžeme poskytnout.

### Elastic server
Stáhnete si a nainstalujte [elasticsearch-dump](https://github.com/taskrabbit/elasticsearch-dump). Tuto utilitu budete potřebovat na nahrání demo dat do elastic serveru.

### 