# Crosswalk suggestions: -25, 34, 45, 72 (west, south, east, north), 1900–1950

OpenHistoricalMap's polities, linked to CShapes's units. **Reviewed by the maintainers on
2026-12-09**, in four batches; the links are in `data/imports/cshapes-2-0/polity-crosswalk.yaml`
(each with its `why`), and 25°W–45°E, 34–72°N, 1900–1950 is marked as reviewed against
OpenHistoricalMap in `crosswalk-reviewed.yaml`.

Re-run on 2026-12-09 on the data of the detailed OpenHistoricalMap re-import (Phase 6 step 5),
**after** the review, with
`npm run suggest-crosswalk -- --region=-25,34,45,72 --years=1900,1950 --map=openhistoricalmap --with=cshapes --trial`.
So the lists below are what is left once the reviewed links are in: the 5 "suggested links" are
ones the maintainers declined, and the trial assumes they were accepted, so the map also shows
those 5 as contested (see below).

## What the review decided

**Accepted as suggested (66):** the states that kept one CShapes code through changes of regime or
name (Belgium, the Netherlands, France's several OpenHistoricalMap IDs, the German Reich, the
kingdoms and republics of the Balkans, and so on).

**Colonies, protectorates, and mandates (13), as dependencies:** British Malta, Cyprus, and Iraq;
French Morocco and Tunisia; the State of Aleppo, the Syrian Federation, the State of Syria, and the
State of Greater Lebanon; the Kingdom of Iceland under Denmark. The Syrian Republic is France's
until 1946-01-01, the day CShapes makes Syria its own state, and Syria's from then; Lebanon is
linked as itself.

