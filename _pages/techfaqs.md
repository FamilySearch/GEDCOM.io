---
title: Technical FAQs
permalink: /techfaqs/
toc: true
toc_label: "Questions on this Page"
toc_sticky: true
---
# Names

## How do I record nicknames?

Use the `NICK` part type under the [PERSONAL_NAME_STRUCTURE](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#PERSONAL_NAME_STRUCTURE):

```
1 NAME Bill /Miller/
2 NICK Bill
2 SURN Miller
```

The name type `AKA` can also be used to indicate that a `NAME` structure is not the primary name.

```
1 NAME William /Miller/
2 GIVN William
2 SURN Miller
1 NAME Bill /Miller/
2 TYPE AKA
2 NICK Bill
2 SURN Miller
```

It is also possible to presented the nickname inline with the other name parts:

```
1 NAME William "Bill" /Miller/
2 GIVN William
2 NICK Bill
2 SURN Miller
```

## How do I record a preferred name among given names?

In many customs a person is given a series of given names, where one of them (often not the first one)
is the name the individual will commonly be known by.

For example, the Wikipedia entry for [German name](https://en.wikipedia.org/wiki/German_name) explains:

> It is common to give a child several given names, one of them intended for everyday use and known as
> the "Rufname" ("appellation name" or "call name").  This _Rufname_ is often underlined on official documents,
> as it is sometimes the second or third name in the sequence of given names on official record,
> even though it is the given name in daily use from childhood.

FamilySearch GEDCOM 7.0 and earlier GEDCOM versions including 5.5.1 do not explicitly define a standard way
to denote this concept, and so a variety of mechanisms have been used by implementations over time.  For example,
for the name "Amalie <u>Emmy</u> Noether", some implementations might use an extension tag such as `_RUFNAME`:

```
1 NAME Amalie Emmy /Noether/
2 GIVN Amalie Emmy
2 _RUFNAME Emmy
2 SURN Noether
```

Such extensions can, however, result in loss of data since they are not standardized and so can be dropped
by other implementations.  A more interoperable form using only standard tags is:

```
1 NAME Emmy /Noether/
2 GIVN Emmy
2 SURN Noether
1 NAME Amalie Emmy /Noether/
2 TYPE birth
2 GIVN Amalie Emmy
2 SURN Noether
```

The above example denotes that the second form is the actual birth name, but the first form was also used by
the person.  Although the specification does not define any semantics to the order among NAME structures,
some implementations are known to infer that the first NAME occuring is a "preferred" one to use
for display.

## How do I deal with names that have multiple representations in different scripts?

Some cultures use multiple scripts to represent the same names.  For example, a Korean
name may have three forms that are all in active use in genealogical records:
Hangul (the modern script), Hanja (the Sino-Korean characters used in historical records),
and Romanized (for international interoperability). These can be represented using `NAME`.`TRAN`
as follows, where the lack of a space in the first two forms is intentional:

```
1 NAME /신/정구
2 LANG ko
2 GIVN 정구
2 SURN 신
2 TRAN /愼/靜九
3 LANG ko-Hani
2 TRAN /Sin/ Jeong-gu
3 LANG ko-Latn
```

Japanese names also use multiple scripts, often needing
representations in Kanji (historical/standardizing characters), Hiragana or
Katakana (for pronunciation), and Romaji (Latin script), such as:

```
1 NAME /山田/太郎
2 LANG ja
2 GIVN 太郎
2 SURN 山田
2 TRAN /やまだ/たろう
3 LANG ja-Hira
2 TRAN /Yamada/ Tarō
3 LANG ja-Latnare
```

Chinese names similarly have multiple forms.

Vietnamese genealogical records—particularly older family registers
(*gia phả*)—were historically recorded using Chữ Hán or Chữ Nôm
(Sino-Vietnamese characters). Modern documentation relies on the
Latin-based Chữ Quốc ngữ. Providing both ensures historical accuracy
while maintaining modern readability.

```
1 NAME /Nguyễn/ Văn Nam
2 LANG vi
2 GIVN Văn Nam
2 SURN Nguyễn
2 TRAN /阮/文南
3 LANG vi-Hani
```

Mongolian records often require transitioning between the modern
Cyrillic alphabet and the traditional, vertical Mongolian script.
Additionally, because Mongolian names typically utilize a patronymic
rather than a true inherited family surname, capturing the exact
script representations is vital for accurate record-keeping.

```
0 @i5@ INDI
1 NAME /Дамдины/ Сүхбаатар
2 LANG mn-Cyrl
2 GIVN Сүхбаатар
2 SURN Дамдины
2 TRAN /ᠳᠠᠮᠳᠢᠨ ᠤ/ ᠰᠦᠬᠡᠪᠠᠭᠠᠲᠤᠷ
3 LANG mn-Mong
```

Note: In this example, the patronymic is placed within the surname
slashes and tagged with `SURN` to align with common software display
conventions, while mn-Cyrl and mn-Mong designate the Cyrillic and
Traditional Mongolian scripts respectively.

# Dates and Ages

## How do I record a date without a year?

All dates in the `DateValue` datatype must have a year. Thus, you cannot use yearless dates as `DateValue`s.

However, you can add any date information as a `PHRASE`:

```
2 DATE
3 PHRASE March 3rd (year unknown)
```

You might also consider bounding the year if possible:

```
2 DATE BET 1820 AND 1840
3 PHRASE March 3rd (year unknown)
```

## How do I record a time given in words?

Times in the `Time` datatype use a 24-hour clock, so a time known only in words, such as "early in the morning",
cannot be a `TIME` payload, and FamilySearch GEDCOM 7.0 has no `PHRASE` under `TIME`.

Instead, put the time in the date's `PHRASE`:

```
1 BIRT
2 DATE 12 SEP 1888
3 PHRASE early in the morning
```

## How do I record a regnal year?

A "regnal year" is a year in the reign of a sovereign, such as in "12 March, 5 Henry VIII"
meaning March 12 in the 5th year of the reign of Henry VIII.  Such dates commonly
appear in various types of historical records.

Regnal years do not warrant new calendars, however, since they do not define their own months
and do not span a full 12 months during the final year of the sovereign's reign.

Dates with regnal years can be used in a `PHRASE`:

```
2 DATE 12 MAR 1514
3 PHRASE 12 March, 5 Henry VIII
```

The actual year to use in the `DATE` payload can be looked up based on when the
sovereign began their reign.  For example, Henry VIII's reign began on 22 April 1509
so 12 March within the 5th year of his reign would be in 1514.

If the exact year of a given regnal year is not known, approximate dates with `BET`/`AND` or `ABT` can be used to indicate this uncertainty:

```
2 DATE ABT 553 BCE
3 PHRASE In the first year of Darius the son of Ahasuerus
```

## How do I record an ambiguous date range?

In GEDCOM 5.5.1, `BET` (between) was unambiguously defined as inclusive, where `BET JAN 1852 AND DEC 1852`
was explicitly defined to be synonymous with `BET 1 JAN 1852 AND 31 DEC 1852`.  However, `AFT` and `BEF`
were ambiguous, simply defined as "after" or "before" the specified date.  Users in some regions interpreted
`AFT JAN 1852` to mean after the *beginning* of January 1852 (synonymous with `AFT 1 JAN 1852`)
and others to mean after the *end* of January 1852 (synonymous with `AFT 31 JAN 1852`),
often with each believing their interpretation is the obvious linguistic
meaning and not thinking it is ambiguous.  Thus without knowledge of the user's intent,
one cannot know which meaning was intended by the user.

FamilySearch GEDCOM 7.0 now uses "no earlier than" and "no later than" instead to define the meanings of
`AFT` and `BEF` to be consistent with the meanings used by `BET` and `AND`, and is inclusive of both previous
meanings.  Due to the earlier ambiguity, information migrated from GEDCOM 5.5.1 may still carry either meaning
from the original user.

When recording new information, an unambiguous date range should be used whenever possible.  For example,
if a birth record states that a legitimate child was born on 10 January 1852, then a marriage between the
parents should be recorded as `BEF 10 JAN 1852` rather than `BEF JAN 1852` or `BEF 1852` as many have
previously done.

Some sources simply record that an event occurred "by 1852", which typically means there is some
other event in 1852 that it was known to have occurred before.  If no further information is provided,
then the date might simply be entered as `BEF 1852`, but would more unambiguously be entered as
`BEF 31 DEC 1852`, since the former would leave the possibility that it was entered by a 5.5.1 user
who meant `BEF 1 JAN 1852`.

## How do I record an event inferred from another event?

A record of one event sometimes implies another. A christening, for example, implies a birth on or before the
christening date. Record the inferred event with what the other record supports, cite that record, and say in a
note how the inference was reached:

```
1 BIRT
2 DATE BEF 3 MAR 1801
2 NOTE Inferred from the christening on 3 March 1801.
2 SOUR @S1@
```

## How do I record the calendar that an age applies to?

When a person has events recorded in the contexts of multiple calendars within their lifetime, such
as `JULIAN` and `GREGORIAN`, or `FRENCH_R` and `GREGORIAN`, their age may have been be calculated
(and recorded) differently depending on the calendar. 

Dates in GEDCOM can have a calendar in the payload, but ages cannot, leading to the question of how
gedcom can store the calendar associated with an age.

One intent of the `AGE` structure is to express the age as it was listed in some source document.
When a `DATE` and an `AGE` are associated with the *same* event, applications reading the GEDCOM file
can infer that the calendar of the `AGE` is the same as the calendar of the `DATE`, especially if
a `SOURCE_CITATION` is provided for the event.

If a source document listed an age without a date, but a user or application has a way to calculate
an estimated date based on the age and calendar used by the source document, then the calendar can
be stored with a calculated date:

```
0 @I1@ INDI
1 BIRT
2 DATE JULIAN 1 SEP 1752
1 CHR
2 DATE CAL GREGORIAN 14 OCT 1752
2 AGE 1m 2d
1 DEAT
2 DATE GREGORIAN 1 NOV 1752
```

In the following example, it is important to record the calendar associated with the age
since the actual date would vary:

```
0 @I2 INDI
1 NOTE The following two birthdates refer to the same day, in different calendars.
1 BIRT
2 DATE FRENCH_R 1 VEND 2
1 BIRT
2 DATE GREGORIAN 23 SEP 1793
1 NOTE If christening was recorded as "1m 10d", the date is different per calendar.
2 CONT "1m 10d" in Gregorian would be GREGORIAN 2 NOV 1793 or FRENCH_R 12 BRUM 2.
2 CONT "1m 10d" in French Republican would be GREGORIAN 1 NOV 1793 or FRENCH_R 11 BRUM 2.
1 CHR
2 DATE CAL FRENCH_R 11 BRUM 2
2 AGE 1m 10d
```

## Why can an attribute have an age?

One case is when the attribute has a clear start time; for example, educational degrees tend to be awarded at a measurable time:

```
1 EDUC Ph.D. in Computer Science
2 AGE 26y
```

Another case is when an attribute was expected to be temporary and observed at a particular time; for example, physical descriptions tend to be temporary:

```
1 DESC Mostly bald with bushy mustachios
2 AGE 38y
```

When birth date and date range of attribute are both known, `DATE` is generally better than `AGE`, but sometimes sources contain claims like "I earned my degree when I was 15" without clear dates, hence the provision of `AGE` for attributes.

## How do I record the age of an associated individual?

Roles of associated individuals such as witnesses can be provided with the `ASSO` structure,
which does not permit `AGE` as a substructure.  The most interoperable option, which
maximizes the chance that other applications will display and preserve the age, is to use
a `NOTE` structure:

```
2 ASSO @I2@
3 ROLE WITN
3 NOTE 29 years old
```

The `NOTE` structure does not provide a way for an application to reliably
detect the value as an age.  In the unlikely event that an application
needs such an ability, a relocated standard structure can be used.

```
0 HEAD
1 SCHMA
2 TAG _AGE http://gedcom.io/terms/v7/AGE
0 @I1@ INDI
1 BIRT
2 ASSO @I2@
3 ROLE WITN
3 _AGE 29y
```

# Parent-Child Relationships

## How do I record a stillborn child?

In some cultures, "stillborn" or a similar phrase appears in official records, but does not necessarily
distinguish between "born dead" and "died shortly after birth".  In other cultures, there is a clear
distinction between between the two.  GEDCOM 5.5.1 allows representing "stillborn" but did not formally
define the meaning or support explicitly expressing "born dead".  FamilySearch GEDCOM 7.0 redefined
the [LDS ordinance status](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#enumset-ord-STAT)
value "STILLBORN" to be unambiguously born dead, so born dead can be expressed as:

```
1 BAPL
2 STAT STILLBORN
```

However, this approach would require using an LDS tag even for non-LDS-related information and, furthermore,
some applications may not support the LDS ordinance tags, which makes this technique problematic.

The [FamilySearch GEDCOM 7.0 specification](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#TYPE)
uses "stillborn" in an example along the lines of:

```
1 BIRT
2 TYPE Stillborn
```

Like in GEDCOM 5.5.1, this approach still does not distinguish between "born dead" and "died shortly after birth".
It also a language-specific term (e.g., "stillborn" in English), and so cannot be reliably used by an
application to detect the concept of "stillborn".

The current recommendation is to use a `PHRASE` under the `AGE` at death:

```
1 DEAT
2 AGE 0d
3 PHRASE Stillborn
```

This approach still does not distinguish between "born dead" and "died shortly after birth".
While it uses a language-specific term (e.g., "stillborn" in English), the `AGE 0d` can be used
by applications to detect the more general "stillborn" concept where death may be before or shortly after birth.

## How do I record a miscarriage?

For researchers who want to include a miscarriage as a child in a family, we recommend a non-pointer `CHIL` if no details are known:

```
1 CHIL @VOID@
2 PHRASE Miscarried after 6 months
```

If there is more to say about the child, we recommend an `INDI` with `NO BIRT`:

```
0 @EX1@ INDI
1 NAME Roman /Hernandez/
1 NO BIRT
2 PHRASE Miscarried after 6 months
```

For researchers who want to record a miscarriage, but do not want to include the child in a family, we recommend a family event:

```
0 @F1@ FAM
1 WIFE @I1@
1 HUSB @I2@
1 EVEN
2 TYPE Miscarriage
2 DATE 13 JUN 1948
```

## How do I record illegitimate children?

This is one of many relationship situations with many possible technical complications, the best solutions to which are being discussed for possible revision in subsequent versions of FamilySearch GECDOM.

At present, the best available tool is `INDI.FAMC.PEDI`, one for each family:

```
0 @I1@ INDI
1 FAMC @F1@
2 PEDI BIRTH
3 PHRASE Illegitimate child
1 FAMC @F2@
2 PEDI BIRTH
3 PHRASE Born into this family, but not the father's own
```

Because the nature of `BIRTH` is unclear (is it about the biological progenitors of the child or the social family unit into which it is born?) and a topic some researchers have strong feelings about, either or both of the above may be recorded `PEDI OTHER` instead of `PEDI BIRTH` by some researchers.

## How do I provide a source citation for a parent-child relationship?

Neither the `FAMC` structure of an individual record nor the `CHIL` structure of a family record supports
having a `SOUR` citation as a substructure.  Today applications often put the `SOUR` directly under the
individual record or the family record, where it lacks specificity in terms of which family or individual
it applies to.

If the source applies to a birth or adoption, specificity can be maintained by placing the `SOUR` citation under an `INDI.BIRT` or `INDI.ADOP`,
as in the following example:

```
0 @I1@ INDI
1 BIRT
2 SOUR @S2@
2 FAMC @F3@
```

## How do I mark a parent-child relationship as confidential?

The standard `RESN` tag is used to mark data confidential but it is not a substructure under the `FAM.FAMC` or `FAM.CHIL` tags. You can implement a custom extension tag, perhaps `_RESN`, and add a `SCHMA` entry to indicate the extension has the same meaning as `RESN`:

```
0 HEAD
1 SCHMA
2 TAG _RESN https://gedcom.io/terms/v7/RESN
0 @I2@ INDI
1 FAMC @F3@
2 _RESN CONFIDENTIAL
0 @F3@ FAM
1 CHIL @I2@
2 _RESN CONFIDENTIAL
```

Note that with all confidential communications, it is important not only to mark the data as confidential but also to ensure that the recipient of the data understands in what cases they are to remove the confidential data and agrees to do so. `_RESN` communicates the confidential nature, but does not enforce the desired behavior.

## How do I record information about one parent?

Parent-child relationships are stored in the `INDI`.`FAMC` structure, which must point to a `FAM` not an `INDI`.
Additional details about that relationship are stored in its `PEDI` substructure.
To describe the relationship of an `INDI` to just one parent, make a `FAM` that has only one partner.

The following example indicates that `@I1@` was part of the family `@F1@`,
but at birth was only related to the mother, not the father.

```
0 @F1@ FAM
1 NOTE The family as it appeared later
1 CHIL @I1@
1 WIFE @I2@
1 HUSB @I3@
0 @I1@ INDI
1 FAMC @F1@
1 FAMC @F2@
0 @F2@ FAM
1 NOTE The birth coupling; not a "family" in the social sense
1 CHIL @I1@
1 WIFE @I2@
```

Certain additional information about specific aspects of a parent-child relationship can be provided in other structures:

- `ADOP`.`FAMC` indicates the parents involved in a child's adoption.

- `ASSO` with a family relationship `ROLE` -- including like `CHIL`, `FATH`, `MOTH`, and `PARENT` -- is for indicating a person acting in that role in a non-family context, such inside a `WILL` indicating relationships the will described for its beneficiaries or inside a `MARR` indicating guests who were present in the capacity of parents.

- `BIRT`.`FAMC` indicates the parents as pertaining to a child's birth.

- `SLGC`.`FAMC` indicates a recognition of a persons parents by the Church of Jesus Christ of Latter-Day Saints.

## How do I record surrogacy?

The specification notes that `INDI`.`FAMC`.`PEDI BIRTH` can be used to mean either "genetic parent"
or "social parent at time of birth", so applications should refrain from assuming it has
either meaning.  A `PEDI`.`PHRASE` is available but cannot represent separate values per parent.

Instead, a surrogate parent and donors can be recorded using `ASSO`.`ROLE`.`PHRASE` as in the following example:

```
0 @I1@ INDI
1 ASSO @I2@
2 ROLE MOTH
3 PHRASE Surrogate
1 ASSO @I3@
2 ROLE MOTH
3 PHRASE Egg donor
1 ASSO @I4@
2 ROLE FATH
3 PHRASE Sperm donor
```

In the above example, a child has a surrogate mother, an egg donor, and a sperm donor.

# Spousal Relationships

## How do I record an announced intent to marry?

Marriage banns, a public announcement, of intent to marry, in a church
or, in some places, a town hall, can be expressed using the `MARB` structure in GEDCOM.
Also, a newspaper may contain a public notice of an engagement
or marriage license and may serve a similar purpose.

Some parts of the world formally register the intention to marry as a civil
process separate from an ecclesiastical banns process.  For example,
in the Netherlands and Belgium, the civil requirement is known as "ondertrouw"
and is separate from the banns.

The choices in FamilySearch GEDCOM 7.0 are as follows (using "ondertrouw" as an example):

* Use `MARB`.`TYPE ondertrouw`: The GEDCOM specification description of
  `MARB` is "Official public notice given that 2 people intend to marry."
  and this description is not specifically ecclesiastical, but the name is
  "marriage bann" and so some applications might treat it as ecclesiastical.

* Use `MARL`.`TYPE ondertrouw`: The GEDCOM specification description of
  `MARL` is "Obtaining a legal license to marry." and this might be applicable
  to a civil registration requirement.

* Use `EVEN`.`TYPE ondertrouw`: A generic event structure is used when no
  more specific event type applies.  

When an ambiguity exists, applications should pick an appropriate tag above
and use `TYPE` as shown above, with an appropriate term, whether "ondertrouw"
or a similar term used in the relevant jurisdiction.  Using `EVEN` is more
likely to be preserved by programs that don't keep all event types, but using
`MARB` or `MARL` is more usable by applications that use marriage-related
events for hinting or display.

## How do I record polygamous families?

A `FAM` record should be used for each couple procreating or rearing offspring.
This may result in many `FAM` records for one social family unit.

A `FAM` record may also be used to represent the social family unit.
If it is desirable that all the spouses appear structurally equal, they may be linked using `ASSO` pointers with `ROLE SPOU` instead of `HUSB` and `WIFE` pointers.

Some applications may have more complete handling of `HUSB` and `WIFE` than they have for `ASSO`.

# Places

## How do I list two places in an emigration?

Use paired immigration/emigration events:

```
1 EMIG
2 PLAC Nice, Nice, Alpes-Maritimes, Provence-Alpes-Côte d'Azur, France
3 FORM City, Arrondissement, Department, Provence, Country
2 DATE 3 MAR 1903
1 IMMI
2 PLAC Manhattan, New York,  New York, USA
3 FORM Borough, City, State, Country
2 DATE 8 MAR 1903
```

## How do I record a place whose jurisdictional level is ambiguous?

Sometimes a source is found indicating a place but it is unclear what jurisdiction level was meant.
For example, if the record says "New York", does it refer to a state or a city? There are many
examples of such places in the world where the city and a larger jurisdiction have the same name,
such as "St. Louis" in Missouri being both a city and a county.

The `PLAC`.`FORM` structure in GEDCOM contains a list of jurisdictional titles, leading to the
issue in GEDCOM of how to represent a place name whose jurisdictional title could potentially
be any of two or more possibilities.  Simply not including a `FORM` with the specific place is
insufficient since `HEAD`.`PLAC`.`FORM` is used with any `PLAC` with no `FORM`.

One might attempt to use a `PLAC` with no `FORM` in a GEDCOM file with no `HEAD`.`PLAC`.`FORM`
since no version of GEDCOM has justified any assumption that levels have any specific meaning
(such as "City, County, State, Country") without a `FORM` explicitly indicating that. In spite
of that, some applications and users have incorrectly defaulted to assuming a `FORM` of 
"City, County, State, Country", and some applications even ignore any `FORM` substructures and
treat payloads with a smaller number of elements as if they had additional blank elements at
the end, leading to problems of interpretation of GEDCOM files.

A `PLAC`.`NOTE` could perhaps be used in such a case.

## How do I record a place whose larger jurisdiction is ambiguous?

Sometimes a source is found indicating a place but it is unclear what larger jurisdiction was meant.
For example, if a record says "Kansas City", it might be known that either Kansas City, Missouri
or Kansas City, Kansas was meant, but it might not be known which one.

Some GEDCOM files have put "or" into the `PLAC` payload, such as:

```
2 PLAC Kansas City, Missouri or Kansas, USA
3 FORM City, State, Country
```

Such an approach has issues:

* Some applications may interpret the "or" as being literally part of the jurisdiction name.
* It interferes with the ability to use other parts of a `PLACE_STRUCTURE` such as `MAP` and `EXID` in GEDCOM.
* Some applications may try to map a place name to a map location or other database entry even if no `MAP` or `EXID` are present, and such an entry interferes with this capability.
* Kansas City, Missouri is in Jackson county, and Kansas City, Kansas is in Wyandotte county,
  but the county cannot be cleanly described ("Kansas City, Jackson or Wyandotte, Missouri or Kansas, USA"
  is even more ambiguous as to the relationship between individual county names and state names).
* The word "or" is in English may lead to challenges of language translation.  For example if
  `PLAC`.`LANG` is present, is "or" in the indicated language?

Other users or applications might use separate event structures:

```
1 GRAD
2 DATE 1 JUN 1890
2 PLAC Kansas City, Jackson, Missouri, USA
3 FORM City, County, State, Country
1 GRAD
2 DATE 1 JUN 1890
2 PLAC Kansas City, Wyandotte, Kansas, USA
3 FORM City, County, State, Country
```

This avoids the issues with "or", and also allows separate source citations if needed.  However, it has its own issues:

* Some applications or reports might only retain the first entry, which may be misleading.
* The size of the GEDCOM file increases.
* It may imply that there were actually two separate events that were both correct, such as two graduations.

A `PLAC`.`NOTE` should be used in such a case:

```
2 PLAC Kansas City, , , USA
3 FORM City, County, State, Country
3 NOTE Kansas City, Jackson, Missouri, USA or Kansas City, Wyandotte, Kansas, USA
```

This approach allows the `LANG` (and any `TRAN` structures) of the `PLAC` payload to be
specified separately from the `LANG` (and any `TRAN` structures) of the `NOTE`.

# Miscellaneous

## How do I choose LANG payloads?

If you know the GEDCOM 5.5.1 language name, [FHISO has a look-up table](https://github.com/fhiso/legacy-format/blob/master/languages.tsv). You can also look at the lists embedded in the reference 5.5.1-to-7.0 converter program.

If you know the language you want, [r12a has a very flexible search function](https://r12a.github.io/app-subtags/).

You can also look through the [IANA registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) manually and assemble the appropriate tags as outlined in [BCP 47](https://tools.ietf.org/html/bcp47), though that's something of an expert-mode approach.

## How do I record the sex of an intersex person?

The enumerated value on the `SEX` tag in GEDCOM 7.0 was amended to include "X" to describe [intersex](https://en.wikipedia.org/wiki/Intersex) individuals:

```
0 @I1@ INDI
1 SEX X
```

Birth records in some jurisdictions use intersex as the sex value for a child who does not conform to the traditional biological definitions of male or female at birth.

The `SEX` tag is only for anatomical or biological sex at birth. For any related concept that might change and/or manifest later in life, an individual attribute should be used instead.

## How do I link to individual structures within a FamilySearch GEDCOM file?

Inside a GEDCOM file, pointers do this using the cross-reference identifiers. However, cross-reference identifiers are *not* durable across import-export cycles and should not be used outside of a GEDCOM file.

If you wish to reference a part of a FamilySearch GEDCOM file from outside that file, you should use one of the durable identifier structures: `UID`, `REFN`, or `EXID`. There is currently no standard way to do this, so any implementation will need to decide how the links will be navigated. 

## How do I flag a primary or profile photo?

There is no standard tag for this purpose in version 7.0.
The first [MULTIMEDIA_LINK](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#MULTIMEDIA_LINK) in a structure
is the "most-preferred" external object, but that does not necessarily mean it is either an image or a profile image.

As noted in the specification,

> The order of substructures of a single type indicates user preference, with the first substructure being the most-preferred value, unless a different meaning is explicitly indicated in the structure's definition.

The only "different meaning" in the current draft is for `FAM`.`CHIL`, where the specification says

> The order of the CHIL (children) pointers within a FAM (family) structure should be chronological by birth; this is an exception to the usual "most preferred value first" rule.


## How do I reference local files?

A `MULTIMEDIA_RECORD` uses `FILE` and `TRAN` structures to reference one or more files, which might be files
on a local filesystem, or might be remote files referenced by URL.  FamilySearch GEDCOM 7.0 permits local files
to be referenced in multiple ways, including:

* A `file:` URL with absolute path. Example: `FILE file:///path/to/file`
* A relative path with no URI scheme. Example: `FILE path/to/file`

Local `file:` URLs are not permitted in FamilySearch GEDZIP but are permitted in FamilySearch
GEDCOM 7.0 although they should be avoided in datasets that are expected to be shared on the web or with
unknown parties.

Relative paths, however, are permitted in both GEDCOM and GEDZIP files and so may be more convenient to
use in both cases.  Any tool that converts FamilySearch GEDCOM 7.0 to GEDZIP should convert local file URLs
to relative paths within the resulting GEDZIP file.

## How should I format source information?

A `SOURCE_RECORD` uses `AUTH`, `TITL`, and `PUBL` structures to contain source information, and
a `SOURCE_CITATION` adds a `PAGE` structure to contain where in the source the relevant material can be found.
The GEDCOM specification does not, however, state how to format the information in the payloads.

There exist multiple different standards for styles, any of which can be used with GEDCOM, including:

* [Evidence Explained](https://www.evidenceexplained.com/)
* [Chicago Manual of Style](https://www.chicagomanualofstyle.org/)

Both of these are widely used in genealogy at present, and using one of these two is generally recommended.

Since GEDCOM does not provide structures for each field included in common citations,
it is common to include multiple such fields formatted per some style guide
within a single structure's payload, such as including all publication information (publisher, city, date, etc) inside the `PUBL` structure.
It is in general not possible to programmatically distinguish among such fields within GEDCOM structure payloads.
Furthermore,
if two GEDCOM files are merged, there may be multiple styles used in the same file.

Support for better solutions are being discussed for possible revision in subsequent versions of FamilySearch GECDOM.

## How do I record the URL of a source?

While `EVENT_DETAIL` and `REPOSITORY_RECORD` both allow a URL to be placed in a `WWW` substructure,
`SOURCE_CITATION`, `SOURCE_RECORD`, and `SOURCE_REPOSITORY_CITATION` do not.

Some applications might put the source URL for an `EVENT_DETAIL` in a `WWW` substructure
in parallel to a `SOURCE_CITATION`. However, since there can be multiple source citations per event, this does not allow associating the URL
with a specific source citation.  Instead, the URL can be placed in the `PAGE` structure.  For example:

```
1 DEAT
2 DATE 14 DEC 1799
2 SOUR @FindAGraveSourceRecord@
3 PAGE Memorial: 1075, URL: https://www.findagrave.com/memorial/1075
```

Similarly, some applications might put the source URL for a `SOURCE_RECORD` in a `PUBL` substructure
as follows:

```
0 @S1@ SOUR
1 TITL Grave of George Washington
1 PUBL https://www.findagrave.com/memorial/1075
```

while others might put it in the `CALN` of a `SOURCE_REPOSITORY_CITATION` as follows:

```
0 @S1@ SOUR
1 TITL Grave of George Washington
1 REPO @FindAGraveRepositoryRecord@
2 CALN https://www.findagrave.com/memorial/1075
```

Note that unlike the `PAGE` structure, the `CALN` structure has no current recommendation about using
label: value pairs.


## How do I protect sensitive information?

Protecting sensitive information is a more complicated topic than this FAQ can fully address,
but a few guidelines can be given.

Be aware that once information is visible and understandable to another human or application,
you cannot keep them from sharing it more broadly than you desire.
You may be able to take legal action against them,
depending on the nature of the information and the laws available,
but cannot prevent them sharing.

The [`RESN`](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#RESN) structure can be used to indicate that part of the data in a dataset is considered to be confidential.
It is up to individual applications to decide what to do with that information,
but it is recommended that they facilitate [removing](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#removing-data) data that is marked with `RESN` when exporting a dataset.

If a dataset contains sensitive information and is being shared between users or applications,
it is recommended that encryption be used to prevent others from accessing the data.
Such encryption can be broadly broken into two types: secure channels and encrypted files.

A secure channel (for example, using TLS) can be established and the unencrypted data sent over it.
This has the advantage that the nature of the communication is encrypted so even the fact that the data sent contains GEDCOM-related data is invisible to outsiders.
It has the disadvantage that secure channels are general synchronous, requiring the sending and receiving applications to communicate directly and concurrently.

An encrypted file can be created, then shared over insecure channels (for example, using email)
or stored on insecure media (for example, on an external drive) and later decrypted to retrieve file contents.
The GEDZIP format allows encryption of contained file contents,
but does not encrypt file names or sizes and does not provide source authentication.
External techniques, such as authenticated encryption (for example, a scheme that combines passphrase-keyed encryption and message authentication codes),
can also be applied to a GEDZIP file
to provide a greater degree of security and greater guarantee of authenticity.
Both techniques have the advantage of flexibility in how the resulting files are used.
They have the disadvantage of being less secure than a secure channel,
both because they typically rely on human-memorable passphrases rather than large random keys
and because they typically persist for much longer, perhaps long enough for the encryption techniques they used to be compromised.
External encryption also has the disadvantage of requiring an external technique for communicating what encryption scheme was used,
which is not covered by the FamilySearch GEDCOM 7 specification.


## How do I store identification numbers?

The specification provides six things that broadly store identifiers for parts of GEDCOM data:

**Cross-reference identifiers** are intended to be purely internal tools for serializing pointers.
They generally cannot be maintained when datasets are merged,
meaning their value is effectively transient.

**`REFN`** and **`UID`** both identify structures, not subjects, and are created during research, not found in historical documents.
This makes them appropriate for describing elements of the current state of research.
`REFN` is provided by users and are well-suited to communicating between researchers about which part of the research is being discussed. 
`UID` is provided by an algorithm that guarantees uniqueness and are well-suited to programmatically tracking changes when merging forked research.

**`IDNO`** and **`EXID`** both identify historical subjects and both are defined by an external authority.
`IDNO` records a identifier used for a person during their life and may cite a historical source.
`EXID` appeals to a modern authority, identified by a URI, and does not imply that the subject had that identifier in during their life.

**`SSN`** is a somewhat odd case, having characteristics of both an `INDO` and an `EXID`.
Like an `IDNO`, it is an identifier used by the person during their life;
but it was issued by the Social Security Administration of the United States of America
who also maintains those identifiers in a current registry as unique identifiers.
The structure

```gedcom
1 SSN 123-45-6789
2 NOTE This is a placeholder for all substructures
```

could be said to imply two other structures:

```gedcom
1 IDNO 123-45-6789
2 TYPE SSN
2 NOTE This is a placeholder for all substructures
1 EXID 123-45-6789
2 TYPE urn:oid:2.16.840.1.113883.4.1
```

The type above is a URI maintaiend by ITU-T and ISO/IEC to identify [United States (US) Social Security Numbers (SSN)](https://oid-base.com/get/2.16.840.1.113883.4.1).

`SSN` being a GEDCOM structure type separate from `INDO` is an artefact of how GEDCOM 5.3 was presented:
the GEDCOM 5.3 specification stated that each `IDNO` issuing authority should have its own tag, using `SSN` as an example,
but no other authority-specific identifier tags were introduced.

As a guide for picking identifiers:

| Situation | Identifier type |
| --------- | --------------- |
| Used by a person when alive | `IDNO` |
| Defined in a database of identifiers | `EXID` |
| User-chosen identifier of a structure | `REFN` |
| Programmatic identifier of a structure within this datasets | Cross-reference identifier |
| Programmatic unique identifier of a structure across all datasets | `UID` |

