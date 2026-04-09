# Dansk Stamtræ – Danish Family Tree Vocabulary

## Min Familie (My Family)

Fill in the `___` with your family members' names to practise!

> 🇵🇱 **Polish speakers:** look for the expandable sections throughout this document — they show how Danish compares to Polish and explain shared roots.

```mermaid
graph TD
    %% ═══════════════════════════════
    %% PATERNAL SIDE – fars side
    %% ═══════════════════════════════

    FF["👴 farfar<br>(father's father)<br>⚡ side-specific<br>Navn: ___"]
    FM["👵 farmor<br>(father's mother)<br>⚡ side-specific<br>Navn: ___"]

    FARBROR["👨 farbror / onkel<br>(father's brother)<br>⚡ side-specific<br>Navn: ___"]
    FASTER["👩 faster / tante<br>(father's sister)<br>⚡ side-specific<br>Navn: ___"]

    %% ═══════════════════════════════
    %% MATERNAL SIDE – mors side
    %% ═══════════════════════════════

    MF["👴 morfar<br>(mother's father)<br>⚡ side-specific<br>Navn: ___"]
    MM["👵 mormor<br>(mother's mother)<br>⚡ side-specific<br>Navn: ___"]

    MORBROR["👨 morbror / onkel<br>(mother's brother)<br>⚡ side-specific<br>Navn: ___"]
    MOSTER["👩 moster / tante<br>(mother's sister)<br>⚡ side-specific<br>Navn: ___"]

    %% ═══════════════════════════════
    %% PARENTS – forældre
    %% ═══════════════════════════════

    FAR["👨 far<br>(father)<br>Navn: ___"]
    MOR["👩 mor<br>(mother)<br>Navn: ___"]

    %% ═══════════════════════════════
    %% ME, SPOUSE & SIBLINGS
    %% ═══════════════════════════════

    MIG["🧑 MIG<br>(me)<br>Navn: ___"]
    AEGTE["💍 ægtefælle<br>(spouse)<br>🔄 gender-neutral<br>Navn: ___"]

    KAERESTE["kæreste<br>(boyfriend / girlfriend)"]
    FORLOVEDE["forlovede<br>(fiancé / fiancée)"]
    SAMLEVER["samlever<br>(live-in partner)"]
    PARTNERNODE["partner"]
    MAND["👨 mand<br>(husband)"]
    KONE["👩 kone<br>(wife)"]

    BROR["👦 bror<br>(brother)<br>Navn: ___"]
    SOESTER["👧 søster<br>(sister)<br>Navn: ___"]

    %% ═══════════════════════════════
    %% SIBLINGS' SPOUSES
    %% ═══════════════════════════════

    SVOGER["👨 svoger<br>(brother-in-law)<br>🔄 either direction<br>Navn: ___"]
    SVIGERINDE["👩 svigerinde<br>(sister-in-law)<br>🔄 either direction<br>Navn: ___"]

    %% ═══════════════════════════════
    %% SPOUSE'S PARENTS – svigerforældre
    %% ═══════════════════════════════

    SVIGERFAR["👴 svigerfar<br>(father-in-law)<br>🔄 no side distinction<br>Navn: ___"]
    SVIGERMOR["👵 svigermor<br>(mother-in-law)<br>🔄 no side distinction<br>Navn: ___"]

    %% ═══════════════════════════════
    %% COUSINS – same word either side
    %% ═══════════════════════════════

    FAETTER1["👦 fætter<br>(male cousin)<br>🔄 either side<br>Navn: ___"]
    KUSINE1["👧 kusine<br>(female cousin)<br>🔄 either side<br>Navn: ___"]
    FAETTER2["👦 fætter<br>(male cousin)<br>🔄 either side<br>Navn: ___"]
    KUSINE2["👧 kusine<br>(female cousin)<br>🔄 either side<br>Navn: ___"]

    %% ═══════════════════════════════
    %% CHILDREN – børn
    %% ═══════════════════════════════

    SOEN["👦 søn<br>(son)<br>Navn: ___"]
    DATTER["👧 datter<br>(daughter)<br>Navn: ___"]

    %% ═══════════════════════════════
    %% CHILDREN'S SPOUSES
    %% ═══════════════════════════════

    SVIGERSOEN["👨 svigersøn<br>(son-in-law)<br>🔄 no side distinction<br>Navn: ___"]
    SVIGERDATTER["👩 svigerdatter<br>(daughter-in-law)<br>🔄 no side distinction<br>Navn: ___"]

    %% ═══════════════════════════════
    %% GRANDCHILDREN – børnebørn
    %% ═══════════════════════════════

    BARNEBARN1["👶 barnebarn<br>(grandchild)<br>🔄 no gender distinction<br>Navn: ___"]
    BARNEBARN2["👶 barnebarn<br>(grandchild)<br>🔄 no gender distinction<br>Navn: ___"]

    %% ═══════════════════════════════
    %% STEPFAMILY – stedfamilie
    %% ═══════════════════════════════

    STEDFAR["👨 stedfar<br>(stepfather)<br>Navn: ___"]
    STEDMOR["👩 stedmor<br>(stepmother)<br>Navn: ___"]
    STEDSOEN["👦 stedsøn<br>(stepson)<br>Navn: ___"]
    STEDDATTER["👧 steddatter<br>(stepdaughter)<br>Navn: ___"]

    %% ═══════════════════════════════
    %% RELATIONSHIPS
    %% ═══════════════════════════════

    FF --> FAR
    FM --> FAR
    FF --> FARBROR
    FF --> FASTER

    MF --> MOR
    MM --> MOR
    MF --> MORBROR
    MF --> MOSTER

    FAR -->|"forældre"| MIG
    MOR -->|"forældre"| MIG
    FAR --> BROR
    FAR --> SOESTER

    SVIGERFAR --> AEGTE
    SVIGERMOR --> AEGTE

    MIG ---|"💍"| AEGTE

    AEGTE -.- KAERESTE
    AEGTE -.- FORLOVEDE
    AEGTE -.- SAMLEVER
    AEGTE -.- PARTNERNODE
    AEGTE -.- MAND
    AEGTE -.- KONE

    SOESTER --- SVOGER
    BROR --- SVIGERINDE

    FARBROR --> FAETTER1
    FASTER --> KUSINE1
    MORBROR --> FAETTER2
    MOSTER --> KUSINE2

    MIG -->|"barn / børn"| SOEN
    MIG -->|"barn / børn"| DATTER

    SOEN --> BARNEBARN1
    DATTER --> BARNEBARN2

    SOEN --- SVIGERDATTER
    DATTER --- SVIGERSOEN

    STEDFAR -.->|"sted-"| MIG
    STEDMOR -.->|"sted-"| MIG
    MIG -.-> STEDSOEN
    MIG -.-> STEDDATTER

    %% ═══════════════════════════════
    %% STYLING
    %% ═══════════════════════════════

    classDef grandparent fill:#E8D5B7,stroke:#8B7355,color:#3B2F1E
    classDef parent fill:#B5D8E8,stroke:#4A7C8F,color:#1A3A4A
    classDef me fill:#FFD700,stroke:#B8860B,color:#3B2F1E,stroke-width:3px
    classDef sibling fill:#C5E1A5,stroke:#689F38,color:#2E4A1A
    classDef child fill:#FFAB91,stroke:#E64A19,color:#3B1A0A
    classDef inlaw fill:#CE93D8,stroke:#7B1FA2,color:#2A0E3A
    classDef step fill:#FFCC80,stroke:#EF6C00,color:#3B2200
    classDef cousin fill:#A5D6A7,stroke:#388E3C,color:#1B4D1E
    classDef grandchild fill:#EF9A9A,stroke:#C62828,color:#3B0A0A
    classDef partnerAlt fill:#fffdf2,stroke:#F9A825,stroke-dasharray:5 5,color:#5D4A00
    classDef spouseTerm fill:#FFE97A,stroke:#F9A825,stroke-dasharray:5 5,color:#3B2F1E

    class FF,FM,MF,MM grandparent
    class FAR,MOR parent
    class MIG,AEGTE me
    class KAERESTE,FORLOVEDE,SAMLEVER,PARTNERNODE partnerAlt
    class MAND,KONE spouseTerm
    class BROR,SOESTER sibling
    class SOEN,DATTER child
    class SVIGERFAR,SVIGERMOR,SVOGER,SVIGERINDE,SVIGERSOEN,SVIGERDATTER inlaw
    class STEDFAR,STEDMOR,STEDSOEN,STEDDATTER step
    class FAETTER1,KUSINE1,FAETTER2,KUSINE2 cousin
    class BARNEBARN1,BARNEBARN2 grandchild
    class FARBROR,FASTER,MORBROR,MOSTER sibling
```

