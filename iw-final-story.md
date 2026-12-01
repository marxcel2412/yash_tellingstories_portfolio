# The Lights Can Dim. What Does the Meter See?

*Inside Carnegie Mellon’s Intelligent Workplace · By Yash Shah*

## A workspace that can respond

If sunlight reaches your desk, the electric lights can dim and you can still see your work. That’s one way a smart building can respond to a change in its surroundings.

Carnegie Mellon’s **Intelligent Workplace** is a research lab and workspace above Margaret Morrison Carnegie Hall. It was designed to test how features such as daylight, ventilation, and adjustable controls can serve the people working inside.

![The same workspace with less daylight and with more daylight. In the brighter scene, the electric lights can dim.](assets/iw-part-ii-daylight-controls.svg)

*Concept illustration by Yash Shah with ChatGPT assistance. Design context from the [original Intelligent Workplace design study](https://doi.org/10.1016/S0926-5805(97)00019-8) and [CMU daylighting research](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).*

## The meter reading fell through 2018, then rose

I compared the same two months, **February and March**, across seven years. The typical electricity demand rose at first, then fell **about 17% from 2015 to 2018**. It rose again in 2019.

![Typical February and March electricity demand from 2013 through 2019. It peaks in 2015 at about 10.5 kW, reaches a low of 8.7 kW in 2018, and rises to 9.1 kW in 2019.](assets/iw-feb-mar-demand.svg)

*Each dot is the median of valid hourly meter readings for those two months. A kilowatt (kW) measures how quickly equipment draws electricity. Chart by Yash Shah with ChatGPT assistance.*

To find out whether the workspace became more efficient, I’d need to know what the meter covered each year and whether weather, schedules, or use of the space changed. To see what that meter could tell me on its own, I zoomed in on one room and two times of day.

## One room’s light reading fell to zero. The meter often stayed close to noon.

At noon, a sensor in the middle conference room detected light on **85 of 86 weekdays**. At 8 p.m., it read zero on **all 86**. On about **7 in 10 of those same days**, the electricity meter was still close to its noon reading.

![Noon and 8 p.m. conference-room light readings. At noon the sensor detected light on 85 of 86 weekdays. At 8 p.m. it read zero on all 86. On 60 of 86 weekdays the electricity meter stayed within 1 kW of noon.](assets/iw-room-and-meter.svg)

*December 2017–March 2018. “Close” means within 1 kW of noon on the same day (60 of 86 weekdays). The room scenes illustrate the sensor comparison. Graphic by Yash Shah with ChatGPT assistance.*

The light sensor tells me how much light reached one spot. The electricity meter adds up the power drawn by all the equipment it serves. To find out how much electricity the lights themselves used, I’d need a reading for the lighting circuit.

## What else is connected to that meter?

Back at the desk from the opening, you can see when daylight reaches your page. To find out what that means for electricity, start with one question for Facilities: **Which rooms and systems does the Intelligent Workplace meter cover?** A meter or circuit map would show where to look for a separate reading for the lights. [CMU Facilities Management Services](https://www.cmu.edu/fms/about/index.html)

## Sources and method

- **Data.** Intelligent Workplace building-controls trend exports, `All Instant kW` and `IW.ILL.ConfMid`. The export reports five-minute values. For each series, I used the hourly median when at least nine of twelve readings were valid. For electricity, I omitted missing, nonnumeric, and zero readings. For the light sensor, zero was retained as a reported value.
- **Year comparison.** February and March 2013–2019, using all valid hours. Coverage varies, with 1,191–1,439 valid hourly electricity readings per year. February and March 2020 had no valid electricity readings under these rules. [Year-by-year summary data](data/iw-feb-mar-summary.csv).
- **Room comparison.** I matched weekdays with valid readings for both sensors in the hours beginning at noon and 8 p.m. A light-sensor reading of zero describes that sensor at one spot. Its record does not distinguish daylight from electric light.
- **Design background.** Carnegie Mellon’s [Center for Building Performance and Diagnostics](https://www.architecture.cmu.edu/cbpd), Hartkopf et al., [An integrated approach to design and engineering of intelligent buildings](https://doi.org/10.1016/S0926-5805(97)00019-8), and Cochran et al., [Integrated Dynamic Skylight Solutions](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).
- **Project development.** [Part III writeup and supporting evidence](final-project-part-three). I used ChatGPT to help process the trend data, design visuals, and revise the story.
