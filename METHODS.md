# Global Pulse by Flowing Digits — Methods

Global Pulse is a one-page overview of the world's last 30 days, set against the years before: a globe of conflict, natural disasters, health and internet outages, a few market gauges, and below it a comparison of countries (household pressure since 2005, news, illness). The page is free to read. This document explains how each visual is made, so that a reader, or an AI agent, can judge whether it is valid. The figures come from the public sources named here and at the foot of the page; the code and the processing details are not published.

How to cite: If you use these methods, figures or visuals, please credit: Global Pulse by Flowing Digits, https://globalpulse.flowingdigits.com/

© 2026 Flowing Digits. This text and the page's own design and wording: all rights reserved; you may quote them with credit. Data and text from the sources named keep their own licences: text adapted from Wikipedia stays under CC BY-SA 4.0, and material under a non-commercial licence stays non-commercial. Use for training AI models is reserved (also within the meaning of Article 4(3) of EU Directive 2019/790); reading, searching and quoting with credit are welcome.

Last reviewed: 26 December 2026

**Please read with this in mind.**
- Every figure is shown as its source publishes it and can be late, revised or wrong. Changes, ranges, indices and shares worked out from those figures are our own calculations, and can be wrong too. The page is offered as it is, with no guarantee that it is complete, current or free of errors.
- Nothing here is financial, medical, safety, travel or any other advice. Do not base a decision on it; go to the source, which each card links.
- Global Pulse is independent and non-commercial: no advertising, nothing sold, no paid access. It is not affiliated with, sponsored or endorsed by any source, organisation or company named. Names of indices, products and organisations belong to their owners and are used only to say what a figure is.
- Parts of the page are compiled with an AI assistant working to written rules: the lists of events drawn from the news, and the short summaries of news stories. The sections below say where. The statistical series (prices, wages, rates, disease, disaster and population data) are read from their sources by program; a few yearly world totals are entered from the reports named.
- **Corrections and rights.** If something is wrong, out of date, unfair to you, or uses your material in a way you object to, write to globalpulse@flowingdigits.com (or use "Suggest an improvement" at the foot of the page, which is also the place for a better source or a better way to count or show something). Proposals are welcome in the open as well: these Methods, the questions we would most like help with, and how a person or an AI agent can propose an improvement are at https://github.com/milansdigits/global-pulse. It will be looked at and, where right, corrected or taken down.

---

## 1. Globe — Conflict

**The globe in general.** The sphere shows coastlines and borders from Natural Earth (public domain, via world-atlas) and, in the night view, a picture of the Earth at night that Global Pulse made from NASA data (the next paragraph). Country names and capitals come from mledoze/countries (ODbL); populations from the World Bank (World Development Indicators, CC BY 4.0). About 60 small islands and city states, too small for the globe's coastlines, can be selected too: a click near one opens it. Their outlines come from a finer edition of the same map. Dated marks (attacks, protests, disasters, outbreaks, outages) fade with the days since they were last reported and are nearly invisible at 30 days. Every mark that stands for deaths is a circle whose **area** grows in proportion to the number of deaths, on **one scale shared by Conflict, Terre and Health**: a red, an orange and a green circle of the same size mean the same number of dead. The smallest circles are drawn at a minimum size so they stay visible.

**The cards on the globe.** A card opens for the mark, the area or the country under the pointer or the finger. It first gives only the main figures, each with a few words saying what it is, and the bars with their keys. Once a card has been opened with a click or a tap, each figure or section marked "+" can be opened in turn: there are the full wording, the notes on how the figure was reached and the link to its source. Where this document says "the card gives", part of it can be behind that "+". A country's card has a section each for what there is to say at the place clicked (malaria, oil, gas, coal, energy, tuberculosis, depending on the switches). On a wide screen a country's card stands beside the country, to its right where there is room, so that the outline stays in view.

**Marks on one spot.** Where two or more marks would stand on the same spot (two things placed on the middle of one country), they are not drawn over each other: the one with the most deaths keeps the spot and the others stand beside it, to the right, so a mark can be a little off its place. Wars and conflicts take part by their deaths of the last 12 months: beside one, a mark stands a short way from the middle of its circle. Shaded areas are not moved.

