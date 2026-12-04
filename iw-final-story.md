# A Living Lab: Inside Carnegie Mellon’s Intelligent Workplace

*How a campus workspace became a lab for testing better places to work · By Yash Shah*

[Portfolio home](./) · [View the concise interactive story on Part III](final-project-part-three#interactive-shorthand-story) · [Open the Shorthand edition](https://carnegiemellon.shorthandstories.com/fe52ac42-a059-4100-88a8-1f6035579b82/index.html)

## Pick a seat by the window

Imagine you have an hour to work. You sit by the window for the daylight, but the room gets warm as the sun moves. You could move seats. What could the room itself do?

Above Margaret Morrison Carnegie Hall, Carnegie Mellon’s **Intelligent Workplace** is both a place people work and a place researchers test ideas for making workspaces better. They can study daylight, fresh air, and how people adjust their surroundings while the space is in use. [Carnegie Mellon’s introduction to the Intelligent Workplace](https://www.cmu.edu/homepage/innovation/2007/spring/intelligent-workplace.shtml)

## One way a room can respond

When enough daylight reaches your page, the electric lights can dim and you can still read. If we wanted to use less electricity while keeping this seat comfortable, what would we measure first? The diagram points to two things to check: how much light reaches the desk and how much electricity the lights draw.

![The same workspace with less daylight and with more daylight. In the brighter scene, the electric lights can dim.](assets/iw-part-ii-daylight-controls.svg)

*Concept illustration by Yash Shah with ChatGPT assistance. See [CMU’s daylighting research](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).*

<details class="iw-daylight-demo">
<summary>Play the daylight and dimming illustration</summary>
{% include_relative assets/iw-final-daylight-demo.svg %}
</details>

## What the electricity meter shows across a weekday

A light sensor measures how much light reaches one spot. An electricity meter measures how much power the equipment connected to it draws. The meter in these records combines the equipment it serves into one reading. I started with that total to see how it changed across a typical weekday.

### My first sketch predicted a bigger evening drop

In Part I, I sketched a rise as people arrived and a drop after the workday. The sketch made that assumption visible. It gave me something to check once I plotted the recorded weekday demand.

![Initial sketch showing the expected daytime rise in weekday electricity demand and a flatter weekend line.](assets/iw-sketch-01-daily-rhythm.png)

*Concept sketch by Yash Shah. It illustrates the original expectation. [Part I sketches and pitch](final-project-part-one#initial-sketches-where-this-started).*

![The hourly weekday median electricity demand was 9.40 kW at noon and 9.31 kW at 8 p.m.](assets/iw-final-hourly-demand.svg)

*Each point shows median electricity demand for that clock hour across recorded weekdays. Noon was 9.40 kW and 8 p.m. was 9.31 kW. A kilowatt measures how quickly equipment draws electricity. Chart by Yash Shah with ChatGPT assistance using CMU Intelligent Workplace controls records, December 2017–March 2018.*

The median readings at noon and 8 p.m. were close. **Did that happen on most weekdays, or did those two medians hide bigger differences on individual days?**

## About seven in ten weekdays stayed close to noon

I paired noon with 8 p.m. on the same weekday to see how often the pattern held. On **60 of 86 weekdays**, the 8 p.m. reading was within **1 kW** of noon. The other 26 days fell outside that band.

![Dot plot of 86 weekday differences between noon and 8 p.m. electricity demand. Sixty dots lie within 1 kW of zero.](assets/iw-final-weekday-differences.svg)

*Each dot is one weekday. Dots to the left show lower demand at 8 p.m., and dots to the right show higher demand. The shaded band marks the days within 1 kW of noon. Chart by Yash Shah with ChatGPT assistance.*

## What can two readings tell us about one room?

The same weekdays also have light readings from one Intelligent Workplace conference room. The room’s light sensor detected light at noon on **85 of 86 weekdays** and read zero at 8 p.m. on all 86. The electricity meter often changed much less.

![Schematic comparing a light sensor in the conference room with a meter for connected equipment. The light sensor detected light on 85 of 86 weekdays at noon and read zero at 8 p.m. on all 86. Which equipment the meter serves is unconfirmed.](assets/iw-final-room-meter.svg)

*The desk and circuitry are schematic. The light readings come from the same 86 weekdays, December 2017–March 2018. Graphic by Yash Shah with ChatGPT assistance.*

The light sensor recorded light at one spot. The electricity meter recorded the combined draw of the equipment it serves. To test whether the lights dimmed in response to daylight or used less electricity, I’d need a reading for the lights themselves.

## Back at the window seat

If I were testing that seat, I’d ask **whether people have enough light to work comfortably** and **how much power the lights are drawing**.

**First step for Facilities:** identify what the existing meter serves and confirm whether the conference-room lights are metered separately. If a separate reading is available, compare it with light levels at the desk. That would help test whether the room can use less electricity while staying comfortable to work in. [CMU Facilities Management Services](https://www.cmu.edu/fms/about/index.html)

## Supporting evidence

### When were the evening readings higher than noon?

Putting the same 86 weekday comparisons in date order shows when the larger differences happened. In March, **7 of 22 weekdays** were more than 1 kW above noon at 8 p.m. None that month were more than 1 kW below noon. Those March dates give Facilities a place to start if historical operating schedules are available.

![Eighty-six weekday differences plotted by date. Seven March points are more than 1 kW above noon, and none are more than 1 kW below.](assets/iw-final-demand-by-date.svg)

*Each dot is one matched weekday. Days without matched readings have no dot. This four-month record identifies dates to investigate. Chart by Yash Shah with ChatGPT assistance.*

### How the electricity reading changed over seven years

Typical demand for February and March fell about 17% from 2015 to 2018 and rose again in 2019. Each dot shows the typical reading for those two months. Interpreting the drop as an efficiency improvement would require checking meter coverage, weather, and how the space was used.

![Typical February and March electricity demand from 2013 through 2019. It peaks in 2015 at about 10.5 kW, reaches a low of 8.7 kW in 2018, and rises to 9.1 kW in 2019.](assets/iw-feb-mar-demand.svg)

*Chart by Yash Shah with ChatGPT assistance. [Year-by-year summary data](data/iw-feb-mar-summary.csv).*

### Did the work-hours difference repeat each month?

The noon-to-evening comparison uses two times on the same day. In Part II, I also compared hours inside and outside the assumed weekday work schedule within each month. The outside-hours median was lower in every month from December 2017 through March 2018. The size of the gap varied by month.

![Monthly paired dots comparing median electricity demand during assumed weekday work hours and outside them.](assets/iw-part-ii-monthly-pairs.svg)

*Work hours were defined as weekdays from 8 a.m. up to 6 p.m. in the report timestamps. This is a schedule comparison. Chart by Yash Shah with ChatGPT assistance. [Part II monthly comparison](final-project-part-two#did-the-work-hours-gap-hold-each-month).*

### From one meter reading to individual systems

My Part I systems sketch lined up example traces for electricity, indoor temperature, and a possible equipment state. That helped me ask which measurements would show what was happening in one room.

![Concept sketch aligning illustrative traces for electricity demand, room temperature, and a possible lighting or HVAC state.](assets/iw-sketch-03-systems.png)

*Concept sketch by Yash Shah. The traces are illustrative.*

In Part II, I plotted the meter against a lighting-related signal. The readings tended to rise together, yet the meter often still showed around **8–9 kW** when the lighting-related reading was near its lowest. To interpret that pattern, I would need to verify the signal's units and what the meter serves. That led to the full story’s distinction between light measured in one room and the combined electricity demand measured by the meter.

![Weekday and weekend scatterplots comparing electricity demand with a lighting-related reading.](assets/iw-demand-lighting.png)

*Chart by Yash Shah with ChatGPT assistance. The lighting-related signal uses its recorded scale. [Part II lighting comparison](final-project-part-two#2-compare-demand-with-a-lighting-related-reading).*

## Sources and method

- **Data.** Intelligent Workplace building-controls trend exports, `All Instant kW` and `IW.ILL.ConfMid`. The export reports five-minute values. For each series, I used the hourly median when at least nine of twelve readings were valid. For electricity, I omitted missing, nonnumeric, and zero readings. For the light sensor, zero was retained as a reported value.
- **Year comparison.** February and March 2013–2019, using all valid hours. Coverage varies, with 1,191–1,439 valid hourly electricity readings per year. Interpreting the drop as an efficiency improvement would require checking meter coverage, weather, schedules, and how the space was used. February and March 2020 had no valid electricity readings under these rules. [Year-by-year summary data](data/iw-feb-mar-summary.csv).
- **Room comparison.** I matched weekdays with valid readings for both sensors in the hours beginning at noon and 8 p.m. A light-sensor reading of zero describes that sensor at one spot. Its record does not distinguish daylight from electric light.
- **Design background.** Carnegie Mellon’s [Center for Building Performance and Diagnostics](https://www.architecture.cmu.edu/cbpd), Hartkopf et al., [An integrated approach to design and engineering of intelligent buildings](https://doi.org/10.1016/S0926-5805(97)00019-8), and Cochran et al., [Integrated Dynamic Skylight Solutions](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).
- **Project development.** [Part III writeup and supporting evidence](final-project-part-three). I used ChatGPT to help process the trend data, design visuals, and revise the story.