---

## Symbolforklaring (Legend)

| Symbol / style | Meaning |
|----------------|---------|
| ⚡ | **Side-specific** – Danish distinguishes paternal vs. maternal side |
| 🔄 | **No distinction** – same word regardless of side or direction |
| ─── | Marriage / partnership |
| ┄┄┄ | Step-relationship (*stedfamilie*) |
| Dashed border, mid-yellow | Gender-specific married terms: *mand* (husband) / *kone* (wife) |
| Dashed border, pale | Alternative partner terms – use whichever fits your situation |

---

## Øvelse (Practice)

Try filling in sentences about your family:

- Min farfar hedder ___.
- Min mormor hedder ___.
- ___ er min farbror.
- Min ægtefælle hedder ___.
- Christians mor er min ___ (svigermor).

---

## Ordliste (Vocabulary Summary)

### ⚡ Side-specific words (unique to Danish)

| Danish | English | Which side? | Literally |
|--------|---------|-------------|-----------|
| farfar | grandfather | paternal | *fader* + *fader* |
| farmor | grandmother | paternal | *fader* + *moder* |
| morfar | grandfather | maternal | *moder* + *fader* |
| mormor | grandmother | maternal | *moder* + *moder* |
| farbror | uncle | father's brother | *fader* + *broder* |
| faster | aunt | father's sister | *fader* + *søster* |
| morbror | uncle | mother's brother | *moder* + *broder* |
| moster | aunt | mother's sister | *moder* + *søster* |

