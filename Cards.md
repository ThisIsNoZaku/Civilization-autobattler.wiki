# Cards

All card definitions from `data/cards/`, grouped by era. Descriptions are the in-game card text. Numbers are provisional balancing values.

Total: **84** cards.

Resource names: military = Command, economic = Wealth, diplomatic = Influence, cultural = Inspiration. Timers are in seconds (10 ticks = 1s). Effects marked *scalable* gain +25% per upgrade level (max 3).

**Contents:** [Classical](#classical) · [Medieval](#medieval) · [Renaissance](#renaissance) · [Modern](#modern)

## Classical

48 cards.

| Card | Rarity | Category | Dimensions | Traits | Tags | Description |
|---|---|---|---|---|---|---|
| **City-State Ally**<br>`classical.city_state_ally` | common | ally | diplomatic | confederal 2, militarist 1, republican 1 | ally, noble, defense, upkeep | Spend 3 diplomatic every 8s: gain 3 military and restore 5 military life. Diplomatic upkeep 2. |
| **Merchant Ally**<br>`classical.merchant_ally` | common | ally | diplomatic | commercial 1, confederal 1 | ally, trade, upkeep | Spend 3 diplomatic every 8s: gain 6 economic resources. Diplomatic upkeep 2. |
| **Academy**<br>`classical.academy` | common | institution | cultural | scholarly 2 | education, science | Spend 3 cultural every 8s: gain 3 economic and 3 cultural resources. |
| **Arbitration**<br>`classical.arbitration` | common | institution | diplomatic | republican 1, confederal 1 | law, defense | Spend 3 diplomatic every 7s: shield 4 economic life and remove 1 threat. |
| **Citizen Assembly**<br>`classical.citizen_assembly` | common | institution | diplomatic | republican 2, popular 1 | citizen, law, healing | Spend 3 diplomatic every 7s: restore 6 diplomatic life. |
| **Civil Administration**<br>`classical.civil_administration` | common | institution | diplomatic | centralized 2, scholarly 1 | law, healing | Spend 3 diplomatic every 8s: restore 5 diplomatic life and remove 1 unrest. |
| **Clan Alliances**<br>`classical.clan_alliances` | common | institution | diplomatic | confederal 2, militarist 1, aristocratic 1 | diplomacy, defense | Spend 3 diplomatic every 8s: shield 4 military and restore 3 diplomatic life. |
| **Client States**<br>`classical.client_states` | common | institution | diplomatic | monarchical 1, centralized 1 | diplomacy, isolation, coercion | Spend 5 diplomatic every 10s: deal 9 diplomatic damage and apply 2 isolation. |
| **Defensive Pact**<br>`classical.defensive_pact` | common | institution | diplomatic | confederal 2, militarist 1 | defense, diplomacy, deterrence | Spend 4 diplomatic every 9s: restore 6 military life and remove 2 enemy threat. |
| **Deterrent Fleet**<br>`classical.deterrent_fleet` | common | institution | military | militarist 1, confederal 1 | naval, threat, deterrence | Spend 4 military every 9s: remove 3 enemy threat and shield 4 diplomatic life. |
| **Diplomatic Mission**<br>`classical.diplomatic_mission` | common | institution | diplomatic | confederal 1, republican 1 | diplomacy, offensive | Spend 4 diplomatic every 7s: deal 7 diplomatic damage. |
| **Legion**<br>`classical.legion` | common | institution | military | republican 2, militarist 2 | army, citizen, offensive, war | Spend 4 military every 8s: deal 12 military damage. |
| **Merchant Fleet**<br>`classical.merchant_fleet` | common | institution | economic | commercial 2, aristocratic 1, confederal 1 | naval, trade | Spend 3 economic every 6s: gain 6 economic resources and deal 3 economic damage. |
| **Militia**<br>`classical.militia` | common | institution | military | popular 1, republican 1 | army, citizen, defense | Once military life falls to 50, restore 10 military life and gain 4 military resources. |
| **Naval Patrol**<br>`classical.naval_patrol` | common | institution | military | militarist 1, commercial 1 | naval, defense | Spend 3 military every 7s: shield 4 economic life and deal 3 military damage. |
| **Priesthood**<br>`classical.priesthood` | common | institution | cultural | religious 2, monarchical 1, aristocratic 1 | religious, faith, ritual | Spend 3 cultural every 8s: restore 4 cultural life. Each third cultural activation gains 3 diplomatic resources. |
| **Raiding Parties**<br>`classical.raiding_parties` | common | institution | military | militarist 1, confederal 1 | army, raid, war | Spend 3 military every 6s: steal 4 economic resources and deal 4 economic damage. |
| **Royal Granaries**<br>`classical.royal_granaries` | common | institution | economic | monarchical 2, centralized 1 | agriculture, defense | Spend 4 economic every 9s: restore 5 economic and 4 diplomatic life. |
| **Temple Complex**<br>`classical.temple_complex` | common | institution | cultural | religious 2, monarchical 1, centralized 1 | religious, faith, architecture | Spend 3 cultural every 8s: restore 7 cultural life and gain 2 diplomatic resources. |
| **Theater**<br>`classical.theater` | common | institution | cultural | popular 2, commercial 1 | art, festival, defense | Spend 2 cultural every 7s: shield 3 economic life and remove 1 unrest. |
| **Trade Monopoly**<br>`classical.trade_monopoly` | common | institution | economic | commercial 2, centralized 1 | commerce, dependency | Spend 8 economic every 10s: deal 12 economic damage and apply 2 dependency. |
| **Tribute Demand**<br>`classical.tribute_demand` | common | institution | military | monarchical 1, militarist 1 | coercion, threat, trade | Spend 2 military and 4 own threat every 8s: deal 8 diplomatic damage and steal 3 economic resources. |
| **Tribute System**<br>`classical.tribute_system` | common | institution | diplomatic | monarchical 1, commercial 1 | dependency, trade, coercion | Spend 3 diplomatic every 8s: apply 1 dependency; own threat of at least 2 enables stealing 3 economic resources. |
| **Coinage**<br>`classical.coinage` | common | technology | economic | commercial 1, centralized 1 | commerce, resource | Spend 2 economic every 8s: gain 3 economic and 2 diplomatic resources. |
| **Grain Storage**<br>`classical.grain_storage` | common | technology | economic | centralized 1 | agriculture, healing | Spend 3 economic every 8s: restore 7 economic life. |
| **Horse Archers**<br>`classical.horse_archers` | common | technology | military | militarist 2, aristocratic 1 | army, cavalry, threat, war | Spend 4 military every 7s: deal 8 military damage and apply 2 threat. |
| **Irrigation**<br>`classical.irrigation` | common | technology | economic | centralized 1, scholarly 1 | agriculture, generation | Spend 3 economic every 8s: gain +0.5 economic generation per second for 10s. |
| **Land Surveying**<br>`classical.land_surveying` | common | technology | economic | centralized 1, scholarly 1 | science, defense | Spend 3 economic every 10s: gain 4 economic resources and shield 4 cultural life. |
| **Military Roads**<br>`classical.military_roads` | common | technology | military | centralized 1, militarist 1 | infrastructure, resource, defense | Spend 3 military every 8s: gain 3 economic resources and shield 4 cultural life. |
| **Monumental Architecture**<br>`classical.monumental_architecture` | common | technology | cultural | monarchical 1, centralized 1 | architecture, art, defense | At battle start shield 6 military life. Spend 4 cultural every 10s: deal 7 cultural damage. |
| **Pastoralism**<br>`classical.pastoralism` | common | technology | economic | confederal 1, popular 1 | agriculture, healing | Spend 2 economic every 9s: restore 4 economic and 3 military life. |
| **Royal Roads**<br>`classical.royal_roads` | common | technology | diplomatic | monarchical 1, centralized 1 | infrastructure, resource | Spend 2 diplomatic every 8s: gain 3 diplomatic and 2 economic resources. |
| **Siege Engineers**<br>`classical.siege_engineers` | common | technology | military | militarist 1, scholarly 1 | siege, devastation, war | Spend 5 military every 10s: deal 9 military damage and apply 2 devastation. |
| **Fortified City**<br>`classical.fortified_city` | common | territory | military | centralized 2 | defense, architecture, deterrence | Spend 3 military every 8s: restore 8 military life. |
| **Iron Mines**<br>`classical.iron_mines` | common | territory | economic | commercial 1, militarist 1 | production, resource | Spend 2 economic every 7s: gain 4 military and 1 economic resources. |
| **Market District**<br>`classical.market_district` | common | territory | economic | commercial 2, popular 1 | commerce, trade | Every 6s gain 3 economic resources. Each third economic activation restores 2 economic life. |
| **Natural Harbor**<br>`classical.natural_harbor` | common | territory | economic | commercial 1, confederal 1 | naval, trade, resource | At battle start gain 4 economic resources. Every 8s gain 3 economic resources. |
| **River Valley**<br>`classical.river_valley` | common | territory | economic | commercial 1 | agriculture, resource | Every 5s: gain 5 economic resources. |
| **Civic Duty**<br>`classical.civic_duty` | common | value | cultural | republican 2, popular 1 | citizen, civic, defense | Spend 3 cultural every 7s: gain 4 military resources and restore 3 cultural life. |
| **Display of Force**<br>`classical.display_of_force` | common | value | military | militarist 1, monarchical 1 | threat, coercion, deterrence | Spend 2 military every 5s: apply 3 threat. |
| **Divine Kingship**<br>`classical.divine_kingship` | common | value | cultural | monarchical 2, religious 1 | religious, leadership, defense | Spend 3 cultural every 9s: shield 5 diplomatic life and gain 2 cultural resources. |
| **Foreign Customs**<br>`classical.foreign_customs` | common | value | cultural | confederal 1, commercial 1 | diplomacy, art, offensive | Spend 4 cultural every 7s: deal 8 cultural damage. |
| **Imperial Tolerance**<br>`classical.imperial_tolerance` | common | value | diplomatic | monarchical 1, confederal 1 | diplomacy, healing | Spend 3 diplomatic every 9s: restore 4 cultural life and remove 2 isolation. |
| **Martial Tradition**<br>`classical.martial_tradition` | common | value | cultural | militarist 2, aristocratic 1 | war, army, conditional | Spend 3 cultural every 9s: gain 4 military resources; an army card enables 3 military damage. |
| **Philosophy**<br>`classical.philosophy` | common | value | cultural | scholarly 2, republican 1 | philosophy, education | Spend 2 cultural every 6s: gain 3 cultural resources and deal 2 cultural damage. |
| **Popular Unrest**<br>`classical.popular_unrest` | common | value | cultural | popular 2 | unrest, dependency, conditional | Spend 4 cultural every 9s: apply 2 unrest. Consume 2 enemy dependency, if available, for 8 diplomatic damage. |
| **Public Debate**<br>`classical.public_debate` | common | value | cultural | republican 1, scholarly 1, popular 1 | philosophy, education | Spend 3 cultural every 8s: deal 4 cultural damage and gain 2 diplomatic resources. |
| **Warrior Aristocracy**<br>`classical.warrior_aristocracy` | common | value | military | aristocratic 2, militarist 1 | leadership, army, conditional | Spend 3 military every 8s: deal 6 military damage; an army card enables 2 threat. |

## Medieval

12 cards.

| Card | Rarity | Category | Dimensions | Traits | Tags | Description |
|---|---|---|---|---|---|---|
| **Privateers**<br>`medieval.privateers` | uncommon | ally | military | commercial 1, militarist 1 | naval, noble, raid, upkeep | Spend 3 military every 8s: steal 4 economic resources and apply 1 dependency. Diplomatic upkeep 1. |
| **Religious Orders**<br>`medieval.religious_orders` | common | ally | diplomatic | religious 2, confederal 1 | religious, ally, upkeep | Spend 3 diplomatic every 9s: restore 4 cultural life and remove 2 unrest. Diplomatic upkeep 1. |
| **Trade Caravans**<br>`medieval.trade_caravans` | common | ally | economic | commercial 1, confederal 1 | trade, ally, upkeep | Spend 2 economic every 9s: gain 3 economic and 3 diplomatic resources. Diplomatic upkeep 1. |
| **Banking Houses**<br>`medieval.banking_houses` | uncommon | institution | economic | commercial 2, aristocratic 1 | commerce, dependency, conditional | Spend 4 economic every 10s: gain 6 economic resources; a balance of 8 enables 1 dependency. |
| **Feudal Contracts**<br>`medieval.feudal_contracts` | common | institution | diplomatic | aristocratic 2, monarchical 1 | law, defense, ally | Spend 3 diplomatic every 9s: gain 3 military and shield 4 military life. At battle start loyal allies gain 1 loyalty. |
| **House of Wisdom**<br>`medieval.house_of_wisdom` | rare | institution | cultural | scholarly 2, religious 1 | education, science | Spend 3 cultural every 9s: gain 3 cultural and 2 economic resources. At battle start the highest-cost card activates 10% faster. |
| **Merchant Guilds**<br>`medieval.merchant_guilds` | common | institution | economic | commercial 2, republican 1, confederal 1 | commerce, trade, conditional | Spend 2 economic every 8s: gain 4 economic resources. Every third economic activation restores 4 economic life. |
| **Merchant Leagues**<br>`medieval.merchant_leagues` | uncommon | institution | diplomatic | commercial 1, confederal 2 | trade, diplomacy, conditional | Spend 3 diplomatic every 9s: shield 4 economic life; a trade card enables gaining 3 economic resources. |
| **Monasteries**<br>`medieval.monasteries` | common | institution | cultural | religious 2, scholarly 1 | religious, education, ritual | Spend 3 cultural every 10s: restore 5 cultural life and gain 2 economic resources. |
| **Castles**<br>`medieval.castles` | common | technology | military | aristocratic 1, monarchical 1 | defense, architecture, deterrence | Spend 4 military every 10s: shield 7 military and restore 3 economic life. |
| **Heavy Cavalry**<br>`medieval.heavy_cavalry` | common | technology | military | militarist 1, aristocratic 2 | army, cavalry, threat, conditional | Spend 5 military every 9s: deal 8 military damage; consume 2 own threat for 4 more. |
| **Sacred Law**<br>`medieval.sacred_law` | common | value | cultural | religious 2, monarchical 1, centralized 1 | law, religious, defense | Spend 4 cultural every 10s: restore 5 diplomatic life and remove 2 unrest. |

## Renaissance

12 cards.

| Card | Rarity | Category | Dimensions | Traits | Tags | Description |
|---|---|---|---|---|---|---|
| **Ambassadors**<br>`renaissance.ambassadors` | common | ally | diplomatic | confederal 1, scholarly 1 | ally, diplomacy, upkeep | Spend 3 diplomatic every 8s: deal 5 diplomatic damage and remove 1 isolation. Diplomatic upkeep 1. |
| **Chartered Companies**<br>`renaissance.chartered_companies` | uncommon | ally | economic | commercial 2, aristocratic 1, monarchical 1 | ally, dependency, upkeep | Spend 3 economic every 10s: steal 3 economic resources and apply 2 dependency. Diplomatic upkeep 2. |
| **Naval Blockade**<br>`renaissance.naval_blockade` | common | institution | military | militarist 1, commercial 1 | naval, isolation, dependency | Spend 4 military every 10s: deal 5 economic damage and apply 2 isolation. Enemy dependency enables draining 2 economic resources. |
| **Royal Bureaucracy**<br>`renaissance.royal_bureaucracy` | common | institution | diplomatic | centralized 2, monarchical 2 | law, generation | Spend 4 diplomatic every 10s: restore 4 diplomatic life and boost economic generation by 0.3 per second for 10s. |
| **Scientific Academies**<br>`renaissance.scientific_academies` | rare | institution | cultural | scholarly 2, centralized 1 | science, education, generation | Spend 3 cultural every 10s: gain 3 economic resources and boost cultural generation by 0.3 per second for 10s. |
| **Standing Army**<br>`renaissance.standing_army` | common | institution | military | militarist 2, centralized 1 | army, war, conditional | Spend 4 military every 8s: deal 8 military damage. Superior military strength refunds 2 military resources. |
| **Stock Exchange**<br>`renaissance.stock_exchange` | common | institution | economic | commercial 2, republican 1 | commerce, trade, conditional | Spend 3 economic every 9s: gain 5 economic resources. Every third economic activation deals 3 economic damage. |
| **Gunpowder Artillery**<br>`renaissance.gunpowder_artillery` | uncommon | technology | military | militarist 1, scholarly 1 | siege, devastation, conditional | Spend 5 military every 11s: deal 8 military damage and apply 2 devastation; consume 2 own threat for 4 economic damage. |
| **Maritime Insurance**<br>`renaissance.maritime_insurance` | common | technology | economic | commercial 1, confederal 1 | naval, defense, trade | Spend 3 economic every 9s: shield 5 economic life and remove 1 dependency. Every third economic activation restores 2 military life. |
| **Printing Press**<br>`renaissance.printing_press` | common | technology | cultural | scholarly 1, popular 1 | education, art, unrest | Spend 3 cultural every 8s: deal 4 cultural damage and apply 1 unrest. At battle start highest-cost card activates 10% faster. |
| **Dynastic Marriage**<br>`renaissance.dynastic_marriage` | uncommon | value | diplomatic | monarchical 1, aristocratic 1 | diplomacy, ally, conditional | Spend 3 diplomatic every 10s: restore 4 diplomatic life. Owning an ally also restores 3 military life. |
| **Religious Reform**<br>`renaissance.religious_reform` | uncommon | value | cultural | religious 1, popular 1, republican 1 | religious, conditional, unrest | Spend 3 cultural every 9s: remove 2 unrest and restore 4 cultural life. Every third cultural activation deals 3 diplomatic damage. |

## Modern

12 cards.

| Card | Rarity | Category | Dimensions | Traits | Tags | Description |
|---|---|---|---|---|---|---|
| **Military Alliances**<br>`modern.military_alliances` | common | ally | diplomatic | confederal 1, militarist 1 | ally, defense, upkeep | Spend 3 diplomatic every 9s: gain 3 military resources and shield 4 military life. Diplomatic upkeep 2. |
| **Conscription**<br>`modern.conscription` | common | institution | military | militarist 1, popular 1, centralized 1 | army, citizen, conditional | Spend 4 military every 8s: deal 7 military damage. Below 50 military life, gain 3 military resources. |
| **Financial Markets**<br>`modern.financial_markets` | common | institution | economic | commercial 2, republican 1 | commerce, dependency, trade | Spend 3 economic every 9s: gain 5 economic resources. Every third economic activation applies 1 dependency. |
| **International Organizations**<br>`modern.international_organizations` | uncommon | institution | diplomatic | confederal 2, republican 1 | diplomacy, defense, isolation | Spend 4 diplomatic every 10s: restore 4 economic life and remove 2 isolation; with an ally, shield 3 cultural life. |
| **Parliament**<br>`modern.parliament` | common | institution | diplomatic | republican 2, popular 1 | citizen, law, defense | Spend 3 diplomatic every 8s: restore 4 diplomatic life and remove 1 unrest. Once below 40 diplomatic life, shield 6 military life. |
| **Research Universities**<br>`modern.research_universities` | rare | institution | cultural | scholarly 2, republican 1 | science, education, generation | Spend 3 cultural every 10s: gain 2 cultural and 2 economic resources. At battle start the highest-cost card activates 10% faster. |
| **Aircraft Carriers**<br>`modern.aircraft_carriers` | uncommon | technology | military | militarist 1, commercial 1, centralized 1 | naval, threat, conditional | Spend 5 military every 10s: deal 7 military damage and apply 2 threat; a trade card enables 3 economic damage. |
| **Automation**<br>`modern.automation` | uncommon | technology | economic | scholarly 1, centralized 1 | industry, science, generation | Spend 4 economic every 10s: gain 5 economic resources. At battle start highest-cost card activates 10% faster. |
| **Broadcasting**<br>`modern.broadcasting` | common | technology | cultural | popular 1, commercial 1 | art, unrest, dependency | Spend 4 cultural every 9s: deal 5 cultural damage and apply 1 unrest; consume 2 enemy dependency for 3 diplomatic damage. |
| **Heavy Industry**<br>`modern.heavy_industry` | common | technology | economic | commercial 1, centralized 1 | industry, production, generation | Spend 4 economic every 10s: gain 4 military resources and boost economic generation by 0.3 per second for 10s. |
| **Gunboat Diplomacy**<br>`modern.gunboat_diplomacy` | common | value | military | militarist 1, commercial 1 | naval, threat, coercion | Spend 3 military and 3 own threat every 9s: deal 6 diplomatic damage and steal 3 economic resources. |
| **Universal Suffrage**<br>`modern.universal_suffrage` | common | value | cultural | popular 2, republican 1 | citizen, law, healing | Spend 3 cultural every 9s: restore 4 diplomatic life and remove 1 unrest. A citizen card enables gaining 2 cultural resources. |