**From "Look closer" and beyond (8):** Vichy France (the French State) with France, as on the
Cliopatria side; West Germany with the German Federal Republic; the Alawite State, the State of
Damascus, and the Levant States as France's; the southern Italian government of 1943–1945
(OpenHistoricalMap's second "Italy", Wikidata Q3752897) with Italy; the American occupation zone in
Germany as the United States'; and Czechoslovakia after Munich (1938-09-30 to 1939-03-14) with
Czechoslovakia.

**Not suggested because the tool samples 1 July only:** the Levant States (August 1920) and
Czechoslovakia after Munich both existed only between two 1 Julys, so the tool never saw them;
they turned up in the trial as contested with their own state, and were linked.

**Left unmatched on purpose, so they show as contested:**
- the Military Administration in Belgium and Northern France, the Italian protectorate and the
  German occupation of Albania, the Italian Social Republic, and the Republic of the Rif (the 5
  suggestions declined below): occupation regimes, a puppet government, and a republic at war with
  Spain;
- the rest of "Look closer": occupation zones and puppet states (Independent State of Croatia,
  Slovak State, the occupation governments in Serbia and Montenegro), and the states of 1917–1922
  inside CShapes' Russia (Ukraine, Belarus, Georgia, Armenia, Transcaucasia, and others);
- small territories under 10,000 km², which can't show as contested anyway.

**Where the two sources disagree, shown and attributed to CShapes** (not hidden by a link):
- Lebanon's independence: 1943-11-22 per OpenHistoricalMap, 1944-11-22 per CShapes;
- Ireland's: CShapes 1921-12-06, while OpenHistoricalMap's United Kingdom of Great Britain and
  Ireland runs to 1922-12-04;
- Iceland, 1942-04-22 to 1944-06-17, which CShapes codes as occupied by the United States;
- West Germany, 1949-05-23 to 1949-09-21, and the British occupation zone, 1945–1949: CShapes codes
  all of West Germany as occupied by the United States until 1949-09-21, including the British
  zone (a simplification in CShapes, not a claim of ours);
- Serbia and Montenegro in 1915–1918, which CShapes codes as occupied by Austria-Hungary while
  OpenHistoricalMap keeps drawing the kingdoms.

OpenHistoricalMap's polities, linked to CShapes's units.

Written by `npm run suggest-crosswalk`. **Suggestions only:** each link needs a maintainer's review
before it goes into `data/imports/cshapes-2-0/polity-crosswalk.yaml` (Phase 5 decision 6). The share is
on 1 July of each year sampled, inside the region: "Held" is how much of the CShapes unit(s) the OpenHistoricalMap
polity held, and "Share" how much of the polity lay inside them.

## Suggested links (5)

| CShapes holder | OpenHistoricalMap polity | Kind | Units | Held | Share | Years |
|---|---|---|---|---|---|---|
| Belgium (`cshapes-211`) | Military Administration in Belgium and Northern France (`military-administration-in-belgium-and-northern-france`) | same-state | Belgium | 95% | 68% | 1940–1944 |
| Spain (`cshapes-230`) | Republic of the Rif (`republic-of-the-rif`) | dependency | cshapes-602 | 61% | 67% | 1922–1925 |
| Italy/Sardinia (`cshapes-325`) | Italian Social Republic (`italian-social-republic`) | same-state | Italy/Sardinia | 53% | 94% | 1944–1944 |
| Albania (`cshapes-339`) | German occupation of Albania (`german-occupation-of-albania`) | same-state | Albania | 100% | 63% | 1944–1944 |
| Albania (`cshapes-339`) | Italian protectorate of Albania (`italian-protectorate-of-albania`) | same-state | Albania | 100% | 72% | 1939–1943 |

## Look closer (22)

Never suggested, because a link would hide what "contested" exists to show. Link one only if the
review finds it really was the same state (or its dependency).

**Inside a unit without holding most of it:** possibly a breakaway state, a rival government, or an
occupation zone.

- Armenia (`armenia`): 51% inside Turkey (Ottoman Empire) (`cshapes-640`, held by `cshapes-640`), holding 2% of it
- Armenia (`armenia-2863796`): 87% inside Turkey (Ottoman Empire) (`cshapes-640`, held by `cshapes-640`), holding 15% of it
- Belarusian People's Republic (`belarusian-people-s-republic`): 100% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 4% of it
- British occupation zone in Germany (`british-occupation-zone-in-germany`): 87% inside German Federal Republic (`cshapes-260`, held by `cshapes-2`), holding 37% of it
- دولة كريت (`cretan-state`): 58% inside Turkey (Ottoman Empire) (`cshapes-640`, held by `cshapes-640`), holding 1% of it
- FUSSR of Transcaucasia (`fussr-of-transcaucasia`): 98% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 3% of it
- General Government of Warsaw (`general-government-of-warsaw`): 99% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 2% of it
- Georgia (`georgia`): 86% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 2% of it
- German occupation of Italy (`german-occupation-of-italy`): 61% inside Italy/Sardinia (`cshapes-325`, held by `cshapes-325`), holding 8% of it
- Germany-Luxembourg condominium (`germany-luxembourg-condominium`): 58% inside German Federal Republic (`cshapes-260`, held by `cshapes-2`), holding 0% of it
- Government of South Russia (`government-of-south-russia`): 82% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 2% of it
- Governorate of Montenegro (`governorate-of-montenegro`): 99% inside Yugoslavia (`cshapes-345`, held by `cshapes-345`), holding 6% of it
- Independent State of Croatia (`independent-state-of-croatia`): 95% inside Yugoslavia (`cshapes-345`, held by `cshapes-345`), holding 40% of it
- Klaipėda Region (`klaipeda-region`): 75% inside Lithuania (`cshapes-368`, held by `cshapes-368`), holding 4% of it
- Mountainous Republic of the Northern Caucasus (`mountainous-republic-of-the-northern-caucasus`): 100% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 1% of it
- Saar Protectorate (`saar-protectorate`): 74% inside German Federal Republic (`cshapes-260`, held by `cshapes-2`), holding 1% of it
- Slovak State (`slovak-state`): 84% inside Czechoslovakia (`cshapes-315`, held by `cshapes-315`), holding 32% of it
- منطقة طنجة الدولية (`tangier-international-zone`): 65% inside cshapes-602 (`cshapes-602`, held by `cshapes-230`), holding 0% of it
- Territory of the Military Commander in Serbia (`territory-of-the-military-commander-in-serbia`): 100% inside Yugoslavia (`cshapes-345`, held by `cshapes-345`), holding 22% of it
- Ukraine (`ukraine`): 99% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 19% of it
- Ukrainian SSR (`ukrainian-ssr`): 98% inside Russia (Soviet Union) (`cshapes-365`, held by `cshapes-365`), holding 17% of it
- Vatican City (`vatican-city`): 100% inside Italy/Sardinia (`cshapes-325`, held by `cshapes-325`), holding 0% of it

**Holding most of another state's unit:** possibly an occupation or annexation, or a year of transition
(Cliopatria's rows are yearly).



## No unit held mostly (36)

These would show as contested wherever they overlap a CShapes unit, once the region is reviewed.

- Alawi Sultanate (`alawi-sultanate-2866014`): held at most 0% of any unit
- Andorra (`andorra`): held at most 0% of any unit
- Armenia (`armenia`): held at most 2% of any unit
- Armenia (`armenia-2863796`): held at most 15% of any unit
- Belarusian People's Republic (`belarusian-people-s-republic`): held at most 4% of any unit
- British occupation zone in Germany (`british-occupation-zone-in-germany`): held at most 37% of any unit
- دولة كريت (`cretan-state`): held at most 1% of any unit
- Danzig under Allied administration (`danzig-under-allied-administration`): held at most 0% of any unit
- Free City of Danzig (`free-city-of-danzig`): held at most 0% of any unit
- Free State of Fiume (`free-state-of-fiume`): held at most 0% of any unit
- Free Territory of Trieste (`free-territory-of-trieste`): held at most 0% of any unit
- FUSSR of Transcaucasia (`fussr-of-transcaucasia`): held at most 3% of any unit
- General Government of Warsaw (`general-government-of-warsaw`): held at most 2% of any unit
- Georgia (`georgia`): held at most 2% of any unit
- German occupation of Italy (`german-occupation-of-italy`): held at most 8% of any unit
- Germany-Luxembourg condominium (`germany-luxembourg-condominium`): held at most 0% of any unit
- Gibraltar (`gibraltar`): held at most 0% of any unit
- Government of South Russia (`government-of-south-russia`): held at most 2% of any unit
- Governorate of Montenegro (`governorate-of-montenegro`): held at most 6% of any unit
- Guernsey (`guernsey`): held at most 0% of any unit
- Independent State of Croatia (`independent-state-of-croatia`): held at most 40% of any unit
- Isle of Man (`isle-of-man`): held at most 0% of any unit
- Italian Islands of the Aegean (`italian-islands-of-the-aegean`): held at most 2% of any unit
- Jersey (`jersey`): held at most 0% of any unit
- Klaipėda Region (`klaipeda-region`): held at most 4% of any unit
- Лихтенштеин (`liechtenstein`): held at most 0% of any unit
- Monaco (`monaco`): held at most 0% of any unit
- Mountainous Republic of the Northern Caucasus (`mountainous-republic-of-the-northern-caucasus`): held at most 1% of any unit
- Saar Protectorate (`saar-protectorate`): held at most 1% of any unit
- San Marino (`san-marino`): held at most 0% of any unit
- Slovak State (`slovak-state`): held at most 32% of any unit
- منطقة طنجة الدولية (`tangier-international-zone`): held at most 0% of any unit
- Territory of the Military Commander in Serbia (`territory-of-the-military-commander-in-serbia`): held at most 22% of any unit
- Ukraine (`ukraine`): held at most 19% of any unit
- Ukrainian SSR (`ukrainian-ssr`): held at most 17% of any unit
- Vatican City (`vatican-city`): held at most 0% of any unit

## YAML, after review

```yaml
- unit: cshapes-211
  matches:
    - polity: military-administration-in-belgium-and-northern-france
      kind: same-state
      why: "OpenHistoricalMap's \"Military Administration in Belgium and Northern France\" held 95% of CShapes's \"Belgium\" (its own unit), and 68% of it lay there (1 July, 1940–1944). Suggested by npm run suggest-crosswalk; reviewed by the maintainers on <date>."
- unit: cshapes-230
  matches:
    - polity: republic-of-the-rif
      kind: dependency
      why: "OpenHistoricalMap's \"Republic of the Rif\" held 61% of CShapes's \"cshapes-602\" (a dependency of \"Spain\"), and 67% of it lay there (1 July, 1922–1925). Suggested by npm run suggest-crosswalk; reviewed by the maintainers on <date>."
- unit: cshapes-325
  matches:
    - polity: italian-social-republic
      kind: same-state
      why: "OpenHistoricalMap's \"Italian Social Republic\" held 53% of CShapes's \"Italy/Sardinia\" (its own unit), and 94% of it lay there (1 July, 1944–1944). Suggested by npm run suggest-crosswalk; reviewed by the maintainers on <date>."
- unit: cshapes-339
  matches:
    - polity: german-occupation-of-albania
      kind: same-state
      why: "OpenHistoricalMap's \"German occupation of Albania\" held 100% of CShapes's \"Albania\" (its own unit), and 63% of it lay there (1 July, 1944–1944). Suggested by npm run suggest-crosswalk; reviewed by the maintainers on <date>."
    - polity: italian-protectorate-of-albania
      kind: same-state
      why: "OpenHistoricalMap's \"Italian protectorate of Albania\" held 100% of CShapes's \"Albania\" (its own unit), and 72% of it lay there (1 July, 1939–1943). Suggested by npm run suggest-crosswalk; reviewed by the maintainers on <date>."
```

## Trial: contested areas if every suggestion were accepted (83 pairs)

Administered per OpenHistoricalMap, legally recognized as another state's per CShapes, at least 10,000 km².
The largest area of each pair; "possibly" where only uncertain (month- or year-only) dates make it so.

| Administered by (OpenHistoricalMap) | Legally (CShapes) | Largest area | Years |
|---|---|---|---|
| Ukraine | Russia (Soviet Union) | 570,367 km² | 1918–1919 |
| Ukrainian SSR | Russia (Soviet Union) | 447,197 km² | 1919–1922 |
| Sweden–Norway | Norway | 300,488 km² | 1905–1905 |
| German Reich | Poland | 265,961 km² | 1919–1945 |
| West Germany | United States of America | 239,045 km² | 1949–1949 |
| Soviet Union | Poland | 199,031 km² | 1939–1945 |
| South Russian Government | Russia (Soviet Union) | 151,932 km² (possibly) | 1920–1920 |
| Ottoman Empire | France | 144,942 km² | 1920–1920 |
| Levant States | France | 144,338 km² | 1920–1920 |
| Belarusian People's Republic | Russia (Soviet Union) | 126,435 km² | 1918–1919 |
| State of Slovenes, Croats and Serbs | Austria-Hungary | 119,624 km² | 1918–1918 |
| Armenia | Turkey (Ottoman Empire) | 118,532 km² | 1920–1921 |
| Ottoman Empire | United Kingdom | 118,001 km² | 1920–1920 |
| Kingdom of Romania | Hungary | 114,064 km² | 1919–1920 |
| Czechoslovakia | Czechoslovakia | 108,151 km² | 1938–1939 |
| Independent State of Croatia | Yugoslavia | 103,296 km² | 1941–1945 |
| Denmark | United States of America | 102,196 km² | 1942–1944 |
| Kingdom of Iceland | United States of America | 102,196 km² | 1942–1944 |
| Transcaucasian Commissariat | Russia (Soviet Union) | 98,301 km² | 1917–1918 |
| Kingdom of Romania | Russia (Soviet Union) | 95,098 km² | 1919–1944 |
| State of Slovenes, Croats and Serbs | Hungary | 93,766 km² | 1918–1918 |
| Ottoman Empire | Bulgaria | 92,657 km² | 1900–1908 |
| British occupation zone in Germany | United States of America | 92,414 km² | 1945–1949 |
| British occupation zone in Germany | German Federal Republic | 92,396 km² | 1949–1949 |
| Kingdom of Serbia | Austria-Hungary | 84,988 km² | 1915–1918 |
| German Reich | Austria | 83,525 km² | 1938–1945 |
| Transcaucasian DFR | Russia (Soviet Union) | 72,532 km² | 1918–1918 |
| FUSSR of Transcaucasia | Russia (Soviet Union) | 72,390 km² | 1922–1922 |
| United Kingdom of Great Britain and Ireland | Ireland | 69,105 km² | 1921–1922 |
| Latvian Soviet Socialist Republic | Russia (Soviet Union) | 65,848 km² | 1940–1940 |
| Latvia | Russia (Soviet Union) | 65,135 km² | 1940–1940 |
| Crimean People's Republic | Russia (Soviet Union) | 62,878 km² | 1917–1918 |
| General Government of Warsaw | Russia (Soviet Union) | 61,688 km² | 1915–1916 |
| Territory of the Military Commander in Serbia | Yugoslavia | 57,016 km² | 1941–1944 |
| Georgia | Russia (Soviet Union) | 56,039 km² | 1918–1922 |
| SSR of Georgia | Russia (Soviet Union) | 56,034 km² | 1921–1922 |
| German Reich | Czechoslovakia | 54,736 km² | 1939–1945 |
| Lithuania | Russia (Soviet Union) | 52,999 km² | 1940–1940 |
| Lithuanian SSR | Russia (Soviet Union) | 52,998 km² | 1940–1940 |
| Soviet Union | Rumania | 50,781 km² | 1940–1940 |
| Government of South Russia | Russia (Soviet Union) | 45,650 km² | 1920–1920 |
| Estonia | Russia (Soviet Union) | 43,292 km² | 1918–1940 |
| Estonia SSR | Russia (Soviet Union) | 43,292 km² | 1940–1940 |
| Kingdom of Hungary | Rumania | 42,154 km² | 1940–1944 |
| Ottoman Empire | Austria-Hungary | 40,779 km² | 1900–1908 |
| Kingdom of Greece | Turkey (Ottoman Empire) | 39,225 km² | 1920–1924 |
| Mountainous Republic of the Northern Caucasus | Russia (Soviet Union) | 36,645 km² | 1918–1919 |
| Slovak State | Czechoslovakia | 32,783 km² | 1939–1945 |
| Revolutionary Catalonia | Spain | 31,966 km² | 1936–1937 |
| Reichskommissariat Belgien-Nordfrankreich | Belgium | 29,075 km² | 1944–1944 |
| Albania | Turkey (Ottoman Empire) | 28,914 km² | 1912–1912 |
| Ottoman Empire | Albania | 28,586 km² | 1913–1913 |
| Tsardom of Bulgaria | Yugoslavia | 27,592 km² | 1941–1944 |
| Russian Soviet Federative Socialist Republic | Turkey (Ottoman Empire) | 26,014 km² | 1918–1918 |
| Transcaucasian Commissariat | Turkey (Ottoman Empire) | 26,014 km² | 1918–1918 |
| Transcaucasian DFR | Turkey (Ottoman Empire) | 26,014 km² | 1918–1918 |
| 점령지 연합군 정부 | Italy/Sardinia | 25,438 km² | 1943–1944 |
| German occupation of Italy | Italy/Sardinia | 24,773 km² | 1943–1945 |
| Tsardom of Bulgaria | Greece | 21,236 km² | 1941–1944 |
| Armenia | Turkey (Ottoman Empire) | 16,716 km² | 1918–1920 |
| Armenia | Russia (Soviet Union) | 16,076 km² | 1918–1920 |
| Armenia | Russia (Soviet Union) | 16,076 km² | 1920–1921 |
| State of Slovenes, Croats and Serbs | Austria | 16,011 km² | 1918–1918 |
| SSR of Armenia | Russia (Soviet Union) | 16,001 km² | 1921–1922 |
| Czechoslovak Republic | Hungary | 15,774 km² | 1945–1947 |
| French Republic | Germany (Prussia) | 15,655 km² | 1918–1919 |
| Levant States | Turkey (Ottoman Empire) | 15,557 km² | 1920–1920 |
| Syrian Federation | Turkey (Ottoman Empire) | 15,557 km² | 1922–1924 |
| State of Aleppo | Turkey (Ottoman Empire) | 15,539 km² | 1920–1922 |
| Kingdom of Montenegro | Austria-Hungary | 14,845 km² | 1915–1918 |
| Finland | Russia (Soviet Union) | 14,589 km² | 1918–1944 |
| German Reich | France | 14,503 km² | 1940–1945 |
| Governorate of Montenegro | Yugoslavia | 14,185 km² | 1941–1943 |
| German occupation of Albania | Yugoslavia | 13,991 km² | 1943–1944 |
| Italian protectorate of Albania | Yugoslavia | 13,991 km² | 1941–1943 |
| Ukraine | Poland | 13,664 km² | 1918–1919 |
| Kingdom of Hungary | Czechoslovakia | 13,465 km² | 1939–1944 |
| Italy | Yugoslavia | 12,907 km² | 1941–1943 |
| Military Administration in Belgium and Northern France | France | 12,499 km² | 1940–1944 |
| Reichskommissariat Belgien-Nordfrankreich | France | 12,499 km² | 1944–1944 |
| German occupation of Italy | Yugoslavia | 12,205 km² | 1943–1945 |
| Russian Soviet Federative Socialist Republic | Finland | 10,943 km² | 1917–1920 |
| German Reich | Yugoslavia | 10,381 km² | 1941–1945 |