**The night view.** The picture of the Earth at night is our own, made from NASA data. It is not NASA's Black Marble map. *The lights:* for each point of the map, the middle value of 30 nightly pictures, 1 to 30 October 2026, taken by the VIIRS instrument on the Suomi NPP satellite and served by [NASA's Global Imagery Browse Services](https://nasa-gibs.github.io/gibs-api-docs/) (GIBS), part of NASA's Earth Science Data and Information System (ESDIS). Taking the middle of a month leaves out most of what shows on one night only. *The ground under them:* NASA Earth Observatory's [Blue Marble Next Generation](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/) picture for September 2004, darkened. Global Pulse combined the nightly pictures and coloured and toned the result by hand in an image editor. NASA's [data use guidance](https://www.earthdata.nasa.gov/engage/open-data-services-software-policies/data-use-guidance) says data from NASA-led missions are CC0 unless marked otherwise and asks that NASA be named as the source; the Blue Marble page asks for the credit "NASA Earth Observatory". We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS). On a computer, a larger copy of the same picture is fetched when the visitor zooms in; a phone keeps the smaller copy, so the lights look softer there up close.

**Weak spots of the night view.** Brightness and colour are a choice made by hand, not a measurement: the picture shows where lights are, not how much light there is. It was not made the way NASA made its 2012 and 2016 maps, so a difference from those maps is not growth or decline. It is one month: a light that burned through most of October 2026 is in it whether or not it is a town (gas flares, for example), and a place that was dark that month is dark. Settlements north of about 70° and the stations in Antarctica are faint or missing. The ground is from 2004.

The Conflict key counts events in the last 30 days: the wars and armed conflicts going on, plus the deadly attacks and deadly protests. Deaths are on each mark's card, and in the share of all deaths (below).

### Wars and armed conflicts (red circles)

**Shows.** Each ongoing war or armed conflict as a red circle placed roughly where the fighting mostly is (not on a front line). Its size is the number of people killed in about the last 12 months; how full its red is says how hard that falls on the people living there. The card gives the two as figures: deaths / 12 months, and deaths per 100,000 people / year.

**Source.** Wikipedia, [List of ongoing armed conflicts](https://en.wikipedia.org/wiki/List_of_ongoing_armed_conflicts) (CC BY-SA 4.0). The deaths are as given there; that page mostly cites the Uppsala Conflict Data Program (UCDP) and ACLED. Three of its four tables are drawn: major wars (10,000 or more deaths in the current or previous year), minor wars (1,000 or more) and conflicts (100 or more). The table of skirmishes and clashes (fewer than 100) is not drawn.

**Formula.**
- Deaths in about the last 12 months = this year's deaths so far, plus last year's deaths for the part of last year that still falls inside the 12 months (last year's total, pro rata). Where Wikipedia has no figure for this year yet, last year's whole figure is used.
- Deaths per 100,000 people a year = those 12-month deaths divided by the population of the countries where the fighting and the dying mostly are, times 100,000. Wikipedia lists every country involved in a war, which can be far wider than where people die (the Arab–Israeli wars list 15 countries; Myanmar's war lists India and China). For the larger wars the page therefore counts only the countries where the fighting mostly is; a war without such a choice counts every country listed. Where the fighting is confined to a small region of a large country, the page counts only that region's people: Kashmir (Indian-administered Jammu and Kashmir, Azad Kashmir and Gilgit-Baltistan, about 19.3 million) and Indonesia's Papua provinces (about 5.4 million). The card names whose people it counts, then lists every country involved.
- The fullness of the red is in proportion between the wars on the globe at the time: the war with the highest rate is drawn nearly solid, the one with the lowest nearly clear, and every other one in a straight line between them. The Conflict key names the highest and lowest rates of the day. A war with no population figure keeps a plain soft fill.

**Adjustments.** Populations are World Bank figures for the latest year, except the two regions above. Kashmir: India's Technical Group on Population Projections for Jammu and Kashmir, 2024, plus Pakistan's 2017 census for Azad Kashmir and Gilgit-Baltistan. Papua: Statistics Indonesia's 2020 census for what were then the provinces of Papua and Papua Barat (now six provinces). The pinned card names the figure and its source. A country Wikipedia lists that has no World Bank figure (for example a territory that is not a member state) is left out of the rate. Circles are placed by hand-checked positions for the larger wars, otherwise on the first country listed.

**Independent estimates (dashed circle).** Wikipedia's figures mostly come from counts of deaths reported incident by incident. In some wars few deaths are ever reported that way, and the count falls far short. Where good independent estimates exist, the war gets a dashed circle around its own: its radius is halfway between the sizes the low and the high estimate of deaths over about a year would have on the same area scale (for Ukraine's range below, that stands for about 245,000), and the war's own circle then has no solid outline, so the two are not confused. The estimate is shown beside Wikipedia's figure, not mixed into it: the circle, its rate, its fill and the share of all deaths still use Wikipedia's figure. The card gives the range, and the pinned card says where each part comes from and links to it. The estimates are written in by hand from the original sources and checked at each data refresh. So far three wars have one, each with its own window, which the card names:
- Russo-Ukrainian war, about 200,000 to 295,000 soldiers' deaths in about a year to autumn 2026, the sum of two groups. Civilians are not included for now: we have not yet confirmed that the terms of the civilian count we would use allow it to be shown here.
  - Russian soldiers, about 190,000 to 250,000. [Mediazona](https://en.zona.media/article/2026/11/23/casualties_eng-trl) (CC BY-SA 4.0), an independent Russian news outlet working in exile and mainly paid for by its readers, with Meduza, estimates about 530,000 dead by the end of 2025 and 720,000 or more by autumn 2026, from Russia's death registrations and inheritance cases. The difference, about 190,000 in nine months, is our own subtraction; about 250,000 is that pace over a year. As a check, the [UK government](https://www.gov.uk/government/speeches/evidence-shows-russia-continues-to-incur-catastrophic-losses-for-minimal-gains-in-an-unsustainable-war-uk-statement-to-the-osce) (Open Government Licence v3.0) put Russian deaths in 2025 at up to 200,000.
  - Ukrainian soldiers, about 11,000 to 43,000. The low end is the soldiers [UALosses](https://ualosses.org/en/soldiers/) names as dead with a date of death in the last 12 months; the high end adds those it lists as missing in about the same year.
- Sudanese civil war, 73,000 to 90,000 violent deaths in 2025. Uppsala and PRIO researchers (Vesco, Deniz, Randahl, Brosché and Öberg, at Uppsala University and the Peace Research Institute Oslo) corrected the Uppsala Conflict Data Program's count for deaths that were never reported, using a model built from a survey of the people who code that data, published in the Journal of Conflict Resolution (CC BY 4.0) and explained [in The Conversation](https://theconversation.com/sudans-death-toll-in-2025-could-be-as-high-as-100-000-how-we-did-the-count-292159): most likely about 80,000, with a 90% chance of 73,000 to 90,000. As a check, the [UCDP](https://ucdp.uu.se/downloads/) data (CC BY 4.0) add up to about 75,000 for Sudan in 2025 (our sum). Wikipedia's figure for 2025 is about 22,000. Most of the difference is the El Fasher massacre, late October to December 2025. These figures count only deaths from violence, not from hunger or disease.
- Congolese conflicts, 7,737 to 10,000 or more in 2025. This is not an independent estimate but Wikipedia's own range for the year: the low end is its count of reported deaths, the page's usual figure; the high end is 10,000 or more, from the UN and news reports it cites. We found no independent estimate for the whole of eastern Congo; the one household survey of violent deaths (North and South Kivu, February to September 2025) rests on too few recorded deaths to use. Myanmar has no dashed circle: no source we found counts more deaths than Wikipedia's figure, though the UN and ACLED both say the true toll is higher.

**Weak spots.**
- Wikipedia's figures are edited by volunteers, mix sources (UCDP, ACLED, governments, NGOs) and are updated irregularly. The current-year column often lags, so the 12-month figure can undercount, especially early in a year.
- Death tolls in several wars are disputed or known to be incomplete (for example Gaza, Ukraine and Russia, Sudan, Ethiopia). The page shows the figure Wikipedia gives, not a judgement between sources.
- Sudan's and Congo's dashed circles are for the year 2025, not the last 12 months, so they compare a different window with the war's own circle. Sudan's gap is mostly one massacre (El Fasher, late October to December 2025) that falls mostly outside the last 12 months; for 2026 no estimate of the undercount has been published. Congo's high end mixes UN and news reports with the government's own figures, which are those of a party to the war, and is open-ended ("10,000 or more").
- The dashed circle rests on estimates, and estimates of this kind differ widely. Mediazona and Meduza's estimate of Russian deaths more than doubled between their May and November 2026 reports, when new data showed the missing had been undercounted. Lists of named dead (UALosses, Mediazona's own named list) are floors and fill in months late; not everyone listed as missing is dead. Civilian deaths, in Ukraine and in Russia's border regions, are not in the estimate, so it is lower than the war's full toll. A dashed circle is drawn only where such estimates exist, so wars without one are not necessarily counted more fully.
- The fullness of the red is relative to the wars shown that day: it compares wars with each other, not with a fixed standard, and can change when a war joins or leaves the list.
- The rate depends on which countries' people are counted. That choice is ours and is named on each card.
- The two regional populations are older and rougher than the World Bank's national figures (a projection, and censuses from 2017 and 2020), and they are taken from different national sources. They are good enough to place a war on the scale, not for precise comparison.

### Conflicts in the news (highlights)

**Shows.** Wars and armed conflicts that were in this week's news, with the people reported killed in the past 7 days. Where the news item matches a war already on the globe, the war's circle gets a highlight and the news line is added to its card; otherwise it gets a circle of its own, sized by the deaths of the week.

**Source.** International news outlets (see "The month's top stories" in section 7). Each entry links to the report it is based on.

**Formula and adjustments.** A short list (usually five to seven) is updated at each refresh from the news. The number of people killed is the number a named source reports; when no source gives a number, none is shown; the rule is that the page does not estimate one. These lists, and the attacks and protests below, are compiled at each refresh by an AI assistant following the page's written rules; each entry links to the report it rests on. An AI assistant can misread a report: the link is there so the reader can check.

**Weak spots.** "This week's news" reflects what the outlets read for the page covered; a war that the international press ignores will not be highlighted. Weekly death counts in news reports are early and often revised.

### Deadly attacks (red dots)

**Shows.** Attacks that killed at least one person outside battles between armed forces in the last 30 days: bombings, shootings, stabbings, rammings, and massacres of civilians by armed groups or individuals, including inside a war zone. Size = people killed, on the shared deaths scale.

**Sources.** Wikipedia's "List of terrorist incidents in [year]" (CC BY-SA 4.0), plus attacks reported in the news that the list does not have yet. Places are found with OpenStreetMap (ODbL); a place that cannot be found is drawn at its country's centre.

**Adjustments.** The death toll is the one reported; the page does not say who is alleged to have carried out an attack, because that is an allegation until a court decides.

**Weak spots.** Coverage depends on the Wikipedia list and the news outlets read; attacks in places with little international coverage are under-represented. Early death tolls change. Whether an event counts as an "attack" or as part of a battle is a judgement.

### Deadly protests (red dots)

**Shows.** Protests and strikes in the last 30 days at which people were killed, with the reported death toll. Protests without a reported death are not drawn.

**Source.** News reports, each linked on the card.

**Adjustments.** When the same protest is reported again with new wording or a higher toll, the newest report replaces the older one, so a protest is not counted twice.

**Weak spots.** Depends on news coverage; tolls at protests are often disputed between authorities and organisers. The figure is the one the linked source gives.

### Share of all deaths (Conflict)

**Shows.** The heading "Of every 100 deaths:" above the keys, and the Conflict key's share of all deaths in a year (for example 0.3%), as the figure the key starts with. Its open panel says what that is: about 64 million people die in a year, of every cause. On a phone, where the keys are in the menu, a small line under the globe repeats the heading and the three keys' shares, each in its key's colour and faded while that key is switched off; a tap on it opens the menu.

**Sources.** All deaths: United Nations, World Population Prospects 2024, medium projection for the current year (via [Our World in Data](https://ourworldindata.org/grapher/number-of-deaths-per-year); CC BY 3.0 IGO). War deaths: the page's own 12-month figure from Wikipedia (above).

**Formula.** The sum of the wars' deaths in about the last 12 months, divided by all deaths in a year.

**Weak spots.** Only the wars' 12-month figure is counted: deaths in attacks and protests are not added, because their window is 30 days and the two windows are not added up. The world total is a projection, not a count. Indirect deaths of war (hunger, disease) are not in it.

---

## 2. Globe — Terre

The Terre key counts natural events in the last 30 days.

### Natural disasters (orange marks)

**Shows.** Earthquakes, tropical cyclones, floods, droughts, volcanoes and wildfires of the last 30 days. A volcano's dot has a little smoke that drifts to the right and fades (it stands still where less motion is asked for); the smoke is a sign only and says nothing about the eruption. Each mark keeps its own measure: magnitude for earthquakes, peak wind and path for cyclones (one symbol for tropical storms and hurricanes, larger with stronger wind; it turns anticlockwise north of the equator and clockwise south of it), area for droughts, and the alert level and people exposed for the rest. An orange or red alert gets a ring. Where deaths are reported, an orange ring is drawn on the deaths scale shared with Conflict and Health, except for floods: a flood with deaths is a small downward-pointing triangle of about the size of a flood's dot, not sized by its deaths, which are on its card.

**Sources.**
- [GDACS](https://www.gdacs.org/), the Global Disaster Alert and Coordination System of the European Commission's Joint Research Centre and UN OCHA (CC BY 4.0; indicative only, not for decisions): the events, their alert levels (green, orange, red), positions, cyclone paths and drought areas.
- [USGS](https://earthquake.usgs.gov/) PAGER (public domain): people exposed to strong shaking from earthquakes.

**Which events.** Earthquakes of magnitude 6 and up, plus any weaker earthquake that GDACS gave an orange or red alert (one that affected people). Cyclones, floods, volcanoes and droughts at every alert level. Wildfires only at orange or red (green wildfire alerts are hundreds of small fires). Droughts start switched off.

**People and deaths.** Only reported or modelled numbers are shown; nothing is estimated by the page.
- Floods: deaths and people displaced, as GDACS compiles them from news reports.
- Cyclones: people in hurricane-strength winds (Category 1 or above), or else in tropical-storm winds, from GDACS's wind model. There is no death count in that source.
- Earthquakes: people exposed to strong shaking or worse (intensity VI and above), from USGS PAGER. No death count.
- Droughts: no per-event people figure exists in the source; none is shown.

"Exposed" means in a cyclone's storm winds or an earthquake's strong shaking, or displaced by a flood. It does not mean harmed.

**Weak spots.** GDACS is an automatic alert system: alert levels and exposure are model-based and early. Few events have a death toll, so the key does not add up deaths (the card says how many events have one). Disasters in the last 30 days are not a typical month. Earthquake and cyclone exposure figures are upper bounds of who could have been affected.

### Share of all deaths (Terre)

**Shows.** The Terre key's share of all deaths in a year (about 0.06%).

**Sources.** EM-DAT, the international disaster database of CRED, UCLouvain (via [Our World in Data](https://ourworldindata.org/natural-disasters)): deaths from natural disasters, averaged over 2016–2025 (about 40,000 a year). All deaths as in section 1.

**Formula.** The ten-year average of disaster deaths divided by all deaths in a year.

**Weak spots.** EM-DAT's count includes extreme heat and cold; without them the average would be well under half. Heat deaths are themselves hard to count and vary greatly between years. One large earthquake can dominate a ten-year average.

---

## 3. Globe — Health

The Health key counts deadly outbreaks in the last 30 days. Food crisis, malaria and tuberculosis are switched off at first.

### Deadly outbreaks (green marks)

**Shows.** Outbreaks with at least one reported death in the current event, from reports published in the last 30 days. An outbreak with fewer than 1,000 reported deaths is a small green dot; from 1,000 deaths on it is the larger green sign, a ring with short spikes (the owner's rule, since 19 December 2026). Both grow a little with the deaths. The card gives the deaths and cases since the outbreak began and the countries affected. An outbreak that a notice reports for several countries, with figures for each, has a mark on each of those countries: its shape and size follow that country's deaths, and a country with cases and no reported death has the smallest dot, a little fainter. Such a mark's card gives the country's own figures first, then the outbreak's, and once opened every country's. Where there is more than one report on an outbreak, the opened card also draws its course: the cases and the deaths as each report gave them, by the day the figures were as of.

**Sources.** First, [WHO Disease Outbreak News](https://www.who.int/emergencies/disease-outbreak-news) (CC BY-NC-SA 3.0 IGO), figures taken from the notices. Second, since 19 December 2026, the [public health event updates of the European Centre for Disease Prevention and Control (ECDC)](https://www.ecdc.europa.eu/en/public-health-events) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), read by an AI assistant at the refresh. Where an ECDC update gives figures for the same outbreak as of a later day than WHO's latest notice, the card shows ECDC's figures and says so. An outbreak with a reported death that WHO has not covered is added from ECDC's update. A card links every source it uses, and may add a sentence, in our own words, on what ECDC reports beyond the notice (cases in other countries, for example). Looked at on 19 December 2026 and not used: the weekly bulletin of WHO's Regional Office for Africa (its terms allow non-commercial use with credit, but its latest edition was then two months old) and Africa CDC's reports (no terms of use were found on its site, which says "all rights reserved").

**Formula and adjustments.** One entry per outbreak, from its latest notice. Deaths and cases are those the notice gives for this event (not a total since an earlier year, not a global total for the disease). Each new or changed entry is compared with the notice at the refresh before it is kept. Where both sources report the same outbreak, the figures as of the later day are shown; where the day is the same, WHO's. ECDC's figures replace the notice's only for an outbreak with one mark: an outbreak with a mark on each country keeps the notice's own figures, so that the countries still add up. From ECDC, the rule is to use updates about one outbreak with a place, with figures no older than about two months, and not its monthly overviews of a disease across the world or its surveillance reports for Europe; and to give its facts in our own words. A mark sits at the centre of its country (of the most affected one, where the notice gives no figures per country). The figures per country are read from the notice by an AI assistant at the refresh; they are shown only when they add up to the notice's totals; otherwise the outbreak keeps one mark. The points of an outbreak's course are the agencies' own cumulative figures: one per WHO notice, and one from ECDC's updates for a week without a notice; the card says whose figures the course holds. Those shown on 19 December 2026 were read from the earlier notices and updates by an AI assistant that day; from then on, each new notice turns the figures checked at the refresh before it into a point. A notice that counted differently (suspected cases, or two countries together) is left out of the course, and the card says where the course starts.

**Weak spots.** WHO publishes Disease Outbreak News selectively and after a delay; many outbreaks (for example seasonal cholera, dengue or measles in many countries) are never the subject of a notice. COVID-19 and endemic diseases such as malaria are not treated as outbreaks. Suspected and confirmed counts may be mixed as the notice mixes them. A country-centre position is not where cases are. An outbreak's course has only as many points as there are reports, at uneven distances, and none between them. WHO and ECDC can count on different days and in slightly different ways, so a course that holds both can show small steps that are not real. ECDC watches the world for what may reach Europe and does not cover every outbreak; its updates often rest on national authorities' statements, sometimes as the media reported them. ECDC's updates are read by an AI assistant at the refresh, not by a program, so a new update can be missed until a later refresh. The step at 1,000 deaths is sharp: an outbreak just under it and one just over it look very different. The figures per country can have different cut-off days, as the notice gives them, and a country can carry a mark of this layer without a death reported there.

### Food crisis (sand areas)

**Shows.** Areas in crisis, emergency or famine on the IPC scale (phases 3, 4 and 5), in sand; emergency and famine are drawn stronger. The card gives the people in that phase or worse, the phase and the period. The key counts countries, not people.

**Source.** [Integrated Food Security Phase Classification (IPC)](https://www.ipcinfo.org/), acute food insecurity country datasets, through the Humanitarian Data Exchange (HDX).

**Formula and adjustments.** The latest IPC analysis for each country, current or projected period as the IPC publishes it. Analyses whose period ended long ago are left out. Neighbouring areas are merged into one outline for drawing; the people figure of a merged area is the sum of its parts.

**Weak spots.** The IPC covers only countries that run IPC analyses (several dozen); countries outside it (and those covered only by other systems, such as FEWS NET or national systems) show nothing, which does not mean no hunger. Countries are analysed at different times, so periods differ. Projections are forecasts. Phases describe an area's overall situation, and famine classifications in particular can be disputed or delayed by lack of access.

### Malaria (muted green areas)

**Shows.** Where malaria kills: shaded where the estimated death rate is at least 1 per 100,000 people a year, stronger from 50 per 100,000. Pointing at an area gives the estimate there, in words: 50 or more among the hardest hit, 10 or more high, 3 or more moderate, below that low.

**Source.** [Malaria Atlas Project](https://data.malariaatlas.org/maps) (malariaatlas.org), modelled *P. falciparum* mortality rate for 2024, release August 2025 (CC BY 3.0). This is the newest release with deaths; the later release has cases only.

**Formula and adjustments.** MAP's grid of deaths per person, read at a quarter of a degree (about 25–30 km) for the areas and half a degree (about 55 km) for the card values, converted to deaths per 100,000 people a year and merged into outlines.

**Weak spots.** A modelled estimate from surveys and clinic reports, with wide uncertainty where data are sparse. Only *P. falciparum* (behind nearly all malaria deaths); MAP maps no deaths for *P. vivax*. A yearly figure for 2024, not the last 30 days. Coarse cells mix towns and countryside.

### Tuberculosis (country cards)

**Shows.** With Health and its tuberculosis switch on, a country's card on the globe shows its tuberculosis deaths per 100,000 people a year (2024) and a column down the card's right edge with 20 years of history (2004–2024): faint box = the 20-year range, body = the last 5 years, thin line = their low to high outside the body, bright line = the latest year.

**Source.** WHO, [Global tuberculosis report 2025](https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data) and its country burden estimates (CC BY 4.0).

**Formula.** WHO's estimate of deaths from tuberculosis per 100,000 people, including deaths among people with HIV. The column uses **one logarithmic scale for every country**: from 0.1 per 100,000 (the floor; the few countries that report less sit at the bottom) to the highest any country had in the 20 years (Djibouti, 658 in 2004), with faint lines at 1, 10 and 100. The higher the latest rate sits on that scale, the redder the body and the line, from lilac and white near the bottom to full red near the top.

**Weak spots.** These are WHO estimates, not counts; WHO revises the whole series each year, so past values can change. Uncertainty is wide where deaths are not well registered. Places WHO counts inside another country have no line.

### Share of all deaths (Health)

**Shows.** The Health key's share of all deaths in a year (about 3.4%), with one line per cause in its open panel.

**Sources and figures (rounded).**
- Outbreaks: measles about 95,000 (WHO and US CDC estimate, November 2025), dengue about 12,000 (WHO fact sheet) and cholera about 6,000 (WHO global situation report), all for 2024.
- Hunger: deaths from protein-energy malnutrition, 2021, WHO Global Health Estimates (via [Our World in Data](https://ourworldindata.org/grapher/deaths-from-malnutrition-ghe)), about 196,000.
- Malaria: about 610,000 in 2024, WHO [World malaria report 2025](https://www.who.int/teams/global-malaria-programme/reports/world-malaria-report-2025).
- Tuberculosis: about 1.23 million in 2024 (people with HIV included), WHO Global tuberculosis report 2025.

**Formula.** The sum of the lines, divided by all deaths in a year (section 1).

**Weak spots.** The years differ (2021 for hunger, 2024 for the rest). The outbreak line covers only three diseases. Malnutrition is also a contributing cause of many deaths recorded under other causes, so the hunger line is narrow. COVID-19 is left out: the deaths still reported to WHO are too partial to use.

---

## 4. Globe — Digital

### Internet outages and shutdowns (teal lightning bolts)

**Shows.** Nationwide and regional internet outages in the last 30 days, as teal lightning bolts. Each flickers every few seconds, like a failing light; one that has ended fades with age. In the Digital view (a test, below) the country's own colour flickers instead, on the same beat, with no mark of its own (a black bolt marked it until 19 December 2026); there a click or a tap on the country opens its card, which lists its outages with their days. Sized by reach (national or part of a country) and by how long the outage lasted, not by people. Called a "shutdown" only when the cause given is a government order.

**Source.** [Cloudflare Radar](https://radar.cloudflare.com/outage-center) outage annotations (CC BY-NC 4.0). The card names the cause where Radar gives one. An outage of a country or region that Radar did not list is added when [NetBlocks](https://netblocks.org/), a group that measures internet connectivity, reported it: an AI assistant adds it from NetBlocks' public report, in a few words of our own and with a link to the report. Its card names NetBlocks as the source. Internet users per country: World Bank population times the ITU share of people using the internet.

**Adjustments.** Outages of a single network or platform are left out (they are not shown on the page). An outage added from a NetBlocks report is left out when Radar lists the same country within a day of it. For an added outage only the day is known: it is drawn at the smallest size for its reach and its card gives no length. Radar's own description of an outage is not reproduced; the facts and the link are given.

**Weak spots.** The added outages rest on an AI assistant's reading of a report, and on its judgement of whether a country or a part of one was affected; the rule is that a report without a measurement behind it (a power cut alone, a single platform restricted) is not added. The candle "Countries with an outage" counts Radar's outages only, so it can show fewer than the globe. Radar sees a large drop in traffic, not how many people lost access. The card therefore gives the country's number of internet users only as an upper bound, and the page does not add these up. Radar's coverage is better in some countries than others; short or local cuts may be missed. In the Digital view an outage of one region flickers the whole country, or the whole mainland or island the region lies in, because that map has no shapes for regions: more land flickers than was out.

### Sea passages (teal circles with a cross)

**Shows.** Ten narrow sea passages that much of the world's shipping goes through: Strait of Malacca, Taiwan Strait, Strait of Gibraltar, Strait of Hormuz, Bosporus, Cape of Good Hope, Suez Canal, Bab el-Mandeb, Øresund and Panama Canal. In the usual view they are switched off when the page opens; the switch is beside the Digital button. In the Power view (below) they have a key of their own and are switched on when that view opens. Each is a small teal circle with a cross in it. The cross is the same size for all; the fill and the ring change:

- **filled, with the cross cut out:** about as many ships as usual are passing (less than 15% away from the usual);
- **the cross alone inside a larger dotted teal ring:** 15% or more fewer than usual, up to 50% (the card writes the shortfall in teal);
- **the cross alone inside a larger red ring:** more than 50% fewer than usual (the card writes the shortfall in red);
- **filled, with an extra ring around it:** 15% or more more than usual.

The card gives the ships a day as "now / usual", for all ships and for each kind with its own icon (tankers, container ships, bulk carriers, other cargo ships), and how many main naval bases lie within 500 km. For the Strait of Hormuz it adds a second count from another source.

**Sources.** Ship counts: [IMF PortWatch](https://portwatch.imf.org/), run by the International Monetary Fund with the University of Oxford, which estimates the daily number of ships through each passage from the position signals ships send out (collected through the UN Global Platform). The IMF's terms for its statistical data allow it to be published with the source named. Second count for Hormuz: the [Hormuz Ship Monitor](https://hormuz.data-tracking.net/) (its own data, CC BY 4.0). Naval bases near the sea passages: a list of main bases compiled by an AI assistant from general knowledge up to mid-2026, not taken from an official register.

**Formula.** "Other cargo ships" are PortWatch's general cargo ships and its roll-on/roll-off ships together. Now = the average number of ships a day over the latest 30 days on record. Usual = the average number of ships a day over the years 2019 to 2025. The difference between the two, rounded to a whole per cent, decides the fill and the ring. Distance is measured in a straight line over the Earth's surface from one point chosen for each passage.

**Adjustments.** None to the counts. The usual is an average of several years, not of the last twelve months, so that a long disruption does not become the new normal.

**Weak spots.**
- A ship with its transponder switched off, or in an area where signals are jammed, is not counted. For Hormuz the two sources differ widely (in early December 2026, about 2 ships a day against about 24 crossings a day); they count in different ways and the page cannot say which is nearer the truth. The mark's fill follows PortWatch alone.
- The Hormuz Ship Monitor is not an official body and the page does not know who runs it. It began in March 2026, describes its own counts as lower bounds where signals are jammed, and has a gap in coverage before late July 2026.
- The usual years include the pandemic and, for some passages, years that were already disrupted (the Bosporus since 2022, the Red Sea route since late 2023). Their usual is therefore lower than before those disruptions, and the Cape of Good Hope's higher traffic probably includes ships that avoid the Red Sea.
- No adjustment for the season: 30 days are compared with a whole-year average.
- The steps at 15% and 50% are our choice, and a mark changes at them with a small change in the count: a passage at 50% fewer has the dotted ring, one at 51% the red ring.
- The list of naval bases has not been checked against an official source. Which bases count as "main" is the assistant's judgement; some may be missing, closed or wrongly placed. The number says how many are near, not how strong any navy is.
- One point stands for each passage, though some are hundreds of kilometres long, so the 500 km circle is rough.
- PortWatch's figures arrive some days late; the card gives the dates covered.
- The kinds are PortWatch's own sorting of ships. Small numbers (under one ship a day) are averages of a few ships over the 30 days.

### Power view (the atom beside the globe switch; a test)

**Shows.** A second view of the globe. Selecting the atom beside the globe switch opens it: the usual keys, the panels, the economy bar, the everyday moments and the night image step aside, and five keys take their place: oil, gas, coal, nuclear and renewable. Below them, on the bottom line, are a key for the sea passages (above), in their own teal, and a key for critical minerals, in green. Each of the five leads with that source's share of all the energy the world used in the latest year the source has figures for, which is 2024. Of the five, oil, gas and coal have layers on the globe so far. Oil has known oil, presumed oil, producing fields and oil pipelines; gas has the same four of its own; coal has known coal and coal mines. The minerals have two: in the ground, and refineries. Each is described below. When the view opens, oil's four layers and the sea passages are switched on, and gas, coal and the minerals are switched off; their keys switch them on. A key switches its layers off and, at the next click, back on as they were; two quick clicks on a key switch all of its layers on. The "+" beside the oil, gas and coal keys opens a short panel for that fuel alone: its share, and what each of its marks means; the ones beside the sea passages and the minerals explain their marks. Nuclear and renewable show their share and have nothing to switch yet. On a phone the small line under the globe gives the five shares in this view, under the heading "Of all the energy the world uses:". The globe switch, or the atom again, leads back to the usual view, with its keys, its panel and its night image as they were left.

**Source.** [US Energy Information Administration](https://www.eia.gov/international/data/world), International Energy Statistics: the world's total energy consumption by source. A work of the United States government.

**Formula.** Each source's energy divided by the energy of the five together, in the agency's own units, rounded to a whole percent.

**Adjustments.** The agency's "petroleum and other liquids" is called oil here, and its "renewables and other" is called renewable. The five added up differ from the agency's own world total by a fraction of a percent; the shares are of the five added up.

**Weak spots.**
- This is a test.
- How large each share comes out depends on how electricity that is not made by burning something is counted. In the agency's figures for 2024, a kilowatt-hour from a nuclear plant counts about three times the energy of a kilowatt-hour from water, wind or sun. Counts that scale water, wind and sun up in the same way give renewables a clearly larger share, and every other source a smaller one.
- We have not found the agency's own notes on what its renewable figure holds. Its size is close to the electricity made from renewables plus biofuels, which suggests that firewood, charcoal and dung burned for cooking and heating are not counted.
- "Oil" is the agency's "petroleum and other liquids", which holds more than crude oil.
- Rounded shares need not add up to exactly 100.
- A share is of the energy used in one year. The layers on the globe show oil, gas and coal in the ground, fields, mines and pipelines. The two are not measured against each other.

### Oil in the ground (soft cyan and sky blue patches)

**Shows.** Where oil lies in the ground, in two layers that can be switched on separately or together. They are part of the Power view (above) and do not show in the usual view; their switches are beside the Oil key, and both are switched on when the Power view opens.

- **Known oil (cyan patches):** oil that has been found and not yet produced.
- **Presumed oil (sky blue patches, with wider, softer edges):** oil that has not been found, but that geologists estimate is there.

Each area is a geologic province: a region whose rocks share one history, such as a basin. The more oil a province holds for its size, the stronger its colour: faintest from 1,000 barrels per square kilometre, strongest from 1,000,000. A province under 1,000 is not drawn in that layer. The patches have no outlines. Their edges fade out, and neighbouring provinces and the two layers run into each other. That is a choice of drawing, made because the figures are estimates for whole regions; the fading itself is not data. Where gas is switched on as well, the colours of oil and gas run together (see "Where oil and gas lie together" under Gas in the ground, below). The province under the pointer gets a thin outline, which is the area its figures are for.

The card gives the province's name, its known and presumed oil in barrels and per square kilometre, and the oil already produced where the source gives it. A click on land opens the country's card. In the Power view it begins with the country's own oil (below) and then names the province under the click, with its amount, in a line that opens to that province's figures.

**Produced since (the bar on the card).** Where there is a figure for it, the card also shows one bar (simplified on 22 December 2026). Its track, in a pale tint of the oil's colour, is the oil as it was seen then: known first, then presumed, paler still. On the track lies a thinner bar in the oil's full colour: what has been produced since, up to 2025. If it stops inside "known", part of the known oil has been produced. If it runs past "known", more has come out than was known to be there; where it runs past the whole track, the part beyond is white: more was found later, or the fields proved larger. Oil produced before the figures were taken is no longer in the bar; the opened section gives it in words. A key under the bar names its parts in a word each (produced, known, presumed; "beyond" for the white part). Since 22 December 2026 a closed section in the Power view shows only its bar and that key; the amounts, the years, and how the figure was reached ("as counted", or an estimate) are in the opened section. A section for which there is no bar shows its amount instead. A striped bar marks a rough estimate.

**A country's own oil (on the country's card in the Power view; a test since 22 December 2026).** The sources give oil per geologic province, not per country, so this figure is our own sum and not a published one. Every province a country reaches gives it a part of its known and of its presumed oil, in proportion to the part of the province's area that lies in the country; a stretch of sea counts for the country whose coast is nearest. The card shows the same simple bar with its key and, opened, the amounts, how the sum was made and which provinces weigh most in it. What the country has produced since 1996 is the US Energy Information Administration's count of the country's own output of crude oil; it is shown for the countries for which that count could be told apart from their neighbours' in the figures held (about half of them so far), and a bar without that part has no such figure yet. Canada's is left out, because most of its output is from oil sands, which the survey's figures leave out. The United States is summed from its own figures (known oil per state, presumed oil per province and in federal waters), and its output is counted.

The United States is put together differently, because the world assessment leaves it out and no public source gives its known oil per province. There, presumed oil is drawn per geologic province and known oil per state, so one place can lie in both; the card then names both and gives each its own line and source. In federal waters (off Alaska, off the Pacific coast, in the Gulf of Mexico and off the Atlantic coast) both layers are per province.

**Sources.**
- **The world outside the United States:** [U.S. Geological Survey](https://doi.org/10.5066/P9RMSU2R), World Petroleum Assessment 2000: the outlines of the world's geologic provinces and, for each province the survey assessed, its totals. It is a work of the United States government, published with no use constraints. The survey took the known oil from commercial records of oil fields dated 1996; the presumed oil is its own estimate, published in 2000.
- **United States, presumed oil on land and in state waters:** the U.S. Geological Survey's [1995 National Assessment of United States Oil and Gas Resources](https://doi.org/10.3133/cir1118) (Circular 1118), its table of oil not yet found per province, as understood at the start of 1994.
- **United States, federal waters:** three reports of the [U.S. Minerals Management Service](https://www.boem.gov/oil-gas-energy/96-0033) (today the Bureau of Ocean Energy Management), all as of January 1995: Alaska (OCS Report MMS 96-0033), the Pacific coast (MMS 97-0019) and the Gulf of Mexico and Atlantic (MMS 99-0034). They give the oil not yet found per province and, for the Gulf of Mexico and the waters off California, the reserves and the oil already produced.
- **United States, known oil per state:** the [US Energy Information Administration](https://www.eia.gov/dnav/pet/pet_crd_pres_a_EPC0_R01_mmbbl_a.htm)'s proved reserves of crude oil at the end of 1995, state waters included. The states' outlines are from the US Census Bureau.
- **Produced since:** the US Energy Information Administration's yearly figures for crude oil produced, per country ([International Energy Statistics](https://www.eia.gov/international/data/world)) and, for the United States, per state and for the federal waters of the Gulf of Mexico and of the Pacific coast, with each state's latest proved reserves.

All of these are works of the United States government. The United States figures were copied from the published tables by an AI assistant; a program checks that they add up to the tables' own totals before they are used, and checks the states' reserves against the agency's data file.

**Formula.** Known oil = oil discovered minus oil already produced, as the source reports it for each area. Presumed oil = the mean of the source's range of estimates for oil not yet found. Barrels per square kilometre = the area's total divided by its size, which is worked out here from its outline.

Produced since, in the United States = the agency's yearly counts added up, from 1996 for a state and from 1995 for federal waters. For the Gulf of Mexico that is the count itself. The Pacific coast is counted as one region, and its total is shared here between the three provinces that had reserves, by their known oil.

Produced since, everywhere else, is our own estimate, because no public source counts production per geologic province. Each country's crude oil output from 1996 on is shared among the provinces the country reaches, in proportion to the oil each province was then thought to hold (known plus presumed) and to how much of the province lies in the country. Waters are given to the nearest country. A province's figure is the sum of what it gets from its countries. The estimate is called "rough" unless the province holds most of its countries' oil, in which case little depends on how the output is shared.

**Adjustments.** The outlines are simplified, and very small islands and holes are left out. The area is measured before that. Nothing is done to the sources' totals. In the United States, two pairs of provinces that the survey assessed together are drawn as one area each, and the Gulf of Mexico's reserves are all put on the province where the report says nearly all of them lie. The United States provinces are drawn on the outlines in the survey's world file, also in federal waters.

**Weak spots.**
- "Produced since" outside the United States is an estimate, and for most provinces a rough one. It assumes that a country draws on its provinces in proportion to the oil they were thought to hold, which is not how fields are developed; where a country has several large provinces, as around the Persian Gulf, a province's share can be far off. It gives a country's waters to the nearest coast, which is not where sea borders run. A country's output also includes kinds of oil that the survey's figures leave out; for that reason provinces mostly in Canada get no estimate, and those in Venezuela are marked rough. It has not been compared with field records.
- In the United States "produced since" is counted, but a state's figure is not split between its provinces, and it includes oil from shale, which the 1995 figures leave out. That is much of why Texas, New Mexico and North Dakota have produced several times the oil known then.
- The fading edges and the blending of neighbours make the patches look smoother than the figures are. Each figure is one number for one whole province; the colour reaches a little past the province's edge, and a very small province fades to almost nothing unless the view is zoomed in.
- A country's own oil (and gas) is a rough sum of ours. It spreads each province's oil evenly and cuts it along the borders by area, so a small country that sits on the richest part of a large province gets too little (Kuwait is the plainest case) and its neighbours too much; the nearest-coast rule for the sea is a simplification and not a statement about who owns what; and it carries all the weaknesses of the provinces' old figures.
- The figures are old. Oil found since 1996 still counts as presumed here, and oil produced since then still counts as known in the layer on the globe (the bar on the card is where the later production shows). The Santos Basin off Brazil and the basin off Guyana, for example, show almost only presumed oil; large fields have been found there since.
- The United States is not measured the same way as the rest of the world. Its known oil is "proved reserves" per state, a stricter count than the one behind the other countries' figures, so the United States looks emptier than it would on equal terms; and a state is not a geologic region, so the shading covers the whole of Texas or Alaska, although the oil lies in parts of them. In federal waters the known oil also counts reserves not yet proved. States whose proved reserves come to less than 1,000 barrels per square kilometre are not drawn. Oil in federal waters off Alaska has no known figure here.
- The United States figures are from 1994 and 1995 and leave out oil from shale, which has since become the larger part of what the country produces. The Permian Basin's figure, for example, is the 1995 estimate for conventional oil only.
- The United States figures were copied from published tables by an AI assistant, not read from a data file. The totals are checked; a single wrong figure that happens to leave a total right would not be caught.
- Outside the United States the survey assessed the provinces that, by its own account, held about 95% of the oil and gas known there, and some others. The page shows the 127 of them with an oil figure above zero. Every other province is blank, which does not mean there is no oil there.
- An area's oil is spread evenly over the whole area. In reality it sits in fields that cover a small part of it, so the shading says "in this region", not "under this spot".
- Presumed oil is an estimate with a wide range; the page shows only its mean. Some of it may never be found, or may cost too much to produce.
- Only conventional oil is counted: no oil sands, no extra-heavy oil and no oil from shale, and no gas.
- Known oil rests on figures that countries and companies reported in the 1990s, which were not all measured in the same way.

### Oil pipelines (cyan lines; a test)

**Shows.** Pipelines that carry crude oil and are in operation, as lines over the oil in the ground, all in the cyan of known oil. Where an oil pipeline and a gas pipeline are drawn over each other (a shared route, or a crossing) and both kinds are switched on, that part is drawn in green, the colour that known oil and gas make together in the ground. They are part of the Power view (above); the switch is beside the Oil key, and it is switched on when the Power view opens. A line's thickness says what the pipeline can carry: the thickest can carry 1,000,000 barrels a day or more, the middle ones 500,000 or more, and all others are thin lines, including those with no published capacity. Only the thickest can be clicked; the card gives the name, what the pipeline can carry, its length, the countries it runs through and the year it came into use.

**Source.** [Global Energy Monitor](https://globalenergymonitor.org/projects/global-oil-infrastructure-tracker/), Global Oil Infrastructure Tracker (CC BY 4.0), as it stood in December 2026.

**Adjustments.** Pipelines for natural gas liquids, and pipelines planned or being built, are left out. Routes are simplified. One pipeline whose listed capacity looks far too high (from Rotterdam to the Rhine) is drawn as if its capacity were not published.

**Weak spots.**
- This is a test. The lines were taken from the tracker's working map file, which its makers were still editing, not from its official release.
- Thickness is what a pipeline can carry, as the tracker lists it. It is not what flows through it now.
- Many routes are approximate, and some are drawn as straight lines.
- A long pipeline is often listed in several parts, each with its own capacity and its own card.
- The capacity figures have not been checked here against the operators.
- Green on a line means only that an oil line and a gas line overlap as drawn at the current zoom. Pipelines that run near each other can merge into green when the globe is seen from far, and come apart when it is zoomed in; it does not say that the two share a trench or an owner.

### Producing oil fields (pale cyan dots; a test)

**Shows.** Oil fields that are in production, as pale cyan dots over the oil in the ground and the pipelines. They are part of the Power view (above); the switch is beside the Oil key, and it is switched on when the Power view opens. A dot's size says how much oil the field produced in the latest year the source has a figure for: the largest dots produced 250,000 barrels a day or more, the next 100,000 or more, the next 10,000 or more, and the smallest less than that, or have no published figure. Only the two largest sizes can be clicked; the card gives the field's name and country, its oil production and the year of that figure, its operator, the year it was found and the year it began producing, where the source has them, and links to the source's page on the field.

**Source.** [Global Energy Monitor](https://globalenergymonitor.org/projects/global-oil-gas-extraction-tracker/), Global Oil and Gas Extraction Tracker (CC BY 4.0), as it stood in March 2026.

**Formula.** Barrels a day are the source's yearly oil production divided by 365.

**Adjustments.** Left out: fields that are not in operation (found but not developed, being developed, shut down or abandoned), fields the source places only by their country, and fields that produce gas with no oil named. A field with no oil figure is kept when its name says it is an oil field. A figure dated later than the tracker itself is taken as a forecast and not used; such a field counts as having no published figure.

**Weak spots.**
- This is a test. The dots were taken from the data behind the tracker's public map, not from its official release.
- About a quarter of the fields shown have no published production figure, and some of the world's largest are among them. They show as the smallest dots, so a small dot does not always mean a small field.
- The figures are for different years, depending on the field: most are from 2020 or later, some are much older (the oldest is from 1978). A dot's size compares fields in different years, and the card gives the year.
- Coverage is uneven between countries. Where a country publishes little by field, few of its fields have a figure, and some fields may be missing.
- A dot is one point for a whole field, which can stretch over many kilometres. Some places are approximate; the card says so for the fields that can be clicked.
- What the source counts as one field differs from country to country: some entries are single fields, some are licence areas or groups of fields.
- The figures have not been checked here against the operators.

### Gas in the ground (soft magenta and purple patches; a test)

**Shows.** Where natural gas lies in the ground, built the same way as oil in the ground (above) and shown beside it in the Power view. Two layers, switched on with the Gas key or separately, both switched off when the Power view opens:

- **Known gas (magenta patches):** gas that has been found and not yet produced.
- **Presumed gas (purple patches, with wider, softer edges):** gas that has not been found, but that geologists estimate is there.

Gas is drawn like oil, as soft patches without outlines, stronger for a province with more gas for its size: faintest from about 160,000 cubic metres per square kilometre, strongest from about 160 million. These steps hold about the same energy as the steps for oil (a barrel of oil is taken as 5,620 cubic feet, about 159 cubic metres, of gas, the ratio the US offshore agency's reports use), so a gas patch and an oil patch of the same step hold about the same energy. A province under the first step is not drawn in that layer. At the same step the four layers are not drawn equally strong: the two presumed layers are set stronger than the two known ones. These strengths were set by eye, so strength of colour compares provinces within one layer, not one layer with another.

**Where oil and gas lie together.** Most provinces hold both. Where both are switched on, their colours run together instead of one covering the other: known oil's cyan and known gas's magenta toward green, presumed oil's sky blue and presumed gas's purple toward teal. The colour leans to oil's where oil is the stronger of the two for the province's size and to gas's where gas is; it is fully green (or teal) where the two are about equal, and where one of the two is absent or far weaker the other keeps its own colour. Known is laid over presumed. The fading edges and the mixing are a choice of drawing, not data.

The card is worded like oil's: the province's known and presumed gas in cubic metres and per square kilometre, gas already produced where the source gives it, and the bar of what has been produced since (the same simple bar as oil's, in the gas's colour). A country's own gas is summed as its oil is (above) and opens its part of the country's card the same way; Canada's output is left out here too, because much of it now comes from tight and shale rock, which the survey's figures leave out. Where oil is also switched on, the oil card at that place carries a gas section under its own; a click on land opens the country's card with a section for each.

**Sources.** The same as for oil in the ground, using their gas figures:
- **The world outside the United States:** [U.S. Geological Survey](https://doi.org/10.5066/P9RMSU2R), World Petroleum Assessment 2000. Known gas from records of fields dated 1996; presumed gas, the survey's estimate published in 2000.
- **United States, presumed gas on land and in state waters:** the U.S. Geological Survey's [1995 National Assessment](https://doi.org/10.3133/cir1118) (Circular 1118), its table of gas not yet found per province.
- **United States, federal waters:** the three 1995 reports of the [U.S. Minerals Management Service](https://www.boem.gov/oil-gas-energy/96-0033) named under oil: gas not yet found per province and, for the Gulf of Mexico and the waters off California, reserves and gas already produced.
- **United States, known gas per state:** the [US Energy Information Administration](https://www.eia.gov/dnav/ng/ng_enr_dry_a_EPG0_R11_BCF_a.htm)'s proved reserves of dry natural gas at the end of 1995, state waters included, read from its data file. State outlines from the US Census Bureau.
- **Produced since:** the US Energy Information Administration's yearly dry natural gas production per country ([International Energy Statistics](https://www.eia.gov/international/data/world)) and per state, and its counts of gas produced in the federal waters of the Gulf of Mexico and off California.

All are works of the United States government. The United States figures for presumed gas and for federal waters were copied from the published tables by an AI assistant; a program checks that they add up to the tables' own totals before they are used.

**Formula.** As for oil: known gas = gas discovered minus gas already produced; presumed gas = the mean of the source's estimates of gas not yet found; per square kilometre = the area's total divided by its size. The sources give cubic feet; the page shows cubic metres.

Produced since, in the United States = the agency's yearly counts added up, from 1996 for a state and from 1995 for federal waters. Federal waters are counted per region, not per province: the Gulf of Mexico's count is shared between its two provinces with reserves, and the Pacific coast's between its three, by their known gas.

Produced since, everywhere else, is our own estimate, made as for oil: each country's dry gas output from 1996 on is shared among the provinces the country reaches, in proportion to the gas each province was then thought to hold and to how much of it lies in the country. It is called "rough" unless the province holds most of its countries' gas.

**Adjustments.** As for oil. In the Gulf of Mexico the report gives the region's gas reserves as one figure; they are divided between its two provinces using the report's own statements of how much of each kind of reserve lies in each, and all the gas already produced is put on the larger province, where the report says nearly all reserves lie. Provinces mostly in Canada get no "produced since": shared out as above, Canada's output would land on provinces where little gas is produced.

**Weak spots.**
- This is a test.
- Everything said under oil in the ground about old figures, the United States measured differently, estimates spread evenly over a whole province and provinces left blank holds for gas too.
- Only conventional gas is counted: no gas from shale, tight rock or coal beds. Since the 1990s these have become most of what the United States produces, and a growing part of what Canada, China, Argentina and Australia produce. That is why Pennsylvania, for example, has produced about 58 times the gas known there in 1995.
- "Produced since" counts dry gas brought to market. Gas burned off at the well or pumped back into the fields is not counted, so where much is done of either (in Nigeria and on Alaska's North Slope, for example) more gas has come out of the ground than the bar shows.
- Outside the United States the estimate of "produced since" assumes a country draws on its provinces in proportion to the gas they were thought to hold. Where a country has several large gas provinces, such as Russia, Iran or Norway, a province's share can be far off, and for a few provinces it comes out at several times the gas known there. It has not been compared with field records.
- Where oil and gas lie in the same province, the mixed colour says which of the two is the stronger there, not how much of each there is; each is easiest to judge with the other switched off. Nearly every oil province also holds gas, so with both switched on most of the ground shows in shades between cyan, green and magenta, and pure cyan is rare. The green is a colour of its own choosing, not what cyan and magenta would give if mixed, and it is close to the green of the Renewable key, which has nothing on the globe yet.
- The United States states' known gas is "proved reserves", a stricter count than elsewhere; states under the first step are not drawn.
- Federal waters off the Pacific coast: the agency's count runs only to 2024.

### Gas pipelines (magenta lines; a test)

**Shows.** Pipelines that carry natural gas and are in operation, as magenta lines, drawn like the oil pipelines (above) and beside them in the Power view. Where a gas line and an oil line are drawn over each other and both kinds are switched on, that part is drawn in green (see Oil pipelines, above, for what that does and does not say). Thickness says what a pipeline can carry: the thickest 40 billion cubic metres a year or more, the middle ones 20 billion or more, and all others thin lines, including those with no published capacity. There are about three times as many thin gas lines as thin oil lines, so they are drawn a little finer. Only the thickest can be clicked; the card gives the name, the section where the source lists one, what it can carry, its length, the countries it runs through and the year it came into use.

**Source.** [Global Energy Monitor](https://globalenergymonitor.org/projects/global-gas-infrastructure-tracker/), Global Gas Infrastructure Tracker (CC BY 4.0), as it stood in December 2026.

**Adjustments.** Pipelines being built are left out. Routes are simplified. Three pipelines whose listed capacity looks far too high are drawn as if it were not published: two in Libya listed at more than twice the most gas Libya has produced in a year, and three lines in Algeria listed together at more than Algeria produces in a year.

**Weak spots.**
- This is a test. The lines were taken from the tracker's working map file, not from its official release.
- Thickness is what a pipeline can carry, as the tracker lists it, not what flows through it now. Some of the thickest entries are whole networks of many pipes (in the United States especially), not one line.
- Only the largest capacities were looked at for figures that cannot be right, and only against each country's whole gas output; none was checked against an operator.
- Many routes are approximate, and a long pipeline is often listed in several parts, each with its own card.

### Producing gas fields (magenta rings; a test)

**Shows.** Gas fields in production, as magenta rings, beside the oil fields in the Power view. A ring's size says how much gas the field produced in the latest year the source has a figure for: the largest produced 15 billion cubic metres a year or more, the next 6 billion or more, the next 0.6 billion or more, and the smallest (drawn as dots) less than that, or have no published figure. These sizes hold about the same energy as the oil fields' sizes. A field that produces both oil and gas is in both layers, each sized by its own figure, so it shows as oil's dot inside gas's ring. The two largest sizes can be clicked; the card gives the field's gas production and its year, its oil production where it has one, its operator, the year it was found and began producing, and links to the source's page on the field.

**Source.** [Global Energy Monitor](https://globalenergymonitor.org/projects/global-oil-gas-extraction-tracker/), Global Oil and Gas Extraction Tracker (CC BY 4.0), as it stood in March 2026: the same file as the oil fields.

**Formula.** Cubic metres a day are the yearly figure divided by 365.

**Adjustments.** As for the oil fields: fields not in operation, placed only by their country, or producing oil with no gas named are left out; a field with no gas figure is kept when its name says it holds gas; a figure dated later than the tracker is taken as a forecast and not used.

**Weak spots.**
- This is a test. The rings were taken from the data behind the tracker's public map, not from its official release.
- Nearly a quarter of the gas fields shown have no published gas figure and show as the smallest dots.
- As with the oil fields, figures are for different years, coverage differs between countries, one ring stands for a whole field or licence area, and some places are approximate. Some entries in the United States and Canada are one company's share of a shale area rather than a field.
- The figures have not been checked here against the operators.

### Known coal in the ground (soft blue-violet discs; a test)

**Shows.** How much coal each country is known to hold, as one soft blue-violet disc per country. It is part of the Power view (above); the switch is beside the Coal key, and it is switched off when the Power view opens. A disc's area is in proportion to the country's proved coal reserves: a disc twice the area stands for twice the coal. All discs have the same strength of colour. The 70 countries with at least 100 million tonnes are drawn.

The source gives one figure per country, not per coal basin, so a disc says how much, not where. It is placed on the country's main coal-mining area: the coal mine in operation (from the coal mine layer below) that lies, taking each mine's output into account, closest to all the country's other mines. Where the mine tracker lists no mine in operation in a country, the disc is placed in the middle of the country. Large discs reach far beyond the coal and over borders. The disc under the pointer gets a thin outline, and its card gives the country's known coal and the year the source's figure dates from; a click on land opens the country's card with a coal section.

**Mined since (the bar on the card).** The card has one bar (simplified on 22 December 2026): its track, in a pale tint of coal's colour, is the coal known now; on it, in coal's full colour, lies what the country has mined from 2008, the first year the source gives, to 2025; where that is more than is known now, the part beyond is white. The two are set against each other: the mined coal is not part of what is known now. A key under the bar names the parts in a word each (mined, known); the amounts are in the opened section, which says the same in words, with the coal known in 2008. A country with no bar shows its known amount instead. In many countries more coal is known now than in 2008, although coal has been mined since: reserves are counted again from time to time, and new finds and new mines add to them.

There is no "presumed coal" layer, as there is for oil. Estimates of coal beyond proved reserves exist, but no source of them was found whose terms clearly allow showing them here, so the layer is left out rather than filled from elsewhere.

**Source.** [US Energy Information Administration](https://www.eia.gov/international/data/world), International Energy Statistics: coal reserves per country (the agency's proved recoverable reserves) and coal production per country and year. A work of the United States government. The placing of the discs uses the coal mine tracker described below.

**Formula.** Known coal = the latest reserves figure the source gives for the country, turned from short tons into tonnes. Mined since = the country's yearly coal production from 2008 to 2025 added up. The share on the card = mined since divided by the coal known in 2008.

**Adjustments.** The source repeats a country's latest figure in the years after it, until it has a new one; the card gives the year the figure first appears. Countries with less than 100 million tonnes are left out.

**Weak spots.**
- This is a test.
- A disc shows an amount, not a place. Coal lies in basins that cover part of a country; a disc covers its main mining area and much ground around it, often across borders, where there may be no coal at all.
- "Proved reserves" depend on prices, technology and how each country counts. Countries count in different ways and at different times, and some figures have not changed for many years (Ukraine's, for example, is the same in every year from 2008 on).
- Some figures are hard to square with what is known about mining there. Belgium and the Netherlands mine no coal, yet are listed with several billion tonnes; Kyrgyzstan's figure is about thirty times larger from 2014 on than in 2008. They are shown as the source gives them.
- The source does not say on which day of the year a reserves figure stands, so "mined since 2008" may hold a year more or less than it should. The comparison is a guide, not a balance.
- The year 2025 production figures are the source's latest and may still be revised.
- The discs' blue-violet is close to the violet of the coastlines and borders drawn in this view, and to the Nuclear key's violet.

### Coal mines (pale violet dots; a test)

**Shows.** Coal mines in operation, as pale violet dots. They are part of the Power view (above); the switch is beside the Coal key, and it is switched off when the Power view opens. A dot's size says how much coal the mine produced in the latest year the source has a figure for: the largest dots 20 million tonnes a year or more, the next 10 million or more, the next 2 million or more, and the smallest less than that, or no published figure. Only the two largest sizes can be clicked; the card gives the mine's name and country, its output and the year of that figure, whether it is a surface or an underground mine, the grade of its coal (thermal coal for power and heat, metallurgical coal for steel), its owner, the year it opened and its coal field, where the source has them, and links to the source's page on the mine.

**Source.** [Global Energy Monitor](https://globalenergymonitor.org/projects/global-coal-mine-tracker/), Global Coal Mine Tracker (CC BY 4.0), as it stood in August 2026.

**Formula.** None: the size is the source's own yearly figure in tonnes.

**Adjustments.** Left out: mines that are not in operation (proposed, shelved, mothballed, closed or cancelled). Some mines are listed twice in the source; each is shown once, with the entry that has the most figures. A mine given only as an outline is shown at its middle. The source gives no output for any mine in China, which mines about half the world's coal, nor for Malaysia's one mine; there, and only there, a mine's size is its capacity, what it is built or permitted to produce, and its card says so. China's capacities come to about the country's yearly output.

**Weak spots.**
- This is a test. The dots were taken from the data behind the tracker's public map, not from its official release.
- In China a dot is sized by capacity, elsewhere by output; a mine may produce less than its capacity, or more. Elsewhere, capacities are not used, because for some mines they are clearly not dependable (in the United States, small mines are listed with capacities larger than what the country's biggest mine produces).
- Some mines outside China have no published figure and show as the smallest dots, so a small dot does not always mean a small mine.
- The figures are for different years, depending on the mine, mostly 2023 to 2025. The card gives the year.
- Coverage differs between countries, and some mines, mostly small ones, are missing.
- A dot is one point for a mine that can cover many square kilometres; what the source counts as one mine differs between countries.
- The figures have not been checked here against the owners.

### Minerals in the ground (green discs; a test)

**Shows.** Who holds the known reserves of eight minerals: copper, platinums (the platinum-group metals), nickel, lithium, rare earths, uranium, cobalt and graphite. They were chosen because they are on official lists of critical minerals and matter for energy, or, for uranium, because it is the fuel of nuclear power. The layer is part of the Power view (above); its switch, "in the ground", is beside the Minerals key and is switched off when the view opens.

Each country with known reserves of any of the eight has one green disc. The disc's area is in proportion to the country's share of the value of all eight minerals' known reserves in the world: a disc twice the area stands for twice the value. It says how much, not where: it is placed in the middle of the country. A disc carries an element's sign where the country holds more of that mineral than any other: Li, Cu, Ni, Co, U, Pt for the platinums, C for graphite (which is carbon) and REE for rare earths (a group of elements with no single sign).

The card gives the country's share of the total value ("of global known reserves"), then a row for each mineral it holds: a bar, and the country's share of the world's known reserves of that mineral by weight. The bright part of the bar is what the country mined in recent years, the dim part what is known and left; each bar has its own scale, so bars cannot be compared with each other. A mineral's name and share are green where the country holds the most of it. Opened, the card says what each mineral is mainly used for. The panel behind the key's "+" has the same bars for the world and, on the right, each mineral's share of the total value; copper makes up about half.

**Sources.**
- **Reserves, output and prices, all but uranium:** the [U.S. Geological Survey](https://doi.org/10.5066/P1WKQ63T)'s Mineral Commodity Summaries 2026, and its 2022 to 2024 editions for earlier output. The 2023 output of platinum and palladium is from its [Minerals Yearbook 2024](https://doi.org/10.5066/P1KEQASH). Public domain. The uses follow the Summaries 2026.
- **Uranium:** OECD NEA and IAEA, [Uranium 2026: Resources, Production and Demand](https://doi.org/10.82155/p81b-p514), OECD Publishing, Paris (CC BY 4.0): resources that can be recovered for less than 130 dollars a kilogram, as of 1 January 2025, and production. This is an adaptation of an original work by the OECD. The opinions expressed and arguments employed in this adaptation should not be reported as representing the official views of the OECD or of its Member countries.

**Formula.** Value of a country's reserves = for each mineral, the reserves in tonnes times a price per tonne, added up. A country's share = that value divided by the same sum for the world. Mined = yearly output from 2020 to 2025 added up; for uranium from 2022 to 2025.

**Adjustments.** Prices are the Survey's averages for 2025. Lithium is counted as metal and priced through battery-grade lithium carbonate. The platinums take the mean of the platinum and palladium prices. Graphite takes the price of imported natural flake graphite. For rare earths each element has its own price, combined in the proportions found in four main deposits in China, Australia, Russia and the United States. Uranium takes the European Union's average spot price of 2024. Where editions differ on a year's output, the latest counts.

**Weak spots.**
- This is a test.
- Known reserves are what could be mined at a profit now, as each country or the Survey counts it. They are counted again each year and often grow with prices and new finds, so "known, left" is not all that lies in the ground, and a bar does not say when a mineral runs out.
- Uranium follows a different and wider yardstick than the other seven: it includes amounts that are estimated with less certainty, so it weighs somewhat more than it would by the Survey's measure. Resources reported only at a higher cost, such as India's, are not counted.
- The value is a yardstick for comparing countries, not what the minerals would earn: it takes the price of a refined product and leaves out all costs. Prices swing, and the discs with them. Lithium's price in 2025 was about a seventh of what it had been in 2022.
- The rare-earth price is a rough average. Brazil, with the second-largest reserves, has no deposit in the list it is built from, and China's southern clays, richer in the dearest of these elements, are left out.
- The Survey gives the world's reserves of nickel, rare earths and platinums as "more than" a figure; the figure itself is used, so shares of these are slightly too high.
- The platinums' reserves count all of the group's metals, their mined part only platinum and palladium.
- Some output is kept secret by the source, such as lithium mined in the United States. It counts as nothing, so that bar shows less than was mined. The figures for 2025 are estimates.
- Some of the uses are given by the source for the United States only, and graphite's are not ranked there.
- A disc in the middle of a country can lie far from its mines: Chile's lithium is in its far north.
- The green is close to the Renewable key's green, and to the green where oil and gas are drawn over each other.

### Refineries (pale green dots; a test)

**Shows.** Plants that turn ore into metal or into a usable compound, for the same minerals except uranium: refineries, smelters and other processing plants, as pale green dots. The switch is beside the Minerals key, and it is switched off when the Power view opens. A dot's size says how large the plant is among those listed for its mineral: the largest dots have 5% or more of the listed capacity, the next 2% or more, the next 0.5% or more, and the smallest less than that, or no published figure. A plant that processes several minerals takes the size of its largest share. The card gives the plant's name, what it processes, the most it can produce in a year, its place, its operator and the source, where these are known.

**Sources.** The U.S. Geological Survey's [Minerals Yearbook 2024](https://doi.org/10.5066/P1KEQASH), its list of mineral facilities outside the United States (public domain). That list leaves out the United States; its twelve plants shown here were picked out by an AI assistant from the text of the Survey's own yearly chapters on each mineral. Places: [GeoNames](https://www.geonames.org/) (CC BY 4.0).

**Formula.** Size = the plant's yearly capacity divided by the capacity of all listed plants for that mineral.

**Adjustments.** Left out: plants the source marks inactive, and mines. The source gives places in words only. A plant is put on the town it names, or, where none could be matched, in the middle of its province or state. Of 442 plants, 280 are on a town and 162 in the middle of a province; 26 more could not be placed and are not shown.

**Weak spots.**
- This is a test. The placing was checked on samples, not plant by plant; a dot can be on the wrong town, and one in the middle of a province can be hundreds of kilometres off. Several plants can lie on one spot.
- The list is uneven. It has no graphite plant and few rare-earth plants in China, which mines most of the world's natural graphite and rare earths.
- About a third of the plants have no usable capacity figure and show as the smallest dots, among them most of those in the United States. A small dot does not always mean a small plant.
- Capacity is what a plant is built to produce, not what it produces. Whether each plant still runs has not been checked.
- The chapters the United States' plants come from are of 2021 to 2026. Copper plants at mines there that the chapters do not name are missing.

### Digital counts (the six circles of the Digital view)

**Shows.** Five counts of what stopped working or was breached in the last 30 days, each set against its usual, and a plain count for the six largest providers. They are the six circles at the left edge of the Digital view (below); selecting a circle opens its count with a graph and a candle. The usual view has no Digital panel any more: its lists (outages, attacks and breaches, exploited flaws, AI incidents) were taken off the page on 19 December 2026. What they held is on the Digital view's globe and cards where it can be tied to a country. Not shown anywhere now: an entry with no country, an outage of a single online service or operator, the list of exploited flaws and the editor's box of wider context.

**The candles ("Against the usual").** Five counts for the last 30 days, each set against the same count in every earlier 30-day period, counted back from the day of the refresh. On a candle, the box runs from the lowest to the highest of those periods, the thin line is the usual (the middle one of the earlier periods; for two counts their trend, below), the coloured body is the move from the 30 days before to the last 30, and the white line is the last 30 days. The red line marks the top, where more is worse. Beside a candle stands a graph of the count in every one of those periods, the oldest at the left, on the candle's own scale: the dashed line is the usual, the stretch above it is tinted red and the stretch below it green. "High" means more than in at least four in five of the earlier periods, "low" fewer than in at least four in five; between those, "above usual" means more than the usual, and "usual" anything else.

Two counts have risen year after year: the flaws under attack and the ransomware claims. Against the middle of all their earlier periods they would read "high" nearly every month. For these two the usual is their trend instead: a straight line through the earlier periods (the line that lies closest to all of them), carried on to the latest period. The candle's thin line is where that line stands now, the graph's dashed line slopes, and the words are judged by the distance from the line: "high" means further above the trend than in at least four in five of the earlier periods, "low" less far above it, or further below, than in at least four in five.

The counts stand in the order of how soon each shows an event: an outage is reported within hours; a flaw is listed, and a ransomware victim named, days to weeks after the attack; a breach is added often months after it happened. That order is our own judgement.
- **Countries with an outage:** the number of countries with at least one outage that began in the period, from Cloudflare Radar's outage reports (planned maintenance left out), since January 2022.
- **Main services with a major outage:** how many of 16 widely used online services had, in the period, at least one incident of an hour or more that the service's own status page rated "major" or "critical", since January 2023. The 16 are Akamai, Atlassian, Canva, Claude, Coinbase, DigitalOcean, Discord, Dropbox, Epic Games, GitHub, npm, Reddit, Shopify, Twilio, Twitch and Vercel: services whose status page publishes its incident history, with a rating, for several years back. Opening the candle names the services counted in the period. Source: each service's own status page.
- **Flaws under attack:** flaws added to CISA's catalogue, by the day CISA added them, since July 2022; before that, CISA was still filling the catalogue with flaws from earlier years. Each flaw counts once.
- **Ransomware claims:** victims the gangs named on their leak sites, by the attack date the tracker gives, since January 2022. Source: [Ransomware.live](https://www.ransomware.live/).
- **Large breaches:** breaches of a million accounts or more, by the day Have I Been Pwned added them, since January 2022.

The five are not added into one figure: they count different things, and a sum would need weights nobody can justify.

**Big providers with a major outage (the third circle, a plain count; a test).** How many of six providers had at least one major outage of an hour or more that began in the last 30 days, by their own status pages. The six are Amazon Web Services, Microsoft Azure, the third of the three largest clouds, Cloudflare, OpenAI and Microsoft 365; the page names all six, the ones counted, and how many outages each had. In its box a dot stands beside each provider's name, filled for one that is counted, with the number of its outages. A provider with such an older outage and none that began in the period is not counted, and is named beside the count as "still down from before". There is no usual and no candle yet (see the weak spots).

What counts as major is a rule per provider, because each rates its outages in its own way:
- Amazon Web Services: an event it rates above its lowest level ("informational"), or one that names two or more affected services. Almost all of its events carry the lowest level, so the second part of the rule does most of the work.
- Microsoft Azure: every incident in its status history, which holds the incidents it writes a review for. Its clouds for the United States government and for China are left out.
- The third cloud: an incident it rates a disruption or an outage, not one it marks as information.
- Cloudflare and OpenAI: an incident the provider rates "major" or "critical".
- Microsoft 365: a post marked as an interruption or an outage.

**Weak spots of this count.** The six rules are not the same rule, so the six are not comparable one to one, and the count says little about which provider is more dependable. Three of the six keep too short a history for a usual: Cloudflare's and OpenAI's pages go back a few weeks, and Microsoft 365's page shows what is open now and nothing earlier, so a Microsoft 365 outage that began and ended between two refreshes is missed, and its length is known only as far as a refresh saw it. The count has been collected at every refresh since 18 December 2026; a usual needs about a year of that. Amazon's history goes back to January 2026, Azure's to the end of 2021 and the third cloud's to February 2026, and they were read in full. Azure's times are read from the sentences of its write-up; where they cannot be read, the incident is counted whatever its length. A provider counts once however many outages it had.

**Weak spots of the candles.** Each counts reports, not harm, and each follows its source's habits as well as events. A trend is a straight line, and a count need not rise in a straight line: when it speeds up, as both of these did in 2026, it stands above its trend for many months, and the line itself moves with every new period. The trend cannot tell a real rise from wider counting. The graph's last point is the count as it stood at the refresh; a source that adds entries later with an earlier date (CISA's list did so in December 2026) makes the latest periods rise afterwards, and the graph shows that only from the next refresh on. Ransomware: the gangs' own claims, unverified; the gangs with a claim in the tracker rose from 73 in 2022 to 182 in 2026, so part of the rise is wider counting; claims for the latest weeks are still arriving, so the newest count tends to rise afterwards. Flaws: the count follows CISA's pace of adding as well as the attackers'. Breaches: small numbers, dated by when a breach was added, often months after it happened. Outages: Cloudflare's own choice of notable outages as seen from its network; counting countries says nothing about how long an outage lasted or how many people it cut off. Main services: each service decides for itself what it calls major, and some rate far more freely than others, so the count says more about change over time than about which service is dependable; a service counts once however many incidents it had; the length is read from the times the status page gives, and an incident for which it gives no end time is counted whatever its length; the three largest clouds, Microsoft 365, Cloudflare and OpenAI are not among the 16, because their status pages give no rated history of that length, so the candle can stand at "usual" in a month when one of them failed badly (they have the plain count of the sixth circle); the 16 are our choice, not a measured ranking of the most used services. The history is under five years, so "usual" means usual since 2022 (2023 for the services), not usual in the long run.

**Sources and rules.**
- **Outages:** Cloudflare Radar outage reports with a stated cause; providers' status pages, that is, the public status pages of large online services and clouds (major or critical incidents of meaningful length); and country or regional outages reported by internet monitors and the news that Radar did not list. Each links to its report.
- **The six largest providers' outages:** the outages counted for the six providers are taken from the providers' own pages with the provider's own title; those that name up to three regions are on the Digital globe (below). A news report of the same outage that an assistant had added by hand steps back for it; the rule is that an assistant no longer adds these six providers' outages by hand.
- **Still down:** an outage that a provider's status page has listed as open for more than a week is kept apart from the period's outages, with the day it began, and is on the Digital globe where its region has a place (below). The lines beside it are an AI assistant's summary of the provider's own updates, in our words, with the day the status page was last looked at; the rule is that it is looked at again at least once a month, and that an entry the provider has closed or dropped goes.
- **Attacks and breaches:** [Have I Been Pwned](https://haveibeenpwned.com/) (CC BY 4.0) for large breaches added in the period (millions of accounts); attacks confirmed by the victim or an authority that disrupted operations or exposed data on very many people, from the news ("claimed" is shown when not confirmed). Ransomware is not among them: it is the first count.
- **Exploited flaws:** [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) catalogue (CC0): only the count of flaws added in each period is shown (the second count); the list of flaws is no longer on the page.
- **AI incidents:** reports from the [AI Incident Database](https://incidentdatabase.ai/) and the news where an AI system's action or misuse caused documented harm, dated by when the event happened.

What does not count: product launches, funding, lawsuits and regulation, unconfirmed ransomware claims, flaws nobody is exploiting, warnings without an event. A storm or a missile strike that cuts power or internet belongs to Conflict or Terre; the outage it caused counts here only if it passes the outage rule on its own.

**Weak spots.** The compiled entries depend on English-language reporting and are a judgement of importance (people affected, then how long, then how critical the system). Ransomware counts are claims. Status pages are written by the providers themselves: a provider can leave an event open on its page long after most customers have moved on, or close one while customers are still affected, and "still down" repeats what the page says.

### Digital view (the chip sign beside the globe switch; a test)

**Shows.** A third view of the globe. Selecting the chip sign beside the globe switch opens it: the usual keys, the economy bar, the news, the everyday moments and the night image step aside. The view has three keys, each a group of layers with its own colour:

- **Glitches** (white): what was broken into, went down or was cut. The attacks and breaches of the last 30 days per country, the AI incidents of the same days per country, the internet outages (above; the same outages as on the usual globe, here as a flicker of the country's colour), the cloud outages and the undersea cables reported damaged (each below). The figure on the key adds up what these five layers have, a layer included also while it is switched off.
- **Restrictions** (shown as darkness): the countries whose government blocks websites (a yearly rating, below).
- **Hardware** (in the view's running colours): what the internet runs on. Undersea cables (as a picture, below), the largest AI data centres, the chain that makes AI chips and, switched off until asked for, the chip factories of every kind and the internet exchanges (each below).

Under the globe, where the other views have the countries, this view has the section "AI in depth" (below).

A key's switch turns its whole group off and, at the next click, back on as it was; two quick clicks turn all of the group on. Beside each key every layer has a switch of its own, and the "+" says how to read each layer's marks. The switches of the Glitches and of the undersea cables are a word alone, or a count and a word; the other switches keep a small sign, which is the legend of that layer's mark or shading.

The five counts (above) and the count of the six largest providers are six circles at the left edge of the globe, with no names and no figures: the five in their order, from the quickest to show an event to the slowest, and the six providers third, after the main services. A circle says where its count stands against its earlier periods: red and filled for "high", white and filled for "above usual", an outline for "usual", a faint outline for "low". The circle for the six providers has no usual to be set against: it is an outline when any of the six had a major outage in the period and a faint outline when none had. Selecting a circle opens a box headed by the count's name and where it stands. In it: the figure, the graph of all its periods and, beside the graph and on the same scale, its candle, so that the candle can be read as the graph in short; then a line on what is counted and a link to the source. The rest (the period before, where the count stands among the earlier periods, the source's caveats) opens under "More". At the foot the box says what the circles' looks mean. On a phone the six circles are the small line under the globe, under the heading "Last 30 days:"; a tap on one opens the box for it.

The land is drawn from simplified country shapes, in straight strokes, in place of the usual coasts and borders. A band of colours (blues and violets, from a light blue to an orchid) runs across the globe, with a faint pulse. Its stripes are not straight: they bend, and the bends shift slowly. It fills the countries, whose borders and coasts are black lines, and it colours the undersea cables. On the land the band is dimmed, so that the cables and the internet exchanges, which have it at full strength, stand out from it. Which colour lies where is decoration and carries no meaning; how much of the colour a country keeps does carry one, when the Restrictions are switched on (below). Most of the Glitches have no mark of their own: where a country's colour can show them, an effect on the country stands for them (the flicker and the glitch, described next), and a click or a tap on the country opens its card. A mark of its own is left where there is no such effect: for the damaged cables, which lie at sea, and for a place the map has no shape for. Where marks lie over each other, a damaged cable's lies underneath. Such a mark is a small white dot with no icon, which blinks every few seconds (a wider, fainter dot under it for a moment), as a glitching country flashes; its card says what it is. An internet outage is shown like this: the colour of its country flickers every few seconds, dropping towards black, and a black bolt, cut out of the colour, marks the country. The flicker is deepest for a whole country whose outage is still going on, gentler for an outage that has ended (the longer ago, the gentler) and gentler again for an outage of one region. Where the map has no shape for the place, or the country is already black under the Restrictions, the outage has a small white dot instead, which dims on the outage's beat. Where the visitor has asked the device for less motion, the band stands still and nothing flickers.

A country with an attack or breach, an AI incident or a cloud outage in the last 30 days shows a glitch, like a screen that is failing: bright slices lie across it, most of them white, with scan lines and patches of small squares. Every few seconds the whole country flashes white for a moment, then the picture jumps through a few fuller ones and settles on a new one, each country in its own time; a country with more entries has more slices. So an internet outage makes a country go darker for a moment, and these three make it go brighter. The glitch covers the whole country and goes when the layers that cause it are switched off. It stands in place of the marks: a country that glitches has no dot on it. Which slice lies where is chance and carries no meaning. With less motion asked for, the glitch is one still picture.

**A country's card in this view.** (With several countries picked with Shift, the card compares them instead: see the energy bar's part on comparing countries.) A click or a tap on a country opens a card with its name, its people and its capital, and then what the layers that are switched on show there, a section each: the internet outages of the last 30 days; the attacks and breaches; the AI incidents; the cloud outages; how many of the AI data centres, chip factories and internet exchanges on the globe stand inside the country's outline; and, with the Restrictions on, the three ratings of the state's restrictions (below), each as a row of four dots. A section of events begins with their count, large, and lists the first few with their days (an outage also with its reach, its length and, where one is given, its cause). Opened, it lists every one with its day and a few words on what happened, and each line leads to its report or source; the restrictions then have a word or two beside each row of dots. A country with none of these says so. The usual view's card (energy, health, the way down to the Countries section) is not part of this view.

The view opens with every layer switched on except the internet exchanges and the damaged cables.

The globe switch, or the chip sign again, leads back to the usual view, with its keys, its panel and its night image as they were left.

**Weak spots.** This is a test. A flickering country had an internet outage reported in the last 30 days; the flicker does not say that anything is down now, and all the outages shown may have ended. An outage of one region flickers the whole country, or the whole mainland or island the region lies in. How deep a flicker is can be told apart only roughly by eye. With less motion asked for, a country with an outage does not flicker and is held a little darker instead, which is easy to miss, above all for an outage that has ended or was regional. A country that flickers has no mark, so which outage it stands for can be read only on the country's card. A glitch covers a whole country because one organisation based there was hit, one incident happened there or one cloud region there had an outage: it says nothing about how much of the country was affected, and a large country draws the eye more than a small one with the same count. A cloud region stands on its city or country, so the country that glitches is where the provider's buildings are, not where its customers are. A place too small for the map's shapes (Singapore, Hong Kong, Bahrain and Guadeloupe at the time of writing) has its mark and no glitch, and what happened there is on the mark's own card, not on a country's. Without marks, what a glitch stands for (an attack, an AI incident or a cloud outage) can be told only from the country's card, and a country that flickers and glitches at once is hard to read. An outage of a territory that the map draws as part of another country's shape is listed on that country's card, under the territory's name. The hardware counted on a country's card is the marks inside the simplified outline: one on a coast or a small island can fall outside it, and the lists behind the marks are incomplete. The jumps are kept few and short, and a country flashes white once in each round and no more often, but with several large countries in view the flashes can follow each other closely, and all of it is moving bright shapes: a visitor who is sensitive to flicker should ask the device for less motion, or switch the Glitches off. The figure on the Glitches key adds up things counted in different ways (entries of a list, marks of an outage, cables): it says how much is on the globe, and is not a measure of anything. The simplified outlines are rough: coasts and borders are a few straight strokes, and small islands and the smallest states are missing. The globe has the outages of a country or a region; outages of one online service or of one operator's network have no place on it and are not shown. Exploited flaws are flaws in software and have no place on the globe. The view puts things side by side that are counted in different ways: marks for single events on the globe, and counts of reports in the candles. They are not measured against each other. The places come from open, volunteer-made or research lists, each incomplete in its own way: an empty stretch of land in this view is not a place without exchanges, data centres or factories.

### Attacks and breaches per country (a glitch on the country; a test)

**Shows.** A country where an organisation was hit by an attack or a breach in the last 30 days shows a glitch (above), with more slices where there were more. The country's card lists them, each with its day and, once opened, what happened in a few words and a link to a report. A large breach is listed with the number of accounts exposed. A place the map has no shape for has a small white dot, with a card of its own.

**Source.** The attacks are compiled by an AI assistant from news reports, to the rule above (confirmed by the organisation hit or an authority, and it stopped the organisation's work or exposed data on a million people or more). The large breaches are from [Have I Been Pwned](https://haveibeenpwned.com/) (CC BY 4.0); the country of each is added by an AI assistant.

**Formula.** The entries are counted per country, by the country where the organisation hit is based, as the AI assistant reads it from the report or, for a large breach, from what is publicly known about the organisation. An entry for which no country is given is not shown; the key's "+" says how many. A higher count gives the glitch more slices, up to a limit; a dot is the same size whatever the count.

**Adjustments.** An organisation in an overseas territory is placed on the territory, not on the mainland of its country. A place that the simplified map draws inside another country's outline (Hong Kong, Singapore) does not make that country glitch: it has a dot of its own. Who is said to be behind an attack is not shown.

**Weak spots.**
- This is a test.
- Two judgements by an AI assistant: which events count, and which country an organisation belongs to. A company that works in many countries is put where it is based, which need not be where the harm was done: the accounts exposed in a large breach can belong to people in many countries.
- The list rests on English-language reporting and on what the organisations hit and the authorities confirm. Countries where breaches have to be reported, and where the press covers them, show more. A country without a glitch is one where nothing was found, not one where nothing happened.
- The numbers are small: about twenty entries in a period. One more or fewer changes how a country looks.
- The glitch covers the whole country and says nothing about where in it the organisation is. A country glitches in the same way for an AI incident or a cloud outage; only its card tells them apart.

### AI incidents per country (a glitch on the country; a test)

**Shows.** A country where an AI incident happened in the last 30 days shows a glitch (above), the same as for an attack or a breach. The country's card lists the incidents, each with its day and, once opened, what happened in a few words and a link to a report. A place the map has no shape for has a small white dot, with a card of its own.

**Source.** Events where an AI system's action or misuse did documented harm, picked by an AI assistant from the reports of the [AI Incident Database](https://incidentdatabase.ai/) and from news reports.

**Formula.** The entries are counted per country, by the country where the incident happened, as the AI assistant reads it from the report. An entry for which no country is given is not shown; the key's "+" says how many.

**Adjustments.** Who is said to be behind an incident is not shown.

**Weak spots.**
- This is a test.
- Two judgements by an AI assistant: which events count as an AI incident, and which country one belongs to. An incident that touched several countries is put on one.
- Reports often cannot show how large a part the AI system played; the entry's words follow the report.
- The numbers are very small: a handful in a period, some periods none. The list rests on English-language reporting.
- The glitch covers the whole country, not the place where the incident happened.

### Cloud outages (a glitch on the country of the region; a test)

**Shows.** Outages of the three largest clouds that the provider reported for particular regions of its own. The country the region lies in shows a glitch (above). A region whose place the map has no shape for (Bahrain, at the time of writing) has a small white dot, fainter once everything on it has ended, with a card of its own. Two kinds are shown: an outage of an hour or more that began in the last 30 days and is counted for the six largest providers (above), and an outage that has been open for more than a week ("still down"). The country's card gives the provider and its region, the day and the length or how long it has been down, and, once opened, the provider's own title or, for one still down, a few lines on what the provider says, with the day of the provider's last update and the day its status page was last looked at. The key counts the outages.

**Source.** Providers' status pages: the provider's own status page, linked on the card ([AWS Health](https://health.aws.amazon.com/health/status), [Azure status history](https://azure.status.microsoft/en-us/status/history/), and the third cloud's status page). The places of the regions are our own table of the country or city each provider names for a region.

**Formula.** None. An outage is placed when the provider names one, two or three regions for it. One that it reports for more regions, for "multiple regions" or for the whole world has no place on the globe and is not shown, and the same goes for any outage of a provider whose service has no single place (Cloudflare, OpenAI, Microsoft 365).

**Adjustments.** The outages still down are kept apart from the period's outages, so that they are not counted twice. For those, the lines on the card are an AI assistant's summary of the provider's updates, in our own words; for the others the card gives the provider's own title. Where a provider gives a cause that involves a war or an attack, the card repeats the provider's words for it and names nobody.

**Weak spots.**
- This is a test.
- It repeats the provider's page. If the provider leaves an event open after service is back, or never closes it, the glitch (or the mark) stays; the rule is that an assistant looks at the page again at least once a month and the card gives that day.
- A glitch or a mark says where the machines are, not who was affected: a region's customers can be anywhere in the world, and an outage in one region can stop services everywhere.
- The largest outages are often not on the globe at all, because the provider reports them for many regions at once.
- For Azure the region is read from the incident's title; an incident whose title names no region is not placed.
- The mark stands on the country or city the provider names for its region, not on a building, and says nothing about how many customers are affected.
- Only one provider's regions can be placed. A long outage at another provider appears in the panel's list and not on the globe.
- A service that is down for less than a week is not marked as still down.

### Undersea cables reported damaged (small white dots; a test, off until switched on)

**Shows.** Undersea telecommunication cables reported cut or damaged, as a small white dot near where the damage was reported. Shown are faults not yet reported repaired, and faults repaired in the last 30 days (fainter). Faults within about a degree of one another share one mark, which is longer; its card lists each cable with the day of the fault, where it was, what is known and a link to the report. The key counts the cables.

**Sources.** For the seas around Taiwan, the list of cable faults kept by [Taiwan's Ministry of Digital Affairs](https://moda.gov.tw/major-policies/subseacable/fault/1749) (CC0 1.0), which gives each fault's day, its distance from a landing point and the expected repair. Elsewhere, operators' and regulators' notices: the public notices of cable operators and telecom regulators, and news reports of them, each linked on the card. An AI assistant gathers all of these and writes the card's lines in our own words.

**Formula.** None. A fault is shown when an operator or an authority reported it and the place is known at least roughly.

**Adjustments.** No source publishes a position. Each mark is placed by an AI assistant from the distance and the landing point the report gives (for example "about 58 km off Tamsui"), assuming the cable runs fairly straight out to sea; it can be tens of kilometres off, and it is not placed on the cable's line in the picture of the cables. Several faults on one cable are one entry. A reported fault whose place is not given, or is given only as a sea, is left out. A fault whose planned repair date has passed without news either way is left out as well, since it has probably been mended. A cause is given only where the report states one, and nobody is named as responsible.

**Weak spots.**
- This is a test.
- There is no open list of the world's cable faults. Taiwan publishes one; elsewhere a fault is known only if an operator, a regulator or a newspaper said so. So the seas around Taiwan show more faults than others, and an empty sea on this map is not a sea without faults.
- Repairs are often not announced. A cable shown as "not reported repaired" may be working again; the card gives the day of the report it rests on.
- The list is made by hand, by an AI assistant reading reports, when the page's data is refreshed; it is not a live feed.
- Many faults do not slow anybody's internet, because traffic moves to other cables. The mark says a cable is damaged, not that a country is cut off.
- The places are estimates (see Adjustments).
- The red is the same red the usual view uses for violence. It stands for a break here, and says nothing about the cause: most cable faults are accidents, such as anchors, fishing gear and landslides on the sea floor.

### Blocked websites per country (countries darkened, down to black; a test)

**Shows.** A country keeps less of the land's colours the more often its government blocks websites with political content, in three steps: black, with none of the colours, for "extremely often"; dark for "often"; less dark for "sometimes". Countries rated "rarely" or "never, or almost never" keep the land's usual colour. While the Restrictions are switched on, a country's card gives three ratings for the year under "Restrictions": how often websites are blocked, how often the government shuts the internet down at home, and how far it censors political content on social media. Each is a row of four dots: no dot filled for the lowest of the five steps, all four for the highest. Opened, each row has a word or two beside it. The words for social media are shortened from the source's own (for example "all political content censored"). This is a yearly rating of a state of affairs, not an event of the last 30 days.

**Source.** The [V-Dem dataset](https://v-dem.net/data/the-v-dem-dataset/), version 16 (Varieties of Democracy Institute, University of Gothenburg; published in March 2026, with ratings up to 2025), CC BY-SA 4.0. The three ratings are from its Digital Society Survey, the work of the [Digital Society Project](https://digitalsocietyproject.org/). Our table of the steps per country is taken from that dataset and is offered under the same licence.

**Formula.** For each country and year, several country experts answer set questions on a scale of five steps. The dataset combines their answers into one estimate and gives the step that estimate most likely stands for. The page shows that step as published, for the latest year in the dataset; no figure of our own is worked out from it.

**Adjustments.** The source rates the West Bank and Gaza apart, and Zanzibar apart from Tanzania. The map has one shape for each pair: it is darkened by the West Bank's and by Tanzania's rating, and the card names the other. Rated places too small for the map's country shapes (Bahrain, Hong Kong and Singapore among the darkened ones) show as a small dark dot that cannot be clicked.

**Weak spots.**
- This is a test.
- It is experts' judgement, not a measurement of the network. Experts can differ, and a country near the edge of a step could as well stand in the next one. The dataset gives a range for that doubt; the page shows the single step only.
- The question is how routinely a government blocks political websites, not how much of the internet people can reach. North Korea, where almost nobody is let onto the open internet, stands in the same step as countries where most websites open.
- It says nothing about which websites are blocked, about blocking for reasons other than politics, or about how many people get round the blocks.
- It is yearly and late: the ratings are for 2025 and were published in March 2026. What a government has done since is not in them.
- Eleven areas on the map have no rating, among them Greenland, Western Sahara, Northern Cyprus, Puerto Rico, Brunei, Belize and the Bahamas. They are not darkened, like the countries rated "rarely" or "never"; the difference shows only on the card, which has the three lines for a rated country and none for an unrated one.
- A black country has the colour of the sea. Only a faint outline shows its shape, and on a coast it is easy to miss.
- The steps are told apart by darkness alone, and the land's colours differ from place to place and move, so two neighbouring steps can be hard to tell apart; the card says which step it is.
- Darkness here stands for blocking by the state. It can be misread as "no internet" or "no data": a country with no rating keeps the usual colour.

### Undersea cables (a picture laid on the globe, in running colours; a test)

**Shows.** The world's undersea telecommunication cables as lines in the view's running band of colours (the same band that colours the outlines of the land; the colours carry no meaning), with a small dot in the same colours where a cable comes ashore. It is one picture laid on the globe, not a set of lines: a cable cannot be clicked, and there are no names. The lines fade towards the edge of the globe.

**Source.** [TeleGeography, Submarine Cable Map](https://www.submarinecablemap.com/): screen captures of the public map, taken on 18 December 2026, when the map gave 15 December 2026 as its last update. TeleGeography offers screen captures of its public maps under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), with credit ([its page on using the maps](https://www2.telegeography.com/license-telegeography-map)). The data behind its map is licensed for a fee and is not used here. Our picture is made from those captures and is offered under the same licence.

**Formula.** The captures are joined into one picture of the world, and each point keeps one thing: whether a cable line or a landing point is drawn there. The page colours that picture with the running band and lays it on the sphere.

**Adjustments.** The map's background (land, borders and place names, which are another company's) was switched off before the captures, so only the cables and landing points are in them. The cables' own colours, one per cable on the source map, are replaced by the view's running band of colours, which says nothing about a cable. Where the globe shows the picture smaller than it is, the thin lines are strengthened so that they stay visible.

**Weak spots.**
- This is a test. The use rests on our reading of TeleGeography's published terms for screen captures; it has not been confirmed with TeleGeography.
- The routes are drawn by the map's makers to be read, not surveyed: in their words they "are stylized and do not reflect the precise geolocation of systems". Bundles of cables are drawn side by side, wider than they lie. The picture shows which shores a cable joins, not where it lies on the sea floor.
- The map holds planned cables as well as those in use, and the picture cannot tell them apart.
- It is the state of one day. It is made by hand and is not part of the regular update, so a cable added since is missing until the picture is made again.
- A picture goes soft when zoomed far in, and where many cables run together they merge into one band.
- It needs a browser that can draw with the graphics card; where that is missing, no cables are drawn.

### Internet exchanges (diamonds in the running colours; a test, off until switched on)

**Shows.** A diamond, filled with the view's running colours at full strength and edged in black, on the city of each internet exchange that publishes its traffic: a place where networks hand traffic to each other. Three sizes, by the traffic at the peak, as the key gives them. The card gives the peak in gigabits a second, the number of networks connected and the date the figures were last updated.

**Source.** Wikipedia, [List of Internet exchange points by size](https://en.wikipedia.org/wiki/List_of_Internet_exchange_points_by_size) (CC BY-SA 4.0), which collects the exchanges' own published figures. City positions: [GeoNames](https://www.geonames.org/) (CC BY 4.0).

**Formula.** One mark per exchange, on the first city the list gives for it, sized by its peak traffic.

**Adjustments.** An exchange with sites in several cities publishes one figure for all of them; it stands on its main city and the card says so. An exchange spread over many countries with no main city is left out, and so is one whose city could not be found.

**Weak spots.**
- This is a test. Only exchanges that publish their traffic are in the list, so it is not a list of every large exchange.
- The figures are the exchanges' own, updated at different times, some of them long ago, and counted in ways that differ between exchanges.
- A volunteer-made list: an entry may be out of date or wrong.
- Much traffic does not pass through an exchange at all, but over direct links between networks. A large diamond is a busy meeting place, not a measure of a country's internet.
- A diamond has the colour of the land around it, only brighter: on a small screen it can be hard to tell from the land.

### AI data centres (hollow white squares; a test)

**Shows.** A white square, hollow, at the place of each large data centre built for artificial intelligence that Epoch AI tracks. Three sizes, by the electric power the site draws now, as the key gives them; a site without an estimate is the smallest. The card gives the power, the owner and who uses it, as Epoch AI lists them.

A country's card in this view adds, under its count of these sites, the power they draw together and what share that is of all the energy the country uses. For China it also gives a range for what the country's AI data centres may draw in all, because the list holds few of them. The key's "+" gives the same kind of range for the world.

**Source.** [Epoch AI, "AI data centers"](https://epoch.ai/data/data-centers), published online at epoch.ai (CC BY 4.0), with its own estimates of how much of the world's AI computing the list holds ([its data page](https://epoch.ai/data/ai-data-centers); for China, [its note of September 2026](https://epoch.ai/latest/scaling-ai-data-centers-research)). Positions of towns and of the United States' postal codes: [GeoNames](https://www.geonames.org/) (CC BY 4.0). A country's energy use: the US Energy Information Administration, as for the energy bar.

**Formula.** One mark per site, sized by Epoch AI's estimate of its power now. Epoch AI gives an address, not a position, so the place is worked out from the address: in the United States from the postal code in it, or else from a town of that name in the state the address names; in other countries from the town it names.

The power on a country's card is the sum for the sites whose marks stand inside its outline. The share is that power, held for a whole year, against all the energy the country used in the latest full year of the energy figures.

The range "in all" is our own sum, not Epoch AI's. Epoch AI estimates that its list holds 44% of the world's AI computing, somewhere between 29% and 79% (24 December 2026), and 9 to 31% of China's (September 2026). We divide the listed power by those shares, which takes the missing sites to draw power in the same proportion as their computing. These shares are read from Epoch AI's pages by an AI assistant when the list is fetched; they are not updated by a program.

**Adjustments.** A site whose place could not be told is left out; the key says how many were placed. Most of those have no address in the list. Such a site is placed only when its name holds one large town, or one county, that cannot be mistaken for another; a name that gives only a state, or a town name that several states have, is not enough. Epoch AI's notes on how sure it is of a detail are not shown.

**Weak spots.**
- This is a test. The power figures are Epoch AI's estimates from public sources, not measured values, and some sites have no estimate.
- The list holds only the largest sites built for artificial intelligence, most of them in the United States. Ordinary data centres, and sites nobody has reported on, are not in it.
- A mark stands on the middle of a postal area or a town, not on the building, so it can be some kilometres off. A site that could not be placed is missing from the globe and from its country's count and power as well. Until 26 December 2026 the place was taken from town names alone, and about twenty sites in the United States stood on a wrong town, some in a wrong state; each country's count and power were hardly affected, because the wrong towns were in the same country.
- The ranges "in all" are rough. Epoch AI's shares are counted in computing, not in power, and its own range for the world is wide. Sites in China often run on chips that need more power for the same computing, so China's real figure may lie above the range. The list was fetched on an earlier day than the shares were read.
- For other countries no such range is given, because Epoch AI publishes no share for them. A country with no site in the list, Russia or Saudi Arabia for example, may still have large AI data centres: the card then shows none, and says nothing about them.
- The share of a country's energy compares electricity at the plug with all the energy the country uses, so the fuel burnt to make that electricity is more than the share suggests. It also takes every site to run at full power all year. A site that could not be placed on a town is missing from its country's sum.
- The mark stands on the town, which can be some way from the site.

### Chip factories (pink squares; a test)

**Shows.** A pink square, filled, on the town of each open factory that makes chips on 300 mm wafers, the size the newest plants use. Three sizes, by the finest process the plant runs, as the key gives them. The card gives the company and plant, the finest process, the year it opened, the wafers a month and what it makes, where the list has them.

**Source.** Wikipedia, [List of semiconductor fabrication plants](https://en.wikipedia.org/wiki/List_of_semiconductor_fabrication_plants) (CC BY-SA 4.0): its table of open plants. Town positions: [GeoNames](https://www.geonames.org/) (CC BY 4.0).

**Formula.** One mark per plant that the list gives with 300 mm wafers, on its town, sized by its finest process: the finer, the larger.

**Adjustments.** Plants working smaller wafers are left out, which leaves fewer than a third of the list. A plant whose town could not be found is left out.

**Weak spots.**
- This is a test. A volunteer-made list: entries may be out of date, a closed plant may still be listed as open and a new one may be missing.
- The finest process says nothing about how much a plant makes; the wafers a month are missing for many plants and are of different years.
- Many chips that matter, for cars and power for example, are made on smaller wafers and are not shown.
- Several plants on one site are several squares on the same spot.

### The AI chip chain (white crosses; a test)

**Shows.** Where chips for artificial intelligence are made, and what those plants depend on: 12 marks in white, the colour of the AI data centres. A cross is a plant where such chips are made, or a maker of the machines or materials those plants need; the card says which. Seven marks are a square with the cross in it: places that AI chips depend on, because nearly all of the world's supply of one step comes from there. Three are filled, with the cross cut out: Taiwan, where one company makes most of the world's most advanced chips (its plants in six towns are one mark); South Korea's memory plants, where two of the three makers of the fast memory stacked beside every AI chip are (three towns, one mark); and the one maker of the machines that print the finest chips. Four are an outlined square, a step further back: the maker of those machines' mirrors, the maker of the machines that coat a wafer before printing, the maker of an insulating film that sits under practically every AI chip, and the mining district that most of the purest quartz comes from. Such a card gives one figure, one sentence on what is done there and one on what a stop would mean, and lists the towns where a mark stands for several; behind the plus are the figure's source and date and the links. The card of Taiwan and of South Korea as countries adds a line on what the country holds. The pink squares beside them are chip factories of every kind (above).

**Sources.** The sites and the steps were picked by an AI assistant, and the words on the cards are its own, from chip makers' own pages and trade press. The figures: for Taiwan, the [Semiconductor Industry Association with BCG](https://www.semiconductors.org/strengthening-the-global-semiconductor-supply-chain-in-an-uncertain-era/) (a study of 2021, with figures for 2019) and [their study of 2024](https://www.semiconductors.org/emerging-resilience-in-the-semiconductor-supply-chain/); for the printing machines and their mirrors, [ASML's own pages](https://www.asml.com/en/products/euv-lithography-systems); for memory, [Counterpoint Research](https://counterpointresearch.com/insights/global-dram-and-hbm-market-share) as reported in the press; for where the plants stand, [TSMC's list of its plants](https://www.tsmc.com/english/aboutTSMC/TSMC_Fabs); for the coating machines, the film and the memory plants, reports by [TrendForce](https://www.trendforce.com/news/) and Tom's Hardware, linked on each card; for the quartz and the makers of silicon wafers, Wikipedia.

**Formula.** None: a judgement of which sites the making of AI chips runs through. One mark per company and town, on the town; Taiwan's plants are one mark in the middle of them, South Korea's memory plants one mark on one of the three towns.

**Weak spots.**
- This is a test, and a judgement, not a measurement or a full list. Left out: the companies that design the chips, China's own makers of AI chips (which plants make them is not confirmed by the companies), the third maker of AI memory, whose plants for it we could not confirm from a published source, and many smaller suppliers.
- The figure for Taiwan is for 2019; plants built since in other countries have lowered its share, by how much is not known here.
- Several figures are as reported by the trade press, not the companies' own, and "nearly all" rests on such reports. Which plant makes what changes from year to year.
- What a stop at one of these places would mean is the assistant's own reading, in one line; it is not a forecast, and how long stocks or other makers could cover a gap is not known here.
- "The leading AI chips" means those of the largest designers. Chips made in China without the newest printing machines are not covered by that sentence.
- The towns are the companies' own addresses as the assistant knows them; not every one was checked against a page. A mark stands on one town, while a company's plants are often spread over a region.
- The cards are renewed by hand, so a figure can be out of date. That the memory for 2027 is sold out is a press report, not a company's statement.

### AI in depth (a section under the Digital globe; a test)

**Shows.** In the Digital view the button at the foot of the globe reads "AI in depth" and leads to a section under the globe; the countries are not shown in this view. A short text pictures AI as a brain being built: the chips are the brain matter, the algorithms are the thinking (the step-by-step recipes by which an AI learns), and what it changes on the internet is the effect. Four parts open on a click, each with more behind a "+".

- **The brain matter.** All the AI computing power sold so far, counted as if every chip were one standard chip, as the part that stands in data centres that are publicly known and the part whose location is unknown. Then three bars: of what seven large American companies, China and everyone else own, how much has a known location. A button goes up to the globe and shows the AI chip chain (above) alone; when the visitor comes down to the section again, the globe's switches are as they were before.
- **The thinking.** The time the record holders of an open contest need to teach one small AI one fixed lesson on the same eight chips, where only the algorithms may change; and the length of job, counted in a skilled person's working time, that the best AI gets right half the time.
- **The effect.** Pages of Wikipedia and its sister projects opened each month, by people and by machines; new code projects started each month on GitHub, beside the trend of the months before ChatGPT opened; and questions asked each month on Stack Overflow.
- **Brain matter × thinking.** Our own estimate of how much AI's computing grew in the latest twelve months for which every chip maker's sales are in: more chips, times a better method.

Under the parts, two buttons lead to a scenario written by others and to an interview with its lead author. A third opens a conversation between the site's maker and the AI assistant the site is built with, held on the day the section was finished: the maker's words tidied for grammar, the assistant's as it wrote them. The section's Share button copies a link that opens the Digital view at the section, with the same parts open.

**Sources.** The text was put together and worded by an AI assistant, from these: [Epoch AI](https://epoch.ai/data/ai-chip-sales) (CC BY 4.0) for the chips sold in each quarter and who owns them, its [list of AI data centres](https://epoch.ai/data/data-centers) for where chips are known to stand, its [estimate of how fast algorithms improve](https://epoch.ai/blog/algorithmic-progress-in-language-models), and two figures quoted behind "Two more signs" ([the price of an answer](https://epoch.ai/publications/the-plunging-price-of-thought), [small open models](https://epoch.ai/data-insights/laptop-open-models-eci-gap)); the record table of the open contest [modded-nanogpt](https://github.com/KellerJordan/modded-nanogpt) (MIT licence); [METR](https://metr.org/time-horizons/), its measurements of the length of tasks (CC BY 4.0); the [Wikimedia Foundation](https://stats.wikimedia.org/#/all-projects/reading/total-page-views)'s page view statistics (CC0 1.0); [GitHub](https://github.com/search?type=repositories)'s search, for the number of projects created in each month (its terms let public information that is not personal be used for research that is open to all); and [Stack Exchange](https://api.stackexchange.com/)'s programming interface, for the number of questions asked on Stack Overflow in each month (the site's content is CC BY-SA 4.0). The two buttons under the parts lead to [AI 2027](https://ai-2027.com/) and to [the interview's video](https://youtu.be/hSQ1iVqEZO4); nothing of theirs is reproduced here.

**Formula.** Chips sold: the source's estimate for each quarter, in its own unit (how many chips of one common type of 2023 would do the same work), added up to a running total. Known location: what the source's list of data centres holds at that date; unknown location: the rest of the total. The owners' bars: the source's estimate of what each owner holds, beside what its list of data centres holds in the United States, in China and in all other countries. The contest: each record's date and time. Job length: the best AI at each date, with the source's own range. The trend line for code projects: a straight line through the months before December 2022, carried on to today. Brain matter × thinking: the growth of the running total of chips over twelve months, multiplied by the source's estimate of how much less computing the same result needs after one year of better methods.

**Adjustments.** Machines, for Wikipedia, are the two kinds of automated visits that the foundation separates from people's, added together. Nothing else is adjusted. A newer set of harder jobs by the same measurer, counts of code changes opened by AI agents and several further counts are left out, because their publishers name no terms that clearly allow showing them here.

**Weak spots.**
- This is a test, and a picture, not a claim: nobody is building one brain, and "brain matter", "thinking" and "effect" are a way of sorting what can be counted.
- The chips sold are estimates from the makers' accounts, good to about a quarter either way, and a chip sold is not a chip switched on: it can wait months for its building and its power.
- "Known location" rests on a list that misses data centres (see AI data centres, above), so the unknown part is partly chips in buildings nobody outside has listed, not chips that are hidden.
- An owner is not a place. American companies also build abroad, so a bar compares what an owner holds with what is known in its own part of the world: a strong hint, not a map. The owners add up to less than the chips sold; the rest is assigned to no one. China's figure includes the source's estimate of chips brought in against export rules.
- The contest is one small AI and one exercise that people practise for; the largest AIs need not have gained as much, and its latest record changed many things at once (the part's "+" gives the gain without it).
- Job length is mostly software work, says how long a person would need and not how long the AI runs, and its newest points are very uncertain. Bigger AIs and more chips are in it too, so it shows what AI can do, not the algorithms alone. It says nothing about judgement where a job has no clear right answer.
- Wikipedia's split of people and machines is the foundation's own and has changed over the years. A machine that passes as a person is counted as a person, so people's real share is lower than shown, by an amount not known here.
- A code project is not a measure of useful work: many are copies, exercises or made by machines. The source rounds large counts, and projects deleted or made private since are missing. Stack Overflow was losing questions slowly before 2022, so AI is not the only cause; deleted questions are missing, more so for older months.
- The heading "Machines started writing the code" is a reading of the two counts together. Neither shows who wrote the code.
- Brain matter × thinking carries an estimate of the methods' pace made for 2012 to 2023 forward to today: we know of no published figure since. It is computing put to use, not how clever the result is, and it comes with a wide range, given behind the "+".
- The figures are renewed by hand and the section shows the day they were fetched, so they can be months old. The contest's and the search counts can be fetched again by a program; Wikimedia's figures were brought in by hand.
- The scenario that the buttons lead to is its authors' story of what could happen, not a forecast made or checked here.
- The conversation holds two people's views, one of them an AI assistant's, not measurements. What the assistant expects of the coming years is a guess, and it says itself that one of the companies concerned made it.

### Easter eggs: everyday moments (white dots)

**Shows.** Eight small white dots, each headed "Meanwhile": a place, and one or two sentences about someone's ordinary moment there (someone finishing a novel, someone failing to change a tyre). One of the eight is usually an imagined creature.

**Source.** None. These are Easter eggs: invented moments, there as a reminder that everyday life goes on beside everything else the globe shows. They are not drawn from any data set and describe no real person; the names are simply common names for the place. They are written by the editor and an AI assistant. The note above the page's source list says they are imagined.

**How they are chosen.** A new set of eight each week, spread around the planet: most in or near big cities, two or three far from any, some of them at sea. A moment is not repeated while unused ones remain; every set is kept on record with its week and places.

**Weak spots.** They are fiction on a page of figures. They carry no key, no count and no source link, and are not part of any number on the page.

---

## 5. Economy (mood bar and candles)

The page uses only series whose publishers allow them to be republished. Where a well-known index needs a licence for that, an open series that measures something similar is shown instead, under its own name.

### How a candle is drawn

- **Box** (faint): the range of the last 5 years.
- **Body**: from a month ago to now. For a monthly series, from the previous month to the latest month.
- **Thin line**: the month's low to high, where it sticks out of the body.
- **White bar**: the latest value.
- **Red line**: the end of the 5-year range that reads as worse for the world economy, only where that is defensible. Currencies get none: a stronger or weaker currency is good for some and bad for others.

No numbers are shown until a candle is selected; its card then gives the latest value, the value a month earlier, the change, the 5-year low and high with dates, what a rise and a fall usually mean, and a link to the source.

### The main candles

| Candle | Source | Shown instead of | Red line |
|---|---|---|---|
| Financial stress | US Office of Financial Research, [OFR Financial Stress Index](https://www.financialresearch.gov/financial-stress-index/), daily (a US government work). Zero = the long-run average; changes in points. | the VIX (Cboe) | top |
| Gold | World Bank, [Commodity Price Data (the Pink Sheet)](https://www.worldbank.org/en/research/commodity-markets), monthly average (CC BY 4.0) | gold futures | top |
| Dollar index | Federal Reserve Board, H.10 release, [Nominal Broad US Dollar Index](https://www.federalreserve.gov/releases/h10/summary/jrxwtfb_nb.htm), published weekly for the week before (public domain) | the US Dollar Index (ICE) | top |
| Copper | World Bank Pink Sheet, monthly average | copper futures | bottom |
| Food | FAO, [Food Price Index](https://www.fao.org/worldfoodsituation/foodpricesindex/en/), monthly, 2014–2016 = 100 (CC BY 4.0) | — | top |

Bitcoin is not shown: no price source was found whose terms clearly allow storing and republishing a 5-year series.

### The mood bar ("Economy mood")

**Shows.** One bar for how worried markets are. 0 = every main candle at its calmest of the last 5 years; 100 = every one at its most worried. Up is worse; the red line is on top.

**Formula.** Each main candle that has a worse end is placed between its calmest (0) and most worried (100) reading of its own last 5 years; the mood is the plain average of those places. The bar shows the last month of that average inside the full 0–100 box. Monthly series are spread across the month between one release and the next.

**Weak spots.** It is an invention of this page, not a published index. Each part is judged only against its own last 5 years, so "most worried" means the worst of that window, not of all time. The parts move at different speeds (the stress index daily, the dollar weekly, gold, copper and food monthly and about a month behind). Gold and the dollar can rise for reasons other than worry. The stress index measures strain in financial markets, which is not the same as strain in the real economy.

### More markets

| Row | Source | Red line |
|---|---|---|
| Share prices (US, UK, Germany, France, Japan, China) | OECD, [Financial market statistics: share prices](https://data-explorer.oecd.org/vis?df[ds]=dsDisseminateFinalDMZ&df[id]=DSD_STES%40DF_FINMARK&df[ag]=OECD.SDD.STES), monthly index of each national stock market, 2015 = 100, published about a month later | bottom |
| Currencies (EUR, GBP, JPY, CNY, CHF against the US dollar) | European Central Bank, [euro foreign exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), set once each working day; pairs without the euro are worked out from them | none |
| Oil (Brent) and gas (Europe, TTF hub) | World Bank Pink Sheet, monthly averages | top |
| US 10-year bond yield | [US Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) daily yield curve (public domain); when it cannot be read, the card shows n/a rather than another source | top |

The Nasdaq 100 and the Hang Seng have no open equivalent and are left out. A card shown instead of a well-known live index or price also carries a plain link to a live chart of that index on another site; that is a link only, and none of that site's data is on the page.

**Weak spots of the open series.** The OECD share index is a monthly figure (for most countries the month's average; for a few the middle or the last trading day of the month) and about a month behind, so it smooths and delays market moves. World Bank commodity prices are monthly averages of spot or benchmark prices, not the futures prices markets quote. The broad dollar index measures the dollar against a wider basket of trading partners' currencies than the better-known Dollar Index, so the two can move differently.

### Country market cards

**Shows.** Beside each country's name in the Countries section: its share index and its currency against the US dollar, as two small candles. Here the **box is the range of the last 20 years** of monthly values, the **body the last 5 years** (from the value 5 years ago to now), the thin line the 5-year low to high outside the body, and the white bar the latest value. There is no colour for direction.

**Sources.** Share index: the OECD monthly share-price index for every country shown. Currency: the ECB's reference rates (cross rates worked out from them for pairs without the euro). The US shows the Federal Reserve's broad dollar index instead of a currency pair. The rouble is the Bank of Russia's [official rate](https://www.cbr.ru/eng/currency_base/dynamics/) (may be copied with a link to the source, not for commercial use). Russia has no share card: the OECD series for it stopped updating.

**Weak spots.** As for the open series above. Since 2022 sanctions and capital controls shape the rouble's rate. China's yuan is kept within a daily band by its central bank.

### Energy bar (under each country's name, and on the globe's country cards)

**Shows.** In the Countries section, one bar under each country's name, with no words or numbers on it, for the latest year with figures (2024 at present). The **faint violet** part is the energy the country used. The **full violet** part is the energy it produced itself, up to the amount it used. A **white end** is what it produced beyond its own use. The longest bar among the countries on screen fills the width and the others are true to size against it, so changing which countries are shown changes the lengths. A click or tap opens a card with both figures and their lines since 2005.

The same bar is on the card that opens when a country is clicked on the globe, for nearly every country on the map, with the two figures (produced, used) in a key under it. There it is measured against the country itself: the larger of the two figures fills the card, so the bars of two countries' cards cannot be compared for size. Opening the card's energy section shows the same two lines over the years as the card in Countries does: from 2005, or from the first year since which the source has both figures for every year (2006 for Serbia and Montenegro, 2008 for Kosovo, 2012 for South Sudan). The space between the lines is tinted, and a sentence under the chart says how much of what it used the country produced in the latest year, and that the space between the lines is roughly what it brings in from abroad, or sells abroad.

To compare countries on the globe, hold Shift and click up to five of them. The card of the last one clicked then shows a bar for each country picked, all measured against the largest figure among them, and the Countries section below shows those of them it has household figures for. A shared link carries the group. This needs a keyboard and a mouse; it is not available on a phone.

Since 22 December 2026 the comparison follows the view. In the usual view it is the energy bar alone. In the Power view the card also compares, for the layers that are switched on: the countries' oil and gas (each country's rough sum, as described under oil in the ground, with the simple bar), their coal (known now, and mined since 2008) and their minerals (each country's share of global known reserves); each set of bars is measured against the longest in it, a country with no figure says so, and the amounts behind the bars are in the opened section. In the Digital view the card compares, for the layers that are switched on, the counts of the last 30 days per country (internet outages, attacks and breaches, AI incidents, cloud outages), the hardware that stands inside each country's outline, and how often each government blocks websites. The Digital counts follow reporting, as each layer's part of these Methods says, so a longer bar is not proof of more harm.

**The estimate for now (red or pink end).** The yearly totals run about two years behind. Where a country's production has moved by 1% or more since then, the bar shows it: a **red** end is what the country produces less now than in the latest full year (the red lies over the part that is gone), a **pink** end what it produces more. Red and pink here mean less and more, not worse and better. The cards say how much, and which months the estimate rests on (on the globe, in the opened energy section); in Countries the chart adds a dashed step to "now".

**Days of energy in storage (on the cards).** Where figures exist, the cards add about how many days of all the energy the country uses its stored oil and gas amount to: a figure marked "est." on the globe's cards, one faint line in Countries. It is a conservative estimate, and the cards say so (on the globe, in the opened energy section, with whether oil alone or oil and gas were counted); in Countries the line also gives the month of the figures. It is there for nearly fifty countries; in Countries, for all but China and Russia. Where there are no figures it is left out. The bar does not change.

**Sources.** The [US Energy Information Administration](https://www.eia.gov/international/data/world)'s international statistics: total primary energy produced and used per country and year, in million tonnes of oil equivalent, and for the estimate its monthly figures for oil production (crude oil and natural gas liquids, in barrels a day). A work of the US government, free to reuse. Oil in storage: the [JODI Oil World Database](https://www.jodidata.org/) (the Joint Organisations Data Initiative, run by the International Energy Forum), to which countries report their own monthly oil stocks; it is free and asks to be cited, which the source list does. Gas in storage, for European countries: [Eurostat](https://ec.europa.eu/eurostat)'s monthly energy statistics.

**Formula.** In Countries, each part's length = its amount ÷ the largest amount (produced or used) of any country on screen; the card's sentence is produced ÷ used. On a globe card, each part's length = its amount ÷ the larger of the country's own two figures, or, for a group picked with Shift, ÷ the largest figure of any country in the group.

**Formula of the estimate.** Produced now = produced in the latest full year + the change in oil output. The change in oil output is the average barrels a day over the three latest months on record minus the average of the latest full year, counted as if that pace held for a whole year and converted from barrels to energy at standard rates.

**Formula of the days in storage.** Days = the energy in the oil in storage (crude oil, with natural gas liquids and other refinery feedstock, and oil products, at the end of the latest month on record), plus the energy in the gas in storage where there is a figure, ÷ the energy of every kind the country used a day in the latest full year. Barrels and cubic metres are converted to energy at standard rates, and the result is rounded down.

**Adjustments.** None to the yearly figures.

**Weak spots.**
- "Roughly what it brings in from abroad" (or sells) is our reading of the difference between what a country produced and what it used in a year. The source's figures for trade are not used: energy put into or taken out of storage and gaps in the statistics sit in that difference too.
- The estimate moves only oil. Gas, coal, nuclear, water, wind and sun, and all of the energy used, stay at the latest full year. Where gas exports have also been disrupted (Qatar, for example), the estimate understates the fall.
- Three months are treated as a year's pace; a seasonal swing or a short outage is stretched to a year.
- Barrels are converted to energy at standard rates, not at each country's own, which can be a few per cent off.
- For many countries the monthly oil figures are themselves the publisher's estimates, and they are revised.
- The days in storage are a rough yardstick, not a forecast. They count only stored oil and gas. Coal at power stations, nuclear fuel, water behind dams and, above all, the energy a country goes on producing are left out, which is why the line is called conservative. A country that produces most of its own energy (the United States, Canada, Norway, Saudi Arabia) depends far less on its stocks than its number suggests.
- In two ways the figure is not conservative: not all stored oil can be used (some fills pipelines and the bottoms of tanks), and gas stored in one country often belongs partly to its neighbours (Austria, Hungary and Slovakia store far more than they use).
- Gas is counted for European countries only, so their numbers stand higher beside countries elsewhere than they would on equal terms. The United Kingdom's gas is not counted either. The line says which fuels were counted.
- Gas storage follows the seasons, fullest in autumn and emptiest in spring, so a European country's number rises and falls with them.
- Countries report their oil stocks themselves and do not all count alike: whether a government's emergency stocks or oil held abroad are in the figure differs, and we have not checked it country by country.
- The stocks are from this year, a few months back (India's are older than most); the energy used is from the latest full year, about two years back.
- No source used here has stock figures for China or Russia.
- It adds every fuel and source together. A country can produce as much energy as it uses and still depend on imports of one fuel while it exports another; the bar does not show which.
- "Primary" energy is counted before the losses of turning fuel into electricity. How the publisher counts electricity from nuclear, water, wind and sun as primary energy is its own convention, and it changes the totals.
- The figures run about two years behind, and the latest years can be revised.
- In Countries, true size means a small country's bar can be a sliver beside a large one. The bar compares amounts, not amounts per person.
- On the globe, the map's country names are matched to the publisher's by name. A few places on the map have no figures and show no bar (at present Somaliland, Northern Cyprus and the French Southern and Antarctic Lands).

---

## 6. Countries — Household pressure

This is the core of the Countries section: eight yearly measures, plus one that combines three of them, of everyday life for ordinary households, for up to five countries side by side (29 countries in all: the US, Canada, the UK, Ireland, the Netherlands, Belgium, France, Hungary, Germany, Austria, Switzerland, Spain, Italy, Portugal, Greece, Poland, Romania, Slovakia, Czechia, Denmark, Norway, Sweden, Finland, Australia, Japan, Taiwan, China, India and Russia).

### How the strip is drawn and coloured

- **Short view and all measures.** The strip opens on a short view of four candles: Level, Pay, Essentials (Roof, Fuel and Food combined, below) and Unemployment. The "Detailed view" tab beside the heading, on the strip's top corner, shows all eight measures instead; the choice applies to every country on screen and is remembered in the visitor's browser.
- **Each measure's card.** A click or tap on a measure opens its card: the country's line over the years, what the measure means, and notes on its data. Below, "the card" means this. With a mouse, hovering a measure shows only its name, under its icon.
- **Level stands apart.** Level is the only measure that compares countries with each other, so it sits in a narrower column on a black background; the others compare a country with itself.

- **Base year 2005.** For every measure except Level and Buy, each country's series is indexed to its own 2005 value (= 100), shown as one dashed line across the strip at the candles' middle. Level compares countries with each other; Buy compares a country with its own 20-year average (both below).
- **Candle.** Box = the country's own 20-year range; body = the last 5 years (from the value 5 years before the latest year to the latest); thick line = the latest year.
- **One scale on screen.** The countries on screen share one scale per measure, symmetric around 100 and as wide as the largest move any of them made, with a minimum width so that small moves do not look large. Changing which countries are shown can change the scale. Level runs from 0 to the highest any country on screen reached.
- **Colour.** The whole candle is green when the measure moved in the direction that is easier for households over the 20 years (first year against latest; Buy: latest against its average), red when it moved in the harder direction, and **violet (the page's own colour) when it moved less than 5%**. The 5% is a relative change of the measure itself: for the measures in per cent (Buffer, Unemployment), a move from 6.0% to 6.25% is about 4% and shows violet. The card also says whether the last 5 years alone were easier or harder.
- **Dotted = provisional.** Annual data run about a year behind. For the current year (and sometimes the one before), a provisional point is built from the monthly or quarterly figures published so far, and drawn dotted. The card says how far the data reach (for example "2026: hourly earnings to Q2 and prices over the same months").
- **Other marks.** An asterisk means the measure starts later than 2005 for that country (no comparable data before); "~" and dotted mean an estimate (Romania's and Taiwan's Level); a value in grey means its latest year is more than two years behind the newest on screen; a dimmed Roof means it covers only a minority of people (see Roof).
- **Bar widths.** For Buy and Roof, the two bars share their space in proportion to how people live: those who own outright (Buy) and those who rent or pay a mortgage (Roof).

### Level — median wage, US = 100

**Shows.** Where the middle earner stands: the estimated median wage after adjusting for local prices, as a share of the US's in the same year. The only measure that compares countries with each other.

**Sources.** OECD, Average annual wages (in US dollars at purchasing power parity, constant prices). Median-to-average ratio: Eurostat, Structure of Earnings Survey (earn_ses); for the US, the Bureau of Labor Statistics' Occupational Employment and Wage Statistics survey. Taiwan: average and median earnings from [Taiwan's statistics office (DGBAS)](https://eng.stat.gov.tw/) (Open Government Data License, version 1.0) and the price level of household spending in 2021 from the World Bank's [International Comparison Program](https://datacatalog.worldbank.org/search/dataset/0066092/international-comparison-program-2021) (CC BY 4.0).

**Formula.** OECD average annual wage at purchasing power parity × the country's median-to-average wage ratio, divided by the same figure for the US, × 100.

**Adjustments.** Romania: the OECD has no price-adjusted Romanian wage, so its wage in lei is converted with Eurostat's price levels (purchasing power parities), using several countries whose OECD figures are known to bring it to US dollars; it is marked as an estimate, and the card says how far those reference countries' conversions disagree. Years before 2018 are raised to offset Romania's 2018 shift of social contributions from employers to employees, which raised gross pay on paper without raising the cost of employing someone. Taiwan is in none of the OECD's tables: its average wage is put in US dollars with the World Bank's comparison of consumer prices for 2021 and moved to the other years by its real wages; it is marked as an estimate. For eight other countries the same conversion lands between 8% below and 2% above the OECD's own figure.

**Weak spots.** Japan, Australia and Canada use the average wage, not the median (no median-to-average survey is used for them), so their Level reads a little high. Purchasing power parities are themselves estimates. The OECD wage covers full-time-equivalent employees, not the self-employed or the jobless. China, India and Russia have no Level. Taiwan's wage counts employees in industry and services, part-timers included and not converted to full-time, and leaves out government and school staff; the comparison above suggests that its Level may read a few per cent low.

### Pay — real median wage

**Shows.** The middle earner's wage after inflation, 2005 = 100. Higher = pay goes further.

**Sources.** OECD, Average annual wages (constant prices, national currency); Eurostat, Structure of Earnings Survey (median-to-average ratio); BLS for the US. Taiwan: average monthly earnings with bonuses, their yearly median and average, and the consumer price index, all from its statistics office (DGBAS). Provisional year: OECD quarterly hourly earnings and monthly consumer prices; for Taiwan its monthly earnings, completed quarters only.

**Formula.** OECD average annual wage after inflation × the median-to-average ratio, indexed to 2005.

**Adjustments.** The Structure of Earnings Survey runs every four years (2006 to 2022 so far); the ratio for other years is estimated from the nearest rounds, and years after the latest round use the latest one. The UK left the survey after the 2018 round. The US uses the BLS survey's ratio. Taiwan's office publishes the median and the average every year; the years 2014 to 2025 are used, and earlier years use the 2014 ratio.

**Weak spots.** The median is estimated, not measured each year. The provisional year rests on hourly earnings, which can move differently from annual pay (hours worked change). Japan, Australia and Canada: the average wage, not the median. Taiwan: industry and services only; the branches covered were widened in 2009 and in 2019, so those years are not fully comparable with the ones before.

### Buy — house prices ÷ income

**Shows.** What a home costs compared with income, against the country's own 20-year average (= 100, the dashed line). The entry barrier for anyone who wants to buy: 120 means a home costs 20% more years of income than is normal for that country. Judged against the average, not a start year, because 2005–08 was a housing bubble in many countries.

**Source.** OECD, Analytical house price indicators: price-to-income ratio (nominal house prices divided by nominal household disposable income per person). Provisional year: the OECD's quarterly figures, completed quarters only. Taiwan: the Ministry of the Interior's housing price index, as [Taiwan's central bank](https://data.gov.tw/dataset/23854) republishes it, divided by disposable income per person from the statistics office's yearly survey of family income and expenditure (both Open Government Data License, version 1.0).

**Formula.** The price-to-income ratio, divided by its average over the official years shown, × 100.

**Weak spots.** It leaves out interest rates (Roof has them). It is a national average: big cities can be much worse. Hungary's series starts in 2007 and Romania's in 2009. Russia's stops in 2019. Taiwan's starts in 2016, the first year in the freely licensed copy of its index, so its 100 is the average of ten years and not of twenty; it uses the index of each year's fourth quarter, not the year's average; and it has no provisional year. It is our own ratio, not the ministry's published one, which divides the price of a middle home by the income of a middle household.

### Roof — rent or mortgage ÷ income

**Shows.** What a roof costs out of income, 2005 = 100 (or the first year with data). Higher = housing takes more of income.

**Sources.** Rents: OECD rent price index, extended by monthly consumer-price rents (OECD or Eurostat) for the latest months. House prices and incomes: OECD price-to-income ratio. Mortgage rates: the Bank of England (quoted 2-year fixed rate, 75% loan-to-value) for the UK; the ECB's bank interest rate statistics (new loans to households for house purchase) for the euro area countries (for Greece, the ECB's cost-of-borrowing indicator for house purchase, a composite of the same new-loan rates, because the plain rate has no Greek figures from late 2010 to mid-2017), and for Hungary, Poland, Romania, Sweden, Denmark and Czechia through their central banks; [Statistics Norway](https://www.ssb.no/en/statbank/table/07200) for Norway (the rate on households' outstanding loans secured on dwellings, CC BY 4.0); Freddie Mac's Primary Mortgage Market Survey (30-year fixed) for the US; the Swiss National Bank (new 5-year fixed-rate mortgages); the Reserve Bank of Australia (banks' discounted variable rate for owner-occupiers); the Bank of Canada (chartered banks' posted 5-year conventional mortgage rate). How people live: Eurostat EU-SILC, distribution of population by tenure status (ilc_lvho02); for the US, the Census Bureau's Housing Vacancy Survey and American Community Survey; for Australia, the 2021 ABS Census; for Canada, Statistics Canada's 2021 Census. Taiwan: the rent part of its consumer price index, house prices and incomes as under Buy, the [central bank's](https://data.gov.tw/dataset/6551) average rate on new housing loans of five major banks, the 2020 census for renters, and the [Joint Credit Information Center, Taiwan](https://data.gov.tw/dataset/13373) for the number of people with a home loan.

**Formula.** A blend of two costs, each indexed: (1) rent ÷ wages; (2) the monthly payment on a new 25-year mortgage for a typical home ÷ income, i.e. the price-to-income ratio × the repayment on that year's average mortgage rate. The two are weighted by how many people rent and how many pay a mortgage in that country, taken from the latest survey year and held fixed, so the line moves with costs, not with changes in who owns. People who own outright pay neither and are left out.

**Adjustments.** Roof starts when a full year of mortgage rates exists: 2008 for Slovakia and Switzerland; 2009 for Norway; 2018 for Hungary, Poland, Romania, Sweden, Denmark and Czechia (the central banks' series of loans in national currency start in late 2017; before that most Hungarian mortgages were in Swiss francs). Taiwan's starts in 2016, when its house prices do. The current year uses the mortgage rates, rents, house prices and wages published so far.

**Weak spots.**
- Where most people own outright (Hungary, Poland, Romania, Slovakia), Roof describes a minority; it is dimmed and the card gives the share it covers.
- The mortgage rates are of different kinds (fixed for 2, 5 or 30 years, variable), so compare each country's trend, not its level with another's.
- Rent indices mostly follow rents paid by sitting tenants, which move more slowly than rents for new lets.
- A new mortgage on a typical home is the cost for someone buying now, not what existing borrowers pay.
- Switzerland: about 60% of people rent, the most in Europe, so Roof is mostly rents. The UK's tenure shares come from its last EU survey (2018).
- Norway's rate is the rate on all outstanding mortgages, not on new ones (no new-loan series reaches back before 2014). Most Norwegian mortgages have floating rates, and since 2014 the two have been within about 0.2 points of each other each year.
- Canada's rate is the banks' posted 5-year rate, which runs above what most borrowers actually pay; read its trend, not its level.
- The tenure shares for the US, Canada, Australia and Taiwan count households; the EU survey counts people.
- Taiwan: no survey of how many households pay a mortgage was found, so that share (25.5%) is our estimate: the people with a home loan in November 2020 divided by the households of that month's census. Two people of one household can each have a loan, and a borrower need not live in the home. With the 10.9% who rent, Roof covers a little over a third of households; the rest, which the page shows as owning outright, includes about one household in ten that lives in a home owned by family, lent or provided. The rent index there is mostly the rent that owners are counted as paying themselves.

### Fuel — energy prices ÷ wages

**Shows.** Consumer prices of household energy and motor fuel compared with the estimated median wage, 2005 = 100. Higher = energy takes more of a wage.

**Sources.** OECD consumer prices (household energy and fuels and lubricants for personal transport); Eurostat HICP energy for Romania (the OECD has no Romanian consumer prices) and where Eurostat's monthly figures reach further; Taiwan's statistics office for Taiwan (gas, electricity and motor fuel). Wages as for Pay, before inflation.

**Formula.** Energy price index ÷ nominal median wage, indexed to 2005.

**Weak spots.** A price index, not a bill: it ignores how much energy households use, and price caps and subsidies show only as far as they enter consumer prices. Japan's OECD energy series stops in 2020.

### Food — food prices ÷ wages

**Shows.** Consumer prices of food and non-alcoholic drinks compared with the estimated median wage, 2005 = 100. Higher = food takes more of a wage.

**Sources.** OECD consumer prices (food and non-alcoholic beverages); Eurostat HICP for Romania and where it reaches further; Taiwan's statistics office for Taiwan. Wages as for Fuel.

**Formula.** Food price index ÷ nominal median wage, indexed to 2005.

**Weak spots.** Average prices, not what low-income households buy. Japan's OECD food series stops in 2020. Taiwan's food prices include eating out and alcohol, which the other countries' leave out.

### Essentials — housing, energy and food ÷ wages

**Shows.** Roof, Fuel and Food combined into one line, 2005 = 100: how much of a wage the essentials take, compared with 2005. Higher = essentials take more of a wage. It already allows for wages, so it does not cancel out against Pay: Pay up and Essentials up means wages go further overall, but housing, energy and food take a bigger share of them. Shown in the short view in place of the three; Buy and Buffer are not part of it.

**Sources.** The three measures as described under Roof, Fuel and Food. Weights: OECD national accounts, household final consumption expenditure by purpose; OECD consumer price index item weights; for Romania's energy weights, Eurostat's harmonised index of consumer prices item weights (prc_hicp_inw); for Canada's energy weights, Statistics Canada's consumer price index basket weights (2005 basket); for Taiwan, its statistics office's consumer price index basket weights (2021 basket).

**Formula.** Each year's change is the weighted average of the three measures' changes that year; the line starts at 100 in 2005. The weights are each country's household spending in 2005 (or the nearest year after) on food and non-alcoholic drinks; on home energy, raised by the consumer price index's own ratio of home energy plus motor fuel to home energy alone, since Fuel covers both; and on housing (actual and imputed rents) multiplied by the share of people who rent or pay a mortgage, because people who own outright pay neither and Roof leaves them out. The three are scaled to add up to 100%, and stay fixed over the years. The card shows each country's weights and where each part stands.

**Adjustments.** Where Roof starts later (Slovakia and Switzerland 2008; Norway 2009; Taiwan 2016; Hungary, Poland, Romania, Sweden, Denmark and Czechia 2018), Essentials is built from Fuel and Food until then and Roof joins with its second year. Where the national accounts have no breakdown by purpose (Switzerland, Japan, Norway), the consumer price index weights stand in: food, energy and motor fuel, and rents scaled up from renters to renters plus mortgage payers. Taiwan also uses its consumer price index's weights: food without eating out and alcohol, energy and motor fuel, and rents (including the rent owners are counted as paying themselves) multiplied by the share who rent or pay a mortgage. Japan has no Roof, so its Essentials is energy and food only. The line ends in the last year that all of the country's parts reach. A year is provisional (dotted) when any part is.

**Weak spots.**
- The weights are a choice, stated here: other reasonable choices (equal thirds, or the weights of a later year) would give a somewhat different line.
- Weights are held at 2005 (Taiwan: 2021, the only basket read): since then, what households spend on each has shifted, most of all for energy.
- Where few people rent or pay a mortgage (Hungary, Poland, Romania, Slovakia), housing has a small weight and Essentials mostly follows food and energy; in Romania, food is most of it.
- It inherits each part's weak spots (Roof's mix of mortgage rate types, Fuel and Food being price indices rather than bills).
- Imputed rents in the national accounts stand in for the housing costs of mortgage payers, which they only approximate.

### Buffer — can't cover a surprise bill

**Shows.** The share of people living in households that could not face an unexpected financial expense from their own resources. Higher = less of a cushion.

**Sources.** Eurostat, EU-SILC, inability to face unexpected financial expenses (ilc_mdes04). US: Federal Reserve, [Survey of Household Economics and Decisionmaking (SHED)](https://www.federalreserve.gov/consumerscommunities/sheddataviz/unexpectedexpenses-table.html): the share who could not cover a $400 emergency expense with cash or its equivalent.

**Formula.** The survey's percentage as published (US: 100% minus the share who could cover it).

**Weak spots.** The US survey asks a different question, so compare its trend, not its level, with Europe's; it starts in 2013. The UK left the EU survey after 2018. Japan, Taiwan, Australia, Canada, China, India and Russia have no comparable survey on the page. The EU survey's "unexpected expense" is a set amount per country, tied to its poverty line.

### Unemployment (Jobs)

**Shows.** The share of the labour force (people working or looking for work, aged 15 and over) who are unemployed, on the ILO definition, so it is comparable across countries. The card gives the youth rate (15–24).

**Sources.** OECD, Infra-annual labour statistics (annual and monthly unemployment rates). China, India and Russia: ILO modelled estimates via the World Bank (World Development Indicators). Taiwan: the labour force survey of its statistics office (DGBAS), yearly and monthly.

**Formula.** The rate as published. Provisional year: the average of the monthly rates published so far (the card names the months).

**Weak spots.** China's figure is an ILO model estimate partly built from official figures, which are disputed. Russia stopped reporting to the OECD in 2022; its figure is also an ILO model estimate. India's is an ILO model estimate too, and most Indian workers are informal, so unemployment says less about hardship there than elsewhere. Switzerland's OECD series (all ages) starts in 2010. Unemployment misses people who have given up looking and those working fewer hours than they want.

### Per-country caveats in brief

- **US:** median wage from the BLS survey's ratio; Buffer asks about a $400 emergency (compare trends only, from 2013); Roof uses a 30-year fixed rate.
- **Canada:** average wage, not median; no Buffer; Roof uses the banks' posted 5-year rate (above what most borrowers pay) and the 2021 Census tenure shares.
- **UK:** Pay's median ratio and the tenure shares stop at 2018 (the last EU survey round); Buffer ends in 2018.
- **Hungary, Poland, Romania:** Roof starts in 2018 and covers a minority (most people own outright). Hungary's Buy starts in 2007.
- **Romania:** Level is an estimate (see Level); prices from Eurostat; Buy starts in 2009; several measures end a year earlier than for other countries.
- **Slovakia:** Roof starts in 2008 and covers a minority.
- **Sweden, Denmark:** Roof starts in 2018 (the mortgage-rate series starts in August 2017).
- **Czechia:** Roof starts in 2018 (the mortgage-rate series starts in August 2017) and covers a little under half of people (most own outright); Buy starts in 2008.
- **Norway:** Roof starts in 2009 and uses the rate on outstanding mortgages (see Roof); Essentials is weighted with the consumer price index's weights.
- **Switzerland:** Roof starts in 2008 and is mostly rents; Unemployment starts in 2010.
- **Australia:** average wage, not median; no Buffer.
- **Japan:** average wage, not median; no Roof or Buffer; food and energy prices stop in 2020.
- **Taiwan:** every figure is from its own agencies, because the OECD and Eurostat publish none; Level is an estimate; no Buffer; Buy and Roof start in 2016 and end in 2025; the share of households with a mortgage is our estimate; food prices include eating out. No market cards, news or illness figures are shown for it.
- **China:** only Unemployment (an ILO model estimate). The OECD has no Chinese wage, house-price or energy-price series, and ILOSTAT's Chinese earnings stop in 2022.
- **India:** only Unemployment (an ILO model estimate). No comparable Indian wage, house-price or energy-price series is used.
- **Russia:** only Unemployment (an ILO model estimate) and Buy to 2019. Russia stopped reporting to the OECD in 2022.

---

## 7. Countries — News and Flu and illness (and the month's top stories)

### Country news

**Shows.** Under each country's household strip: four stories the country's own outlets covered most in the last 30 days, in larger text, newest first. Each shows its date, how many outlets carried it and on how many days, and links to the coverage.

**Sources.** Two kinds: (1) the top-stories listing of a news aggregator for that country, which groups the articles of the country's own outlets into stories; (2) Wikipedia's "[year] in [country]" page (CC BY-SA 4.0) for the month's earlier notable events, which are dated and cite their sources, mostly national outlets.

**How "covered most" is judged (in words).** A story counts for more the more distinct national outlets carried it, the more days it stayed among the country's top stories, and the higher it was placed in the listing. The same story is followed from one refresh to the next, so its outlets and days add up over the month. A Wikipedia event counts for more the more separate sources it cites. To spread the four over the month, about half come from the last week and half from the weeks before, the best-scored of each.

**Adjustments.** Each headline on the page is a short English summary in Global Pulse's own words, written at the refresh by an AI assistant following the page's written rules; the outlets' own headlines are not reproduced, and the rule is that a summary too close to the original wording is left off. The link leads to the coverage, so the reader can check the summary against it.

**Weak spots.** "Covered most" measures attention, not importance. The aggregator's listing reflects its own selection and the outlets it indexes in that country. Wikipedia's year pages are uneven between countries and are written after the event. The aggregator has no listing for Denmark, so Denmark's news comes from Wikipedia alone and is often empty. Belgium's listing is the Dutch-language one, so French-language Belgian outlets are under-represented. Summaries are ours, are written with an AI assistant, and may simplify or misread a story; the linked coverage is the authority.

### Flu and illness

**Shows.** For each country, the health agency's main weekly figure for flu or respiratory illness, the last 12 weeks as a line, and the usual level for the same weeks of earlier years as a dashed line ("Usual for this week"). The last week's line is red when it rose from the week before and green when it fell. Under it: the share of tests positive for flu, COVID-19 and RSV where reported, and for Hungary the wastewater trend.

**Sources.**
- EU countries except Sweden and Portugal, and Norway: ECDC, [European Respiratory Virus Surveillance Summary (ERVISS)](https://erviss.org/), from each national sentinel network (CC BY 4.0).
- France: [Réseau Sentinelles](https://www.sentiweb.fr/) (INSERM, Sorbonne Université) for flu-like illness.
- England: [UKHSA data dashboard](https://ukhsa-dashboard.data.gov.uk/), hospital admissions with influenza (Open Government Licence v3.0).
- US: CDC [RESP-NET](https://www.cdc.gov/resp-net/dashboard/) (FluSurv-NET, about 300 hospitals in 13 states), admissions with lab-confirmed flu; test positivity from CDC NREVSS (public domain).
- Switzerland: Federal Office of Public Health (Swiss FOPH), Sentinella network.
- Sweden, Portugal, Canada, China, India, Russia, Australia: [WHO FluNet](https://www.who.int/tools/flunet), the share of samples testing positive for flu.
- Hungary's wastewater: NNGYK.
- Japan: no comparable open weekly rate (Japan reports flu cases per sentinel clinic).

**Formula.** The agency's weekly figure as published. "Usual for this week" = the average of the same calendar weeks in several earlier years, leaving out the pandemic winters of 2020–21, when flu nearly vanished.

**Not comparable across countries.** The measures differ: GP consultations for flu-like illness per 100,000 (most of Europe), consultations for all acute respiratory illness (Germany; Romania, whose flu-like rate is tiny; Italy, whose network switched to it in October 2025, and the Netherlands, which has sent it since October 2025 and stopped sending its flu-like rate in early 2026, so their "usual for this week" lines need more seasons), hospital admissions per 100,000 (England, US), or the share of tests positive (Sweden, Portugal, Canada, China, India, Russia, Australia). Sweden reports no consultation rate to the European surveillance system, and Portugal stopped sending one in 2023, so their cards show test positivity. Austria's network counts very differently and runs far higher than others; it reports only in the flu season. Australia's season peaks in the southern winter. Compare each country only with its own past.

**Weak spots.** Sentinel networks sample a few practices; reporting is revised and sometimes late; some series pause outside winter. The US hospital network covers only part of the country. Greece has reported RSV as 0% of its sentinel samples every week since early 2023, so its card leaves RSV out. Greece's "usual for this week" line rests on the seasons since 2022, when its series in the European system starts; so do those of the Netherlands, Belgium, Finland, Denmark, Czechia and Norway. Belgium and Finland show no share of tests positive: Belgium's sentinel samples in the European system are about 1 to 10 a week, too few to give a share, Finland has sent none since 2023, and WHO FluNet has their other laboratory results without the number of samples tested. Czechia sends no share for a week in which none of its samples tested positive, so a share is shown only when it is for the latest week with samples tested; in other weeks that line is left off its card.

### The month's top stories (News panel on the globe)

**Shows.** The eight most important stories of the last 30 days, each as one neutral sentence, with how many sources and world regions covered it, since when it has been in the news, and links to one or two reports.

**Sources.** About thirty international news feeds, from outlets in Europe, North America, Asia, Africa, the Middle East and Latin America, plus UN News and ReliefWeb.

**How stories are ranked (in words).** Each candidate story is judged on four things: how many people it directly affects (by order of magnitude, with the basis noted), how far it reaches (one area, one country, a region, or the world), whether it is new or escalating, and how widely it was covered (distinct sources over the month, with a bonus for coverage from several world regions, counted automatically from headlines). The top eight are shown. Categories (geopolitics, economy and trade, tech and AI, infrastructure and cyber, climate, science and health) are a preference, not a quota.

**Adjustments.** Stories are chosen and the sentences written at each refresh by an AI assistant following the page's written rules. Sentences are our own summaries: no judgement adjectives, no speculation, contested claims attributed. The headlines of the linked articles are not reproduced.

**Weak spots.** The people, reach and unfolding scores are editorial judgements made under written rules; only coverage is counted. The feed list leans towards English-language and international outlets.

---

## 8. Update schedule

The page is rebuilt at each refresh, currently every few days. The date the data are from is shown under the title. A source that fails keeps its previous figures, and the page shows "n/a" where it has none.

What changes how often:

- **At each refresh (sources that change daily):** wars and their deaths (Wikipedia), attacks, protests and conflicts in the news, natural disasters (GDACS, USGS), outbreaks (WHO, ECDC), internet outages (Cloudflare Radar), ships through the sea passages (IMF PortWatch, Hormuz Ship Monitor), the Digital view's counts and events, the month's top stories and the country news; the financial stress index, currencies and the US 10-year yield.
- **Weekly at source:** the Federal Reserve's dollar index (a week behind) and the flu and illness figures.
- **Monthly at source:** the OECD share indices and the World Bank's commodity prices (about a month behind), the FAO Food Price Index.
- **As the IPC publishes:** food crisis areas (each country's latest analysis).
- **Household pressure:** annual data, checked at most once a week. Provisional points for the current year move as monthly prices, unemployment and mortgage rates and quarterly earnings, house prices and rents are published; the full year replaces them when the annual figures arrive, about a year later.
- **Monthly at most:** the estimate of energy produced now (the US Energy Information Administration's monthly oil figures, a few months behind), and the days of energy in storage.
- **Once a year, when the publisher releases new figures:** energy produced and used (US Energy Information Administration), malaria (Malaria Atlas Project, a new release with deaths), tuberculosis (WHO, about November), world deaths (UN World Population Prospects, the next year's projection), and the share-of-deaths figures for disasters, outbreaks, hunger, malaria and tuberculosis.
- **Once a year, renewed by hand:** the minerals (the U.S. Geological Survey publishes each January or February; the uranium report appears every two years) and their refineries.
- **Renewed by hand, with the day they were fetched shown:** the figures of "AI in depth".
- **Fixed:** the night picture (October 2026), country borders, oil in the ground (surveys of 1995 and 2000; production since then up to 2025), the lists of naval bases and cable landings near the sea passages, the Digital view's cable picture (18 December 2026) and its lists of exchanges, data centres and chip factories (fetched 18 December 2026), and the link-preview picture.