<details>
<summary>🇵🇱 Dla mówiących po polsku — odpowiedniki w języku polskim (For Polish speakers — Polish equivalents)</summary>

Polish originally made the same paternal/maternal distinction as Danish — and some terms survive, though they are fading from everyday use:

| Danish | English | Polish equivalent | Status in Polish |
|--------|---------|-------------------|-----------------|
| farfar | paternal grandfather | **dziadek** (no side distinction) | Polish uses one word for both sides |
| mormor | maternal grandmother | **babcia** (no side distinction) | Polish uses one word for both sides |
| farbror | father's brother | **stryj / stryjek** | Traditional; *wujek* increasingly used for all uncles |
| morbror | mother's brother | **wuj / wujek** | Common; the distinction is still understood |
| faster | father's sister | **ciotka / stryjenka** | *Ciotka* is general; side-specific forms are rare today |
| moster | mother's sister | **ciotka** | Same word as for father's sister in modern Polish |

**Spouses of aunts and uncles** also had their own terms — most now forgotten:

| Relation | Danish | Traditional Polish | Modern Polish |
|----------|--------|--------------------|---------------|
| Father's brother's wife | (faster's counterpart's wife) | **stryjenka / stryjna** | ciotka |
| Father's sister's husband | (no special term — just *mand*) | **pociot / wuj pociot** | wujek |
| Mother's brother's wife | (no special term — just *kone*) | **wujenka** | ciotka |

*Pociot* is the old Polish word for a relative by marriage rather than blood (*pociotek* = affinal kin). Calling your father's sister's husband *wujek* is universally understood today, but strictly speaking *wujek* belongs to the mother's side — the same side-confusion that Danish avoids entirely by simply saying *mand* (husband) with no special term needed.

**Key insight:** Danish *preserved* the old Indo-European side-specific system and made it systematic with compounds. Polish *started* with the same system but has largely simplified it over time — much like English did, just less completely. As a Polish speaker, the logic of the Danish system should feel familiar even where the words look different.

</details>

### Etymologi (Etymology)

All eight side-specific terms are **transparent compounds** — you can hear exactly who they describe:

- **far / fader** = father (Old Norse *faðir*)
- **mor / moder** = mother (Old Norse *móðir*)
- **bror / broder** = brother (Old Norse *bróðir*)
- **søster** = sister (Old Norse *systir*)

So *faster* is literally *fader* + *søster*, contracted over centuries. The same logic builds the entire system.

English once had the same precision — *faðu* (paternal aunt) and *modrige* (maternal aunt) — but lost it, collapsing everything into the borrowed French/Latin "aunt" and "uncle". Danish kept the original Germanic distinctions intact.

<details>
<summary>🇵🇱 Dla mówiących po polsku — korzenie słów (For Polish speakers — word roots)</summary>

The Danish root words are **cognates** of everyday Polish words — they descend from the same Proto-Indo-European ancestors, just shaped differently over ~4000 years:

| PIE root | Danish | Polish | English |
|----------|--------|--------|---------|
| *ph₂tḗr* | **fader** (→ far) | **ojciec** | father |
| *méh₂tēr* | **moder** (→ mor) | **matka** | mother |
| *bʰréh₂tēr* | **broder** (→ bror) | **brat** | brother |
| *swésōr* | **søster** | **siostra** | sister |
| *suh₁nús* | **søn** | **syn** | son |

So when you read *faster* = *fader* + *søster*, you are looking at the same roots as Polish *ojciec* and *siostra* — just in their North Germanic form. The sounds drifted, the meaning stayed.

</details>

### 🔄 Same word – no side distinction

| Danish | English | Note |
|--------|---------|------|
| svoger | brother-in-law | spouse's brother OR sister's husband |
| svigerinde | sister-in-law | spouse's sister OR brother's wife |
| fætter | male cousin | from either side |
| kusine | female cousin | from either side |
| barnebarn | grandchild | any gender |
| onkel | uncle | generic (informal) |
| tante | aunt | generic (informal) |

### 💍 Partner / relationship status (all gender-neutral)

| Danish | English | Note |
|--------|---------|------|
| ægtefælle | spouse | married partner (gender-neutral) |
| mand | husband | gender-specific |
| kone | wife | gender-specific |
| kæreste | boyfriend / girlfriend | most common everyday term |
| forlovede | fiancé / fiancée | engaged partner |
| samlever / samboer | live-in partner / cohabitant | unmarried, living together |
| samlevende | cohabiting | used as an adjective ("we are samlevende") |
| papirløst ægteskab | common-law marriage | literally "paperless marriage" — very common in Denmark |
| partner | partner | formal / younger usage, borrowed from English |
| min fyr | my guy | informal, specifies male partner |
| min pige | my girl | informal, specifies female partner |
